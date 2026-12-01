# Writing a Kubernetes Operator in Go with controller-runtime: CRD, Reconcile Loop, and a Finalizer That Earns Its Place

Most operator tutorials add a finalizer because the template has one. This one builds an operator that leaks objects without it, and runs it against a local kind cluster with only `go build` and `kubectl`. There is no scaffold, code generator, or container image, so every line of the project is on this page.

I ran everything below with Go 1.27.4, controller-runtime v0.25.3 (`k8s.io/client-go` v0.37.0), kind v0.33.0 with the `kindest/node:v1.37.0` image, and kubectl v1.37.3. Outputs are copied from that run.

## What we are building

`ConfigMirror` copies one ConfigMap into a list of other namespaces and keeps the copies in sync.

Normally a controller sets an owner reference on what it creates and the garbage collector cleans up. Owner references do not work across namespaces, so nothing deletes the copies when the `ConfigMirror` goes away. That is the job a finalizer exists for.

Copies carry a label, `demo.example.com/mirror: <namespace>.<name>`, which is how the controller finds them later.

## The CRD

Two details are worth copying. `subresources.status` makes `/status` a separate endpoint, so a status write cannot change the spec or bump `metadata.generation`. `x-kubernetes-list-type: set` rejects duplicate namespaces at admission, before your controller sees them.

```yaml
# crd.yaml
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: configmirrors.demo.example.com
spec:
  group: demo.example.com
  scope: Namespaced
  names:
    kind: ConfigMirror
    listKind: ConfigMirrorList
    plural: configmirrors
    singular: configmirror
    shortNames: [cmir]
  versions:
    - name: v1alpha1
      served: true
      storage: true
      subresources:
        status: {}
      additionalPrinterColumns:
        - name: Source
          type: string
          jsonPath: .spec.sourceName
        - name: Ready
          type: string
          jsonPath: .status.conditions[?(@.type=="Ready")].status
        - name: Reason
          type: string
          jsonPath: .status.conditions[?(@.type=="Ready")].reason
      schema:
        openAPIV3Schema:
          type: object
          required: [spec]
          properties:
            spec:
              type: object
              required: [sourceName, targetNamespaces]
              properties:
                sourceName:
                  type: string
                  minLength: 1
                targetNamespaces:
                  type: array
                  minItems: 1
                  x-kubernetes-list-type: set
                  items:
                    type: string
            status:
              type: object
              properties:
                observedGeneration:
                  type: integer
                  format: int64
                syncedNamespaces:
                  type: array
                  items:
                    type: string
                conditions:
                  type: array
                  x-kubernetes-list-type: map
                  x-kubernetes-list-map-keys: [type]
                  items:
                    type: object
                    required: [type, status, reason, message, lastTransitionTime]
                    properties:
                      type: {type: string}
                      status: {type: string}
                      reason: {type: string}
                      message: {type: string}
                      observedGeneration: {type: integer, format: int64}
                      lastTransitionTime: {type: string, format: date-time}
```

## The Go types

```bash
mkdir configmirror && cd configmirror
go mod init example.com/configmirror
go get sigs.k8s.io/controller-runtime@v0.25.3
mkdir -p api/v1alpha1
```

```go
// api/v1alpha1/types.go
package v1alpha1

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
	"k8s.io/apimachinery/pkg/runtime/schema"
)

type ConfigMirrorSpec struct {
	SourceName string `json:"sourceName"`
	TargetNamespaces []string `json:"targetNamespaces"`
}

type ConfigMirrorStatus struct {
	ObservedGeneration int64 `json:"observedGeneration,omitempty"`
	SyncedNamespaces []string `json:"syncedNamespaces,omitempty"`
	Conditions []metav1.Condition `json:"conditions,omitempty"`
}

type ConfigMirror struct {
	metav1.TypeMeta   `json:",inline"`
	metav1.ObjectMeta `json:"metadata,omitempty"`

	Spec   ConfigMirrorSpec   `json:"spec"`
	Status ConfigMirrorStatus `json:"status,omitempty"`
}

type ConfigMirrorList struct {
	metav1.TypeMeta `json:",inline"`
	metav1.ListMeta `json:"metadata,omitempty"`
	Items           []ConfigMirror `json:"items"`
}

var GroupVersion = schema.GroupVersion{Group: "demo.example.com", Version: "v1alpha1"}

func AddToScheme(s *runtime.Scheme) error {
	s.AddKnownTypes(GroupVersion, &ConfigMirror{}, &ConfigMirrorList{})
	metav1.AddToGroupVersion(s, GroupVersion)
	return nil
}
```

