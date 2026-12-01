# Postgres Indexing Strategy: When Adding an Index Makes Things Slower

"Add an index" is the reflex answer to a slow query, and on a small table it rarely hurts. On a busy table, every index is a second data structure that Postgres maintains on each write, and one more option the planner may choose for queries you never meant to touch. This article measures three ways an extra index made a workload slower, then gives a procedure for deciding whether an index earns its place.

## Test setup, and how to read the numbers

Everything ran on PostgreSQL 16.16 from the official `postgres:16` image with default settings (`shared_buffers` 128 MB, `random_page_cost` 4), in Docker under WSL2 on a 16-core Windows machine. These are local example numbers, not benchmarks. Absolute times will differ on your hardware, so rerun the SQL and compare ratios and plan shapes.

```bash
docker run -d --name idxlab -e POSTGRES_PASSWORD=lab postgres:16
docker exec -it idxlab psql -U postgres
```

Inside `psql`, run `\timing on` first.

## Case 1: every index taxes every insert

Two identical tables. One has only its primary key; the other also carries four single-column indexes of the kind that pile up over a few years.

```sql
CREATE TABLE src AS
SELECT 1 + floor(random() * 1000)::int AS customer_id,
       CASE WHEN random() < 0.9 THEN 'active' ELSE 'archived' END AS status,
       now() - (1000000 - g) * interval '1 second' AS created_at,
       md5(g::text) AS payload
FROM generate_series(1, 1000000) g;

CREATE TABLE ev_plain (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  customer_id int         NOT NULL,
  status      text        NOT NULL,
  created_at  timestamptz NOT NULL,
  payload     text        NOT NULL
);
CREATE TABLE ev_indexed (LIKE ev_plain INCLUDING ALL);
CREATE INDEX ON ev_indexed (customer_id);
CREATE INDEX ON ev_indexed (status);
CREATE INDEX ON ev_indexed (created_at);
CREATE INDEX ON ev_indexed (payload);

INSERT INTO ev_plain   (customer_id, status, created_at, payload) SELECT * FROM src;
INSERT INTO ev_indexed (customer_id, status, created_at, payload) SELECT * FROM src;
```

| Insert of 1M rows | Primary key only | Plus 4 indexes |
|---|---|---|
| Median of 10 runs | 6.3 s | 32.6 s |
| Range | 3.7 to 13.8 s | 26.3 to 38.7 s |
| WAL written | 181 MB | 500 MB |
| Index size afterwards | 21 MB | 130 MB |

The machine was noisy, but the two ranges do not overlap: the indexed table took about five times as long and wrote 2.8 times the WAL. WAL is what replicas replay and backups archive, so that cost travels.

The indexes are not equally expensive. With one extra index at a time (median of 3 runs, in a batch where the baseline measured 3.7 s), `created_at` cost 3.8 s, `status` 6.7 s, `customer_id` 8.6 s, and `payload` 10.7 s. Timestamps arrive in order and always land on the rightmost leaf page, which is the cheap case. A hash like `payload` lands anywhere in the tree, which is the expensive one.

## Case 2: an index on a hot column switches off HOT updates

When an `UPDATE` changes no indexed column and the new row version fits on the same page, Postgres performs a heap-only tuple (HOT) update and skips index maintenance entirely. Index a column that changes on every write and that shortcut is gone for the whole table.

```sql
CREATE TABLE sessions (
  id        int PRIMARY KEY,
  user_id   int         NOT NULL,
  last_seen timestamptz NOT NULL,
  data      text        NOT NULL
) WITH (fillfactor = 80);
INSERT INTO sessions
SELECT g, g % 50000, now(), repeat('x', 100) FROM generate_series(1, 1000000) g;
-- Second variant only:
-- CREATE INDEX sessions_last_seen_idx ON sessions (last_seen);
VACUUM ANALYZE sessions;

-- Run this statement five times:
UPDATE sessions SET last_seen = clock_timestamp() WHERE id % 5 = 0;

SELECT n_tup_upd, n_tup_hot_upd FROM pg_stat_user_tables WHERE relname = 'sessions';
SELECT pg_size_pretty(pg_indexes_size('sessions'));
```

| 5 updates of 200k rows each | No index on `last_seen` | Index on `last_seen` |
|---|---|---|
| Total time (one run) | 5.8 s | 15.6 s |
| HOT updates out of 1,000,000 | 1,000,000 | 0 |
| WAL written | 231 MB | 390 MB |
| Total index size, before and after | 21 MB, 21 MB | 28 MB, 71 MB |

Look at the last row. The primary key index grew from 21 MB to 43 MB although no `id` ever changed. One indexed column changing is enough to force a new entry into every index on the table.

## Case 3: a new index hijacks a query that was already fast

The table has 2 million events, one per second. Customer 4242 churned long ago, so its 2,000 rows are the oldest in the table.

```sql
CREATE TABLE events (LIKE ev_plain INCLUDING ALL);
INSERT INTO events (customer_id, status, created_at, payload)
SELECT CASE WHEN g <= 2000 THEN 4242 ELSE 1 + floor(random() * 1000)::int END,
       CASE WHEN random() < 0.9 THEN 'active' ELSE 'archived' END,
       now() - (2000000 - g) * interval '1 second',
       md5(g::text)
FROM generate_series(1, 2000000) g;
CREATE INDEX events_customer_idx ON events (customer_id);
VACUUM ANALYZE events;

EXPLAIN (ANALYZE, BUFFERS)
SELECT * FROM events WHERE customer_id = 4242 ORDER BY created_at DESC LIMIT 10;
```

