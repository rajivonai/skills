# PostgreSQL diagnostic queries

All read-only unless marked **[WRITE]**. Tested on PG 12+. Run in `psql`.

## Setup: pg_stat_statements (do this once)

```sql
-- In postgresql.conf: shared_preload_libraries = 'pg_stat_statements'  (needs restart)
CREATE EXTENSION IF NOT EXISTS pg_stat_statements;
```

## Top queries (where is time going?)

```sql
SELECT
  round(total_exec_time::numeric, 1)            AS total_ms,
  calls,
  round(mean_exec_time::numeric, 2)             AS mean_ms,
  round((100 * total_exec_time /
        sum(total_exec_time) OVER ())::numeric, 1) AS pct,
  rows,
  query
FROM pg_stat_statements
ORDER BY total_exec_time DESC
LIMIT 20;
```

Reset the stats window when you start a fresh measurement: `SELECT pg_stat_statements_reset();` **[WRITE]**

## Explain a query properly

```sql
EXPLAIN (ANALYZE, BUFFERS, VERBOSE, FORMAT TEXT)
<your query here>;
```
Read for: Seq Scan on large tables, `rows=` estimate vs `actual rows`, `Buffers: ... read=` (cache misses), and the most expensive node (deepest/highest actual time).

## Activity, waits & locks (live state)

```sql
-- Active sessions, what they wait on, how long they've run
SELECT pid, usename, state, wait_event_type, wait_event,
       now() - query_start AS run_time,
       left(query, 80) AS query
FROM pg_stat_activity
WHERE state <> 'idle'
ORDER BY run_time DESC NULLS LAST;
```

```sql
-- Blocking tree: who is blocking whom
SELECT blocked.pid       AS blocked_pid,
       blocked.query     AS blocked_query,
       blocking.pid      AS blocking_pid,
       blocking.query    AS blocking_query
FROM pg_stat_activity blocked
JOIN pg_locks bl ON bl.pid = blocked.pid AND NOT bl.granted
JOIN pg_locks gl ON gl.locktype = bl.locktype
   AND gl.database IS NOT DISTINCT FROM bl.database
   AND gl.relation IS NOT DISTINCT FROM bl.relation
   AND gl.page     IS NOT DISTINCT FROM bl.page
   AND gl.tuple    IS NOT DISTINCT FROM bl.tuple
   AND gl.transactionid IS NOT DISTINCT FROM bl.transactionid
   AND gl.granted
JOIN pg_stat_activity blocking ON blocking.pid = gl.pid;
```

```sql
-- Long idle-in-transaction (vacuum killers)
SELECT pid, usename, now() - xact_start AS xact_age, state, left(query,80)
FROM pg_stat_activity
WHERE state = 'idle in transaction'
ORDER BY xact_start;
```

Cancel / terminate (use the gentler one first) **[WRITE]**:
```sql
SELECT pg_cancel_backend(<pid>);     -- cancel current query
SELECT pg_terminate_backend(<pid>);  -- kill the connection
```

## Vacuum & dead tuples

```sql
SELECT relname,
       n_live_tup, n_dead_tup,
       round(100 * n_dead_tup / NULLIF(n_live_tup + n_dead_tup, 0), 1) AS dead_pct,
       last_autovacuum, last_autoanalyze
FROM pg_stat_user_tables
ORDER BY n_dead_tup DESC
LIMIT 20;
```

## Index usage (missing & unused)

```sql
-- Unused indexes (candidates to drop) — ignore on a freshly started server
SELECT schemaname, relname AS table, indexrelname AS index,
       idx_scan, pg_size_pretty(pg_relation_size(indexrelid)) AS size
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY pg_relation_size(indexrelid) DESC;
```

```sql
-- Tables with heavy sequential scans (candidates for an index)
SELECT relname, seq_scan, idx_scan,
       seq_tup_read, n_live_tup
FROM pg_stat_user_tables
WHERE seq_scan > 0
ORDER BY seq_tup_read DESC
LIMIT 20;
```

Add an index without blocking writes **[WRITE]**:
```sql
CREATE INDEX CONCURRENTLY idx_orders_customer_created
  ON orders (customer_id, created_at DESC);
```

## Sizes & cache hit ratio

```sql
-- Biggest tables (incl. indexes & toast)
SELECT relname,
       pg_size_pretty(pg_total_relation_size(relid)) AS total
FROM pg_catalog.pg_statio_user_tables
ORDER BY pg_total_relation_size(relid) DESC
LIMIT 20;

-- Cache hit ratio (want > 0.99 for a hot OLTP DB)
SELECT sum(heap_blks_hit) / NULLIF(sum(heap_blks_hit + heap_blks_read),0) AS heap_hit_ratio
FROM pg_statio_user_tables;
```

## Replication

```sql
-- On primary: lag per replica
SELECT client_addr, state, sent_lsn, replay_lsn,
       pg_wal_lsn_diff(sent_lsn, replay_lsn) AS replay_lag_bytes
FROM pg_stat_replication;

-- On replica: how far behind in time
SELECT now() - pg_last_xact_replay_timestamp() AS replica_lag;
```

## Current non-default settings (quick config audit)

```sql
SELECT name, setting, unit, source
FROM pg_settings
WHERE source NOT IN ('default','override')
ORDER BY name;
```
