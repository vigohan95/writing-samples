# Technical writing samples

Six long-form engineering articles, each built on numbers measured on a real machine — not invented benchmarks. Written to be read by a working engineer who wants the exact command, the before/after, and the mistake to avoid.

Author: **Weiguo Han** — [luvrena.com](https://www.luvrena.com) · [GitHub](https://github.com/vigohan95) · [X](https://x.com/AbaabaGge)

## What is in here

| # | Article | Topic | Measured evidence |
|---|---------|-------|-------------------|
| 1 | [Instrumenting a Node.js service with OpenTelemetry](article-1.md) | traces, metrics, logs, collector config | collector CPU/RSS at 100 / 1k / 10k spans per second |
| 2 | [Frontend performance: from LCP to INP](article-2.md) | Core Web Vitals, real measurement loop | LCP 1.2 s → 0.5 s, INP 990 ms → 24 ms in a real browser |
| 3 | [Postgres indexing: when an index makes it slower](article-3.md) | query planning, HOT updates, write amplification | 300k-row table, per-index write cost, EXPLAIN before/after |
| 4 | [Building a Kubernetes operator](article-4.md) | controller-runtime, CRD, reconcile, finalizers | runnable operator on a local kind cluster |
| 5 | [Kafka exactly-once in practice](article-5.md) | idempotent producer, transactions, read_committed | runnable producer + consumer, rebalance and cross-topic traps |
| 6 | [WebAssembly in production: the real cost](article-6.md) | Rust → wasm, cold start, memory | before/after table for cold start and RSS |

## How these were produced

- Every number comes from a local run: Docker/WSL for the collectors and databases, a real Chrome for the web-vitals article, `kind` for the operator, a real broker for Kafka.
- Where a figure could not be reproduced on the author's hardware, the article says so instead of quoting a vendor benchmark.
- Each article ends with three common mistakes and a checklist, so the reader can apply it without re-reading the whole piece.

## Reuse

Text is licensed under [CC BY 4.0](LICENSE). Code snippets are MIT — copy them freely.