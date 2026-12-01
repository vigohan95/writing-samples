# Frontend Performance: Finding and Fixing the Real Problem, from LCP to INP

Largest Contentful Paint (LCP) tells you how long the main content took to appear. Interaction to Next Paint (INP) tells you how long the page took to visibly respond to a click, tap, or key press. Google's Core Web Vitals documentation on web.dev rates LCP as good at 2.5 seconds or less and INP as good at 200 milliseconds or less, both judged at the 75th percentile of real page views.

A single number does not tell you what to fix, though. Both metrics split into phases, and each phase points to a different kind of fix. This article uses one loop for both: measure with phases, find the largest phase, apply the fix that belongs to that phase, measure again.

## Step 1: Measure both metrics with their phases

Save this as `vitals.js`. It has no dependencies and uses only browser APIs:

```js
// vitals.js: load it with a <script> tag or paste it into the DevTools console.
const report = (name, data) => {
  (window.__vitals ??= {})[name] = data;
  console.log(name, data);
};
const ms = (n) => Math.round(n);

// LCP, split into the four phases that tell you what to fix.
new PerformanceObserver((list) => {
  const lcp = list.getEntries().at(-1); // the latest candidate wins
  const nav = performance.getEntriesByType('navigation')[0];
  const res = lcp.url && performance.getEntriesByName(lcp.url)[0]; // empty for text LCPs
  const ttfb = nav.responseStart;
  const reqStart = res ? Math.max(ttfb, res.requestStart || res.startTime) : ttfb;
  const resEnd = res ? Math.max(reqStart, res.responseEnd) : ttfb;
  report('LCP', {
    value: ms(lcp.startTime),
    element: lcp.element?.tagName,
    ttfb: ms(ttfb),
    resourceLoadDelay: ms(reqStart - ttfb),
    resourceLoadDuration: ms(resEnd - reqStart),
    elementRenderDelay: ms(lcp.startTime - resEnd),
  });
}).observe({ type: 'largest-contentful-paint', buffered: true });

// INP candidate: the slowest interaction so far, split into its three phases.
let worst = { duration: 0, busy: 0 };
new PerformanceObserver((list) => {
  for (const e of list.getEntries()) {
    if (!e.interactionId) continue;
    const busy = e.processingEnd - e.processingStart;
    // pointerup and click share one interaction: on a tie keep the event whose handlers ran longest.
    if (e.duration < worst.duration || (e.duration === worst.duration && busy <= worst.busy)) continue;
    worst = { duration: e.duration, busy };
    report('INP', {
      value: e.duration,
      event: e.name,
      inputDelay: ms(e.processingStart - e.startTime),
      processing: ms(busy),
      presentationDelay: ms(e.startTime + e.duration - e.processingEnd),
    });
  }
}).observe({ type: 'event', durationThreshold: 16, buffered: true });
```

Because of `buffered: true`, pasting it into the console after a page has loaded still reports that load. Two caveats: the script tracks the single slowest interaction, which matches INP only on pages with fewer than 50 interactions, and I tested it in Chrome 158 only, so check other engines before relying on it.

A console snippet describes your machine. What Google assesses is field data, so in production send the same values to your analytics. The `web-vitals` library does this and offers an attribution build with the same phase breakdown.

## Step 2: Let the LCP phases choose the fix

| Phase | A large value means | Fixes that apply |
|---|---|---|
| TTFB | The HTML itself arrived late | Cache HTML, use a CDN, remove redirects |
| Resource load delay | The browser discovered the LCP resource late | Put it in the HTML, drop lazy loading, raise its priority |
| Resource load duration | The file is slow to download | Compress, serve responsive sizes, use a CDN |
| Element render delay | It was downloaded but could not paint | Remove render-blocking scripts and styles, avoid client-only rendering |

My test page starts with two common problems: a third-party script sits in the `<head>` without `defer`, and the hero image is created by JavaScript and lazy-loaded:

```html
<head>
  <script src="/analytics.js"></script>
</head>
<body>
  <h1>Autumn sale</h1>
  <div id="hero"></div>
  <script>
    document.addEventListener('DOMContentLoaded', () => {
      const img = new Image(1200, 600);
      img.loading = 'lazy';
      img.src = '/hero.svg';
      document.getElementById('hero').append(img);
    });
  </script>
</body>
```

The snippet reported an LCP of 1232 ms, of which 723 ms was resource load delay and only 310 ms was the download. Compressing the image would have been wasted effort. The browser did not know the image existed until the blocking script had finished and the DOM was ready. The fix is to make the image discoverable in the HTML and to stop the script from blocking the parser:

```html
<head>
  <script src="/analytics.js" defer></script>
</head>
<body>
  <h1>Autumn sale</h1>
  <img src="/hero.svg" width="1200" height="600" fetchpriority="high" alt="Autumn sale banner">
</body>
```

## Step 3: Let the INP phases choose the fix

INP has three phases. Input delay is time the event waited because the main thread was busy with something else. Processing duration is your own event handlers. Presentation delay is the rendering work before the next frame appears.