Every type in a scheme needs a `DeepCopyObject` method. In a real project `controller-gen` generates these, and the CRD YAML, from marker comments. Here they are short enough to write by hand:

```go
// api/v1alpha1/deepcopy.go
package v1alpha1

import (
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/runtime"
)


func (in *ConfigMirror) DeepCopyInto(out *ConfigMirror) {
	*out = *in
	in.ObjectMeta.DeepCopyInto(&out.ObjectMeta)
	out.Spec.TargetNamespaces = append([]string(nil), in.Spec.TargetNamespaces...)
	out.Status.SyncedNamespaces = append([]string(nil), in.Status.SyncedNamespaces...)
	if in.Status.Conditions != nil {
		out.Status.Conditions = make([]metav1.Condition, len(in.Status.Conditions))
		for i := range in.Status.Conditions {
			in.Status.Conditions[i].DeepCopyInto(&out.Status.Conditions[i])
		}
	}
}

func (in *ConfigMirror) DeepCopyObject() runtime.Object {
	out := new(ConfigMirror)
	in.DeepCopyInto(out)
	return out
}

func (in *ConfigMirrorList) DeepCopyObject() runtime.Object {
	out := new(ConfigMirrorList)
	out.TypeMeta = in.TypeMeta
	in.ListMeta.DeepCopyInto(&out.ListMeta)
	if in.Items != nil {
		out.Items = make([]ConfigMirror, len(in.Items))
		for i := range in.Items {
			in.Items[i].DeepCopyInto(&out.Items[i])
		}
	}
	return out
}
```

## The reconcile loop

Reconcile receives a namespace and name, never an event. It reads current state and moves it toward the spec, so it must be safe to run any number of times.