With only the `customer_id` index the plan is what you would hope for. All plans below are trimmed to the lines and fields that matter:

```text
Limit  (cost=6129.54..6129.56 rows=10 width=60) (actual time=0.598..0.601 rows=10 loops=1)
  Buffers: shared hit=30
  ->  Sort  (actual time=0.597..0.598 rows=10 loops=1)
        Sort Method: top-N heapsort  Memory: 27kB
        ->  Bitmap Heap Scan on events  (actual time=0.080..0.293 rows=2000 loops=1)
              ->  Bitmap Index Scan on events_customer_idx  (actual time=0.069..0.069 rows=2000 loops=1)
Execution Time: 0.624 ms
```

Now someone adds an index for a different report and reruns the same query:

```sql
CREATE INDEX events_created_idx ON events (created_at);
ANALYZE events;
```

```text
Limit  (cost=0.43..410.69 rows=10 width=60) (actual time=315.179..315.182 rows=10 loops=1)
  Buffers: shared hit=5459 read=30130
  ->  Index Scan Backward using events_created_idx on events  (actual time=315.177..315.178 rows=10 loops=1)
        Filter: (customer_id = 4242)
        Rows Removed by Filter: 1998000
Execution Time: 315.202 ms
```

From 0.6 ms to 315 ms, about 500 times slower, with no change to the query. The planner assumes a customer's rows are spread evenly through time, so walking the new index backwards from the newest row looks cheap (estimated cost 410 against 6129). For a typical customer that guess holds: customer 77 took 1.0 ms on the same plan, which is why this passes testing. For customer 4242 the scan discards 1,998,000 rows before it finds the first match.

The fix is an index that matches the query's shape, equality column first and sort column second:

```sql
CREATE INDEX events_customer_created_idx ON events (customer_id, created_at DESC);
```

```text
Limit  (cost=0.43..39.23 rows=10 width=60) (actual time=0.013..0.015 rows=10 loops=1)
  Buffers: shared hit=4
  ->  Index Scan using events_customer_created_idx on events  (actual time=0.012..0.014 rows=10 loops=1)
        Index Cond: (customer_id = 4242)
Execution Time: 0.025 ms
```

## Deciding whether an index earns its place

1. Capture the target query with `EXPLAIN (ANALYZE, BUFFERS)` before and after, on data shaped like production.
2. Rerun the table's other frequent queries. Case 3 only shows up if you look.
3. Check how write-heavy the table is, and what share of its updates are HOT:

```sql
SELECT relname, n_tup_upd, n_tup_hot_upd,
       round(100.0 * n_tup_hot_upd / nullif(n_tup_upd, 0), 1) AS hot_pct
FROM pg_stat_user_tables
ORDER BY n_tup_upd DESC
LIMIT 10;
```

4. After a representative period, list the indexes nothing has read:

```sql
SELECT s.relname, s.indexrelname, s.idx_scan,
       pg_size_pretty(pg_relation_size(s.indexrelid)) AS size
FROM pg_stat_user_indexes s
JOIN pg_index i USING (indexrelid)
WHERE s.idx_scan = 0 AND NOT i.indisunique
ORDER BY pg_relation_size(s.indexrelid) DESC;
```

In my lab database this listed all four extra indexes from Case 1: 73 MB, 21 MB, 8 MB, and 6 MB of structure that slowed every insert and was never read. These counters are kept per server, so check replicas before dropping anything.

## Three common mistakes

**1. Indexing a low-cardinality column on its own.** On the `events` table, 90% of rows have `status = 'active'`. With an index on `status`, the planner still chose a sequential scan for that filter (about 220 ms). When I forced the index with `enable_seqscan = off` and `enable_bitmapscan = off`, it took 269 to 487 ms. The index costs writes and helps nothing. If the rare value is what you query, use a partial index such as `CREATE INDEX ON events (created_at) WHERE status = 'archived'`.

**2. Testing a new index only against the query it was written for.** In Case 3 the new index was fine for its own report and for typical customers. The regression appeared in another query with an unusual parameter. Test with skewed values, not only average ones.

**3. Never removing anything.** Indexes are added during incidents and outlive the queries they served. Without a scheduled review of `pg_stat_user_indexes`, the write tax from Case 1 only grows.

## Checklist

- [ ] The slow query was captured with `EXPLAIN (ANALYZE, BUFFERS)` before any change
- [ ] The index matches the query shape: equality columns first, then the sort column
- [ ] The plan was rechecked after `ANALYZE`, with both typical and skewed parameter values
- [ ] Other frequent queries on the table were rerun and their plans did not change
- [ ] The indexed columns are not rewritten on every update, or the lost HOT updates are an accepted cost
- [ ] Write time and WAL volume were compared before and after on a copy of the data
- [ ] On a live table the index is built with `CREATE INDEX CONCURRENTLY`
- [ ] Zero-scan indexes are reviewed on a schedule and dropped after checking replicas