Save the next file as `inp-demo.html` beside `vitals.js` and open it in Chrome with the console visible. Click the button, read the `INP` line, then add `?fix` to the URL and repeat. On a fast desktop the fixed version may print no `INP` line at all, because the Event Timing API does not report interactions shorter than 16 ms. Turn on 4× CPU throttling in the DevTools Performance panel to see both.

```html
<!doctype html>
<meta charset="utf-8">
<title>INP demo</title>
<button id="filter">Filter 20,000 rows</button>
<p id="status">idle</p>
<ul id="list"></ul>
<script src="vitals.js"></script>
<script>
  const statusEl = document.getElementById('status');
  const listEl = document.getElementById('list');
  const rows = Array.from({ length: 20000 }, (_, i) => ({ id: i, name: `Item ${i}` }));

  // Deliberately expensive per-row work: a stand-in for formatting or fuzzy matching.
  function matches(row) {
    let h = row.id;
    for (let i = 0; i < 2000; i++) h = (h * 31 + i) % 1000003;
    return h % 3 === 0;
  }

  function render(found) {
    listEl.innerHTML = found.slice(0, 100).map((r) => `<li>${r.name}</li>`).join('');
    statusEl.textContent = `${found.length} matches`;
  }

  // Before: one long task. Nothing can paint until it finishes.
  function filterBlocking() {
    render(rows.filter(matches));
  }

  // After: paint feedback first, then work in slices of about 40 ms.
  const yieldToMain = () =>
    globalThis.scheduler?.yield ? scheduler.yield() : new Promise((r) => setTimeout(r, 0));

  async function filterYielding() {
    statusEl.textContent = 'Filtering…';
    await yieldToMain();
    const found = [];
    let sliceStart = performance.now();
    for (const row of rows) {
      if (matches(row)) found.push(row);
      if (performance.now() - sliceStart > 40) {
        await yieldToMain();
        sliceStart = performance.now();
      }
    }
    render(found);
  }

  const fixed = location.search.includes('fix');
  document.getElementById('filter').addEventListener('click', fixed ? filterYielding : filterBlocking);
</script>
```

In the blocking version almost the whole INP is processing duration, so the handler is the thing to change. The fixed version does three things in order: it updates the status text, it yields so the browser can paint that update, and it continues in slices short enough that the page can respond in between.

## Step 4: Before and after

These are local example numbers, not a benchmark. I loaded each variant 9 times in headless Chrome 158 at 1350×940 with the cache disabled and 4× CPU throttling applied through the DevTools protocol, and took the median of what `vitals.js` reported. A local Node.js server delayed `analytics.js` by 500 ms and the hero image by 300 ms to stand in for network latency, so the absolute LCP values are a product of those delays. What carries over to a real site is which phase moved.

| Milliseconds, median of 9 runs | Before | After |
|---|---|---|
| **LCP** | 1232 | 536 |
| TTFB | 6 | 6 |
| Resource load delay | 723 | 45 |
| Resource load duration | 310 | 311 |
| Element render delay | 190 | 173 |
| **INP** | 872 | 24 |
| Input delay | 2 | 2 |
| Processing duration | 793 | 6 |
| Presentation delay | 68 | 13 |
| Click until the filter finished | 791 | 887 |

Each row is its own median, so phases do not add up exactly. Across runs LCP ranged from 1124 to 1452 ms before and 504 to 580 ms after; INP ranged from 832 to 912 ms before and 16 to 40 ms after. INP values are multiples of 8 because the Event Timing API rounds durations.

Read the last row carefully. Yielding did not make the filter faster. It finished about 12% later, because the browser now does other work between slices. The page simply stopped ignoring the user while it ran. If the total is too slow for your users, the answer is less work on the main thread: debounce, render fewer rows, or move the computation to a Web Worker.

## Three common mistakes

**1. Treating a lab score as the result.** A standard Lighthouse audit runs one load on one machine with nobody interacting, so it reports no INP at all, only Total Blocking Time. Use lab runs to compare a change, as above, and field data to decide whether there is a problem.

**2. Hiding the LCP image from the browser.** `loading="lazy"` on a hero image, a CSS background, or an image inserted by JavaScript all produce the same signature: a large resource load delay next to a short load duration. No amount of image compression fixes that.

**3. Yielding without showing anything.** Wrapping a handler in `setTimeout` makes the INP number look good, since the next paint happens quickly, but the user still stares at an unchanged screen. Paint real feedback before you yield, and check the total time as well as INP.

## Checklist

- [ ] LCP and INP are collected from real users and read at the 75th percentile
- [ ] The LCP element is the one you expected
- [ ] The largest LCP phase was identified before anything was changed
- [ ] The LCP image is in the initial HTML, not lazy-loaded, with `fetchpriority="high"` and explicit dimensions
- [ ] No script in the `<head>` loads without `defer` or `async`
- [ ] The slowest interaction and its largest phase are known
- [ ] Handlers paint feedback first and yield at least every 50 ms during long work
- [ ] Changes were re-measured over several runs under CPU throttling, comparing medians
- [ ] Total task time was checked alongside INP