```go
// controller.go
package main

import (
	"context"
	"errors"
	"fmt"
	"sort"
	"strings"

	corev1 "k8s.io/api/core/v1"
	apierrors "k8s.io/apimachinery/pkg/api/errors"
	"k8s.io/apimachinery/pkg/api/meta"
	metav1 "k8s.io/apimachinery/pkg/apis/meta/v1"
	"k8s.io/apimachinery/pkg/types"
	ctrl "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/client"
	"sigs.k8s.io/controller-runtime/pkg/controller/controllerutil"
	"sigs.k8s.io/controller-runtime/pkg/handler"
	"sigs.k8s.io/controller-runtime/pkg/reconcile"

	demov1 "example.com/configmirror/api/v1alpha1"
)

const (
	finalizer  = "demo.example.com/cleanup"
	ownerLabel = "demo.example.com/mirror" // value: <namespace>.<name>
)

type Reconciler struct {
	client.Client
}

func (r *Reconciler) Reconcile(ctx context.Context, req ctrl.Request) (ctrl.Result, error) {
	var mirror demov1.ConfigMirror
	if err := r.Get(ctx, req.NamespacedName, &mirror); err != nil {
		return ctrl.Result{}, client.IgnoreNotFound(err)
	}
	owner := mirror.Namespace + "." + mirror.Name

	if !mirror.DeletionTimestamp.IsZero() {
		if !controllerutil.ContainsFinalizer(&mirror, finalizer) {
			return ctrl.Result{}, nil
		}
		if err := r.prune(ctx, owner, nil); err != nil {
			return ctrl.Result{}, err
		}
		controllerutil.RemoveFinalizer(&mirror, finalizer)
		return ctrl.Result{}, r.Update(ctx, &mirror)
	}

	// The finalizer must be stored before the first copy exists.
	if controllerutil.AddFinalizer(&mirror, finalizer) {
		return ctrl.Result{}, r.Update(ctx, &mirror) // the update re-queues us
	}

	var src corev1.ConfigMap
	key := types.NamespacedName{Namespace: mirror.Namespace, Name: mirror.Spec.SourceName}
	if err := r.Get(ctx, key, &src); err != nil {
		if apierrors.IsNotFound(err) {
			return ctrl.Result{}, r.setStatus(ctx, &mirror, nil, "SourceNotFound", err.Error())
		}
		return ctrl.Result{}, err
	}

	var synced []string
	var errs []error
	keep := map[string]bool{}
	for _, ns := range mirror.Spec.TargetNamespaces {
		keep[ns] = true
		if err := r.syncCopy(ctx, &src, ns, owner); err != nil {
			errs = append(errs, fmt.Errorf("%s: %w", ns, err))
			continue
		}
		synced = append(synced, ns)
	}
	if err := r.prune(ctx, owner, keep); err != nil {
		errs = append(errs, err)
	}

	if err := errors.Join(errs...); err != nil {
		_ = r.setStatus(ctx, &mirror, synced, "SyncFailed", err.Error())
		return ctrl.Result{}, err // returning the error gives us rate-limited retries
	}
	return ctrl.Result{}, r.setStatus(ctx, &mirror, synced, "Synced", "")
}

func (r *Reconciler) syncCopy(ctx context.Context, src *corev1.ConfigMap, ns, owner string) error {
	dst := &corev1.ConfigMap{ObjectMeta: metav1.ObjectMeta{Name: src.Name, Namespace: ns}}
	_, err := controllerutil.CreateOrUpdate(ctx, r.Client, dst, func() error {
		if !dst.CreationTimestamp.IsZero() && dst.Labels[ownerLabel] != owner {
			return fmt.Errorf("configmap %s/%s exists and is not ours", ns, dst.Name)
		}
		dst.Labels = map[string]string{ownerLabel: owner}
		dst.Data = src.Data
		dst.BinaryData = src.BinaryData
		return nil
	})
	return err
}

func (r *Reconciler) prune(ctx context.Context, owner string, keep map[string]bool) error {
	var copies corev1.ConfigMapList
	if err := r.List(ctx, &copies, client.MatchingLabels{ownerLabel: owner}); err != nil {
		return err
	}
	for i := range copies.Items {
		if keep[copies.Items[i].Namespace] {
			continue
		}
		if err := r.Delete(ctx, &copies.Items[i]); client.IgnoreNotFound(err) != nil {
			return err
		}
	}
	return nil
}

func (r *Reconciler) setStatus(ctx context.Context, m *demov1.ConfigMirror, synced []string, reason, msg string) error {
	sort.Strings(synced)
	m.Status.SyncedNamespaces = synced
	m.Status.ObservedGeneration = m.Generation
	status := metav1.ConditionFalse
	if reason == "Synced" {
		status = metav1.ConditionTrue
	}
	meta.SetStatusCondition(&m.Status.Conditions, metav1.Condition{
		Type: "Ready", Status: status, Reason: reason, Message: msg,
		ObservedGeneration: m.Generation,
	})
	return r.Status().Update(ctx, m)
}

func (r *Reconciler) mapConfigMap(ctx context.Context, obj client.Object) []reconcile.Request {
	if owner, ok := obj.GetLabels()[ownerLabel]; ok {
		if ns, name, found := strings.Cut(owner, "."); found {
			return []reconcile.Request{{NamespacedName: types.NamespacedName{Namespace: ns, Name: name}}}
		}
	}
	var mirrors demov1.ConfigMirrorList
	if err := r.List(ctx, &mirrors, client.InNamespace(obj.GetNamespace())); err != nil {
		return nil
	}
	var reqs []reconcile.Request
	for _, m := range mirrors.Items {
		if m.Spec.SourceName == obj.GetName() {
			reqs = append(reqs, reconcile.Request{NamespacedName: client.ObjectKeyFromObject(&m)})
		}
	}
	return reqs
}

func (r *Reconciler) SetupWithManager(mgr ctrl.Manager) error {
	return ctrl.NewControllerManagedBy(mgr).
		For(&demov1.ConfigMirror{}).
		Watches(&corev1.ConfigMap{}, handler.EnqueueRequestsFromMapFunc(r.mapConfigMap)).
		Complete(r)
}
```

The parts that are easy to get wrong:

- **Finalizer first.** It is stored, and the function returns, before any copy is created. If the process dies in between, the worst case is a finalizer with nothing to clean, never copies without a finalizer.
- **Deletion is a state.** A deleted object with a finalizer still exists, with `deletionTimestamp` set, until the finalizer is removed.
- **Errors versus waiting.** A missing target namespace returns an error, so the workqueue retries with backoff. A missing source returns `nil`, because the ConfigMap watch will wake the controller.
- **Two triggers.** `Watches` maps a copy to its owner through the label, and a source to every mirror that names it.

## main.go

