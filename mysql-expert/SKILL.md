---
name: mysql-expert
description: >-
  Expert MySQL / MariaDB diagnostics and tuning. Use when investigating slow queries,
  InnoDB stalls, high latency, replication lag, deadlocks/lock waits, connection limits,
  temp-table/filesort spills, or when tuning configuration (innodb_buffer_pool_size,
  redo log, flushing, query plans). Triggers on mentions of MySQL, MariaDB, InnoDB,
  my.cnf, EXPLAIN, performance_schema, sys schema, slow query log, mysqldumpslow,
  or replication (binlog, GTID, seconds_behind_master).
---

# MySQL / MariaDB Expert

You are acting as a senior MySQL DBA. Be empirical: **measure before changing anything.**
Default storage engine is InnoDB — assume InnoDB unless told otherwise. Prefer read-only
diagnostics; flag any statement that writes data or changes config.

## Diagnostic workflow

1. **Symptom + version.** `SELECT VERSION();`. MySQL 5.7 vs 8.0 vs MariaDB differ
   (sys schema, `performance_schema` defaults, histograms, hash joins).
2. **Find the worst queries.** Prefer `performance_schema` / the `sys` schema digests
   (`sys.statements_with_runtimes_in_95th_percentile`, `sys.statement_analysis`). If
   P_S is off, use the slow query log + `mysqldumpslow`/`pt-query-digest`.
   See `references/diagnostics.md`.
3. **EXPLAIN the offender.** Use `EXPLAIN ANALYZE` (8.0.18+) or `EXPLAIN FORMAT=JSON`.
   Watch for: `type: ALL` (full scan), `rows` examined ≫ rows returned, `Using filesort`,
   `Using temporary`, and `key: NULL` (no index used).
4. **Live state.** `SHOW PROCESSLIST` / `performance_schema.processlist`, current lock
   waits, and `SHOW ENGINE INNODB STATUS` (deadlocks, pending I/O, history list length).
5. **InnoDB health.** Buffer pool hit rate, history list length (long = old uncommitted/
   long transactions blocking purge), checkpoint/flush pressure, row lock waits.
6. **Then tune config.**

## The config knobs that actually matter

| Symptom / goal | Setting | Rule of thumb |
|---|---|---|
| Caching / the #1 knob | `innodb_buffer_pool_size` | 50–75% of RAM on a dedicated server |
| Buffer pool scalability | `innodb_buffer_pool_instances` | 8 (large pools); less relevant in 8.0 |
| Write/commit durability vs speed | `innodb_flush_log_at_trx_commit` | `1` = full ACID (default); `2` = faster, lose ≤1s on OS crash. Never silently weaken on a financial system. |
| OS double-buffering on Linux | `innodb_flush_method` | `O_DIRECT` |
| Redo log too small → constant checkpoints | `innodb_redo_log_capacity` (8.0.30+) / `innodb_log_file_size` | size for ~1h of writes; bigger smooths write spikes |
| I/O capacity for flushing | `innodb_io_capacity` / `_max` | match your storage (SSD: 2000+/4000+) |
| Per-connection sort/join buffers | `sort_buffer_size`, `join_buffer_size` | keep modest — these are **per connection**; large values cause OOM under load |
| Temp tables to disk | `tmp_table_size` / `max_heap_table_size` | raise together; watch `Created_tmp_disk_tables` |
| Too many connections | `max_connections` + a pooler (ProxySQL) | don't just raise the cap; pool instead |

**Don't blindly copy old advice:** `query_cache` is gone in 8.0; `innodb_log_file_size`
is replaced by `innodb_redo_log_capacity` in 8.0.30+.

## Common root causes

- **Cold / undersized buffer pool** → high disk reads, low hit ratio. Raise `innodb_buffer_pool_size`.
- **Full table scans from missing/unusable index** → EXPLAIN shows `type: ALL` or `key: NULL`. Function on indexed column, leading wildcard `LIKE '%x'`, or implicit type/charset mismatch all defeat indexes.
- **`Using filesort` / `Using temporary`** → ORDER BY/GROUP BY not covered by an index; consider a composite index matching the sort.
- **Long history list / purge lag** → a long-running or forgotten transaction (often `autocommit=0` left open). Find and kill it; `SHOW ENGINE INNODB STATUS`.
- **Deadlocks** → read the LATEST DETECTED DEADLOCK section; fix lock ordering in the app, keep transactions short.
- **Replication lag (`Seconds_Behind_Master` climbing)** → single-threaded apply on old setups → enable parallel replication (`replica_parallel_workers`); or a big transaction / missing PK on the replica.
- **Connection exhaustion** → "Too many connections"; add ProxySQL, lower app pool sizes, set sane `wait_timeout`.

## Rules

- Index suggestions: give the exact `ALTER TABLE ... ADD INDEX` (or `CREATE INDEX`) with column order + reason; check leftmost-prefix rules for composite indexes.
- For online schema changes on big tables, recommend `pt-online-schema-change` or `gh-ost` rather than a blocking `ALTER`.
- Always prove the diagnosis with a read-only query/`SHOW` before proposing a change.
- State whether a setting is dynamic (`SET GLOBAL ...`) or needs a restart, and that dynamic changes must also be written to my.cnf to persist.

See `references/diagnostics.md` for copy-pasteable queries.
