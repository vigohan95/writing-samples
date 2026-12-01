# Instrumenting a Node.js Service with OpenTelemetry: Traces, Metrics, and Logs Through a Collector

Most OpenTelemetry walkthroughs end when a trace shows up somewhere. This one wires all three signals from an Express service through an OpenTelemetry Collector and gives you a command after each step that proves the signal arrived. You do not need a backend account. The Collector prints what it receives and exposes metrics on a Prometheus endpoint, so every check is a `curl` or a `grep`.

I ran everything below with Node.js 24.15, Collector contrib 0.166.0, `@opentelemetry/sdk-node` 0.301.2, `sdk-logs` and `sdk-metrics` 3.1.1, Express 5.3, and pino 10.4. The outputs are copied from that run and shortened only where marked with `…`.

## How the pieces fit

```text
orders-api (Node.js) --OTLP/HTTP :4318--> Collector --> debug exporter (stdout)
                                                    \-> Prometheus endpoint :8889
```

The service knows a single address. Where telemetry goes after that is the Collector's job, so you can change backends later by editing YAML instead of redeploying code. I use OTLP over HTTP (port 4318) throughout because it is easy to poke at with `curl` and passes through ordinary proxies. OTLP over gRPC (port 4317) works the same way with the `-grpc` exporter packages.

## Step 1: Start the Collector

Create `docker-compose.yaml`:

```yaml
services:
  otel-collector:
    image: otel/opentelemetry-collector-contrib:0.166.0
    command: ["--config=/etc/otelcol/config.yaml"]
    volumes:
      - ./otel-collector-config.yaml:/etc/otelcol/config.yaml:ro
    ports:
      - "4318:4318"   # OTLP/HTTP in
      - "8889:8889"   # Prometheus scrape endpoint (metrics out)
      - "13133:13133" # health check
```

Then `otel-collector-config.yaml` in the same directory:

```yaml
receivers:
  otlp:
    protocols:
      http:
        endpoint: 0.0.0.0:4318

processors:
  memory_limiter:
    check_interval: 1s
    limit_mib: 256
  batch:
    timeout: 2s

exporters:
  debug:
    verbosity: detailed
  prometheus:
    endpoint: 0.0.0.0:8889

extensions:
  health_check:
    endpoint: 0.0.0.0:13133

service:
  extensions: [health_check]
  pipelines:
    traces:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]
    metrics:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug, prometheus]
    logs:
      receivers: [otlp]
      processors: [memory_limiter, batch]
      exporters: [debug]
```

Three details are easy to miss. Each signal needs its own pipeline, and a receiver that no pipeline references does nothing. `memory_limiter` comes first so the Collector refuses data under memory pressure instead of getting killed. And the receiver endpoint is spelled out as `0.0.0.0:4318` for a reason covered in the mistakes section.

Start it and check that it is healthy:

```bash
docker compose up -d
curl -s localhost:13133
```

```json
{"status":"Server available","upSince":"2026-12-01T06:38:23.990078595Z","uptime":"31.975445243s"}
```

## Step 2: Install the packages

```bash
npm init -y
npm install express pino @opentelemetry/api @opentelemetry/sdk-node \
  @opentelemetry/auto-instrumentations-node \
  @opentelemetry/sdk-metrics @opentelemetry/sdk-logs \
  @opentelemetry/exporter-trace-otlp-http \
  @opentelemetry/exporter-metrics-otlp-http \
  @opentelemetry/exporter-logs-otlp-http
```

## Step 3: Configure the SDK

Save this as `instrumentation.js`:

```js
// instrumentation.js: must be loaded before any application module
const { NodeSDK } = require('@opentelemetry/sdk-node');
const { getNodeAutoInstrumentations } = require('@opentelemetry/auto-instrumentations-node');
const { OTLPTraceExporter } = require('@opentelemetry/exporter-trace-otlp-http');
const { OTLPMetricExporter } = require('@opentelemetry/exporter-metrics-otlp-http');
const { OTLPLogExporter } = require('@opentelemetry/exporter-logs-otlp-http');
const { PeriodicExportingMetricReader } = require('@opentelemetry/sdk-metrics');
const { BatchLogRecordProcessor } = require('@opentelemetry/sdk-logs');

// Exporters default to http://localhost:4318; override with OTEL_EXPORTER_OTLP_ENDPOINT.
const sdk = new NodeSDK({
  serviceName: 'orders-api',
  traceExporter: new OTLPTraceExporter(),
  metricReaders: [
    new PeriodicExportingMetricReader({
      exporter: new OTLPMetricExporter(),
      exportIntervalMillis: 5000,
    }),
  ],
  logRecordProcessors: [new BatchLogRecordProcessor({ exporter: new OTLPLogExporter() })],
  instrumentations: [getNodeAutoInstrumentations()],
});
sdk.start();

for (const signal of ['SIGTERM', 'SIGINT']) {
  process.on(signal, () => sdk.shutdown().finally(() => process.exit(0)));
}
```

`getNodeAutoInstrumentations()` patches `http`, Express, and pino, among others. The pino instrumentation does two things without any change to your logging calls: it adds `trace_id` and `span_id` to every line written inside a request, and it forwards each record to the Logs SDK, which ships it over OTLP. The five-second metric interval is for the demo; the default is 60 seconds.

## Step 4: The service

`app.js` imports only `@opentelemetry/api`, never the SDK, which keeps business code independent of how telemetry is exported:

```js
const express = require('express');
const pino = require('pino');
const { trace, metrics, SpanStatusCode } = require('@opentelemetry/api');

const logger = pino();
const tracer = trace.getTracer('orders-api');
const ordersProcessed = metrics
  .getMeter('orders-api')
  .createCounter('orders.processed', { description: 'Order lookups by outcome' });

async function loadOrder(id) {
  return tracer.startActiveSpan('load-order', async (span) => {
    try {
      span.setAttribute('order.id', id);
      await new Promise((resolve) => setTimeout(resolve, 50)); // stand-in for a DB call
      if (id === 0) throw new Error('order not found');
      return { id, total: 42.5 };
    } catch (err) {
      span.recordException(err);
      span.setStatus({ code: SpanStatusCode.ERROR, message: err.message });
      throw err;
    } finally {
      span.end();
    }
  });
}

const app = express();

app.get('/orders/:id', async (req, res) => {
  const id = Number(req.params.id);
  try {
    const order = await loadOrder(id);
    ordersProcessed.add(1, { outcome: 'ok' });
    logger.info({ orderId: id }, 'order loaded');
    res.json(order);
  } catch (err) {
    ordersProcessed.add(1, { outcome: 'error' });
    logger.error({ orderId: id }, err.message);
    res.status(404).json({ error: err.message });
  }
});

app.listen(3000, () => logger.info('orders-api listening on :3000'));
```

Two patterns here are worth copying. `startActiveSpan` makes the new span the current one, so anything created inside the callback attaches to it, and the `finally` block guarantees the span ends even when the call throws. The counter is tagged with `outcome` and never with the order ID, because every distinct attribute value becomes its own time series in the metrics backend.

## Step 5: Run it and verify each signal

```bash
node --require ./instrumentation.js app.js
```

In a second terminal, send one good and one failing request:

```bash
curl -s localhost:3000/orders/42   # {"id":42,"total":42.5}
curl -s localhost:3000/orders/0    # {"error":"order not found"}
```

The service's own stdout already shows log correlation working (line shortened):

```text
{"level":30,…,"trace_id":"6eeca7aca6d3fd16b004f0f02ad05278","span_id":"a7825377c1799785","orderId":42,"msg":"order loaded"}
```

**Traces.** Count the span names the Collector received:

```bash
docker compose logs --no-log-prefix otel-collector | grep -E "^ +Name +:" | sort | uniq -c
```

```text
      2     Name           : GET /orders/:id
      2     Name           : load-order
      2     Name           : middleware - patched
      2     Name           : request handler
      2     Name           : request handler - /orders/:id
```

Two requests, five spans each: four from auto-instrumentation plus the manual `load-order`. Now confirm the failure was recorded:

```bash
docker compose logs --no-log-prefix otel-collector | grep -A1 "Status code .*: Error"
```

```text
    Status code    : Error
    Status message : order not found
```

Only the manual span is marked as an error. The HTTP server span for the 404 keeps status `Unset`, because by convention a 4xx is the client's mistake, not the server's.

**Metrics.** Wait about ten seconds for an export, then scrape the Collector:

```bash
curl -s localhost:8889/metrics | grep ^orders_processed_total
```

```text
orders_processed_total{instance="8207455e-…",job="orders-api",…,outcome="error"} 1
orders_processed_total{instance="8207455e-…",job="orders-api",…,outcome="ok"} 1
```

The same endpoint also carries `http_server_request_duration_seconds` histograms and Node.js runtime metrics that needed no code at all.

**Logs.** Find the record for the successful request:

```bash
docker compose logs --no-log-prefix otel-collector | grep -A5 "Body: Str(order loaded)"
```

```text
Body: Str(order loaded)
Attributes:
     -> orderId: Int(42)
Trace ID: 6eeca7aca6d3fd16b004f0f02ad05278
Span ID: a7825377c1799785
Flags: 1
```

**Correlation.** That trace ID is the one the service printed. Count how often the Collector saw it:

```bash
docker compose logs otel-collector | grep -c 6eeca7aca6d3fd16b004f0f02ad05278
```

In my run the answer was `6`: five spans and one log record joined by a single ID. That join is the reason to send all three signals through one pipeline.

Stop the service with Ctrl+C. The signal handler calls `sdk.shutdown()`, which flushes whatever is still buffered.

## Step 6: Point the Collector at a real backend

Once the checks pass, add an exporter for your backend and list it next to `debug` in each pipeline. In 0.166.0 the OTLP/HTTP exporter is called `otlp_http` (older releases used `otlphttp`):

```yaml
exporters:
  otlp_http:
    endpoint: https://otlp.example.com
    headers:
      authorization: "Bearer ${env:BACKEND_TOKEN}"
```

Replace the endpoint and header with your vendor's values, then check the file before restarting. `validate` exits with status 0 when the configuration is sound:

```bash
docker compose run --rm -e BACKEND_TOKEN=test otel-collector validate --config=/etc/otelcol/config.yaml
```

The application does not change at all, which was the point of putting a Collector in the middle.

## Three common mistakes

**1. Starting the SDK after the application modules.** Auto-instrumentation patches modules as they load. When I required `express` and `pino` before `instrumentation.js`, the Collector received only the manual `load-order` spans. The HTTP and Express spans were gone, log lines lost their `trace_id`, and nothing reported an error. Keep `--require` in the start command itself, for example in the `start` script of `package.json`.

**2. Copying snippets written for older SDK versions.** In `sdk-logs` 3.x, `BatchLogRecordProcessor` takes an options object. The older positional form, `new BatchLogRecordProcessor(exporter)`, still constructs without throwing. In my test traces and metrics kept flowing and not one log record reached the Collector. When a single signal is missing, compare constructor signatures with the installed version before debugging the network.

**3. Leaving the OTLP receiver on its default address inside a container.** Without `endpoint: 0.0.0.0:4318`, the receiver in 0.166.0 listened on `127.0.0.1:4318` inside the container, and requests to the published port failed with `curl: (56) Recv failure: Connection reset by peer`. The port mapping still looks correct in `docker compose ps`, which makes this slow to spot.

## Checklist

- [ ] `curl -s localhost:13133` returns `Server available`
- [ ] The SDK loads through `--require` before any application code
- [ ] `serviceName` is set, so signals are not filed under `unknown_service`
- [ ] The Collector config has a pipeline for each of traces, metrics, and logs
- [ ] Span names, a counter value, and a log body were each checked separately
- [ ] One `trace_id` appears in both a span and a log record
- [ ] Metric attributes are low-cardinality (`outcome`, not `order.id`)
- [ ] `SIGTERM` calls `sdk.shutdown()` so the last batch is flushed
- [ ] The image tag and npm versions are pinned
- [ ] Before production: the `debug` exporter is removed or quieted, and the metric interval is back to its default