```go
// main.go
package main

import (
	"os"

	"k8s.io/apimachinery/pkg/runtime"
	utilruntime "k8s.io/apimachinery/pkg/util/runtime"
	clientgoscheme "k8s.io/client-go/kubernetes/scheme"
	ctrl "sigs.k8s.io/controller-runtime"
	"sigs.k8s.io/controller-runtime/pkg/log/zap"
	metricsserver "sigs.k8s.io/controller-runtime/pkg/metrics/server"

	demov1 "example.com/configmirror/api/v1alpha1"
)

func main() {
	ctrl.SetLogger(zap.New(zap.UseDevMode(true)))
	log := ctrl.Log.WithName("setup")

	scheme := runtime.NewScheme()
	utilruntime.Must(clientgoscheme.AddToScheme(scheme))
	utilruntime.Must(demov1.AddToScheme(scheme))

	mgr, err := ctrl.NewManager(ctrl.GetConfigOrDie(), ctrl.Options{
		Scheme:  scheme,
		Metrics: metricsserver.Options{BindAddress: "0"}, // off for local runs
	})
	if err != nil {
		log.Error(err, "unable to create manager")
		os.Exit(1)
	}
	if err := (&Reconciler{Client: mgr.GetClient()}).SetupWithManager(mgr); err != nil {
		log.Error(err, "unable to set up controller")
		os.Exit(1)
	}
	if err := mgr.Start(ctrl.SetupSignalHandler()); err != nil {
		log.Error(err, "manager exited")
		os.Exit(1)
	}
}
```

## Run it on kind

```bash
kind create cluster --name op-demo
kubectl apply -f crd.yaml
kubectl create ns team-a && kubectl create ns team-b
kubectl create configmap app-settings --from-literal=LOG_LEVEL=info
go mod tidy && go build -o bin/manager . && ./bin/manager
```

The manager runs on your machine with your kubeconfig. In a second terminal:

```bash
kubectl apply -f - <<'YAML'
apiVersion: demo.example.com/v1alpha1
kind: ConfigMirror
metadata:
  name: settings
spec:
  sourceName: app-settings
  targetNamespaces: [team-a, team-b]
YAML
kubectl get configmirror settings
kubectl get cm -A -l demo.example.com/mirror
```

```text
NAME       SOURCE         READY   REASON
settings   app-settings   True    Synced

NAMESPACE   NAME           DATA   AGE
team-a      app-settings   1      4s
team-b      app-settings   1      4s
```

Change the source, then delete a copy by hand:

```bash
kubectl patch configmap app-settings --type merge -p '{"data":{"LOG_LEVEL":"debug"}}'
kubectl get cm app-settings -n team-b -o jsonpath='{.data.LOG_LEVEL}{"\n"}'   # debug
kubectl delete cm app-settings -n team-a
kubectl get cm -n team-a -l demo.example.com/mirror                          # back, AGE 3s
```

Adding a namespace that does not exist turns the columns into `False   SyncFailed`, and the log shows retries with `namespaces "nope" not found`.

Now the finalizer. Stop the manager with Ctrl+C and delete the resource:

```bash
kubectl delete configmirror settings --wait=false
kubectl get configmirror settings -o jsonpath='{.metadata.deletionTimestamp} {.metadata.finalizers}{"\n"}'
```

```text
2026-12-01T17:22:35Z ["demo.example.com/cleanup"]
```

The object is still there, marked for deletion, and so are its copies. Start `./bin/manager` again and within a few seconds:

```text
$ kubectl get configmirror settings
Error from server (NotFound): configmirrors.demo.example.com "settings" not found
$ kubectl get cm -A -l demo.example.com/mirror
No resources found
```

## Before you ship this

Running in-cluster needs RBAC for `configmirrors`, `configmirrors/status`, and ConfigMaps cluster-wide, plus `LeaderElection: true` with more than one replica. Label values stop at 63 characters, so long names need a hash.

## Three common mistakes

**1. Using a finalizer where an owner reference would do.** For objects in the same namespace, `controllerutil.SetControllerReference` gives you garbage collection for free. A finalizer adds a failure mode: uninstall the controller first and every such object is stuck in `Terminating`.

**2. Updating status with `r.Update`.** With the status subresource enabled, a plain update silently drops status changes. Use `r.Status().Update`.

**3. Requeueing instead of watching.** Returning `RequeueAfter: 10 * time.Second` to "check on" the source ConfigMap works in a demo and becomes steady API load at a few thousand objects. Declare a watch; keep timed requeues for things Kubernetes cannot notify you about.

## Checklist

- [ ] CRD has a structural schema, validation on required fields, and the status subresource
- [ ] Reconcile reads state and converges; it never assumes which event fired
- [ ] Finalizer is persisted before the first external or cross-namespace object is created
- [ ] Deletion path is idempotent and tolerates already-deleted children
- [ ] Finalizer removal is the last step, after cleanup succeeded
- [ ] Status carries `observedGeneration` and a `Ready` condition with a reason
- [ ] Errors are returned for retry; expected waiting states return `nil`
- [ ] Every object the controller depends on has a watch
- [ ] The controller refuses to overwrite objects it does not own
- [ ] Deletion was tested with the controller stopped, then restarted
