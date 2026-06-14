# MySQL / MariaDB diagnostic queries

Read-only unless marked **[WRITE]**. Most `sys` queries need `performance_schema = ON`
(default in 8.0). Run in the `mysql` client.

## Top queries by total latency (sys schema)

```sql
-- Worst statements by total time, with rows examined vs sent
SELECT query, db, exec_count,
       format_pico_time(total_latency)  AS total,
       format_pico_time(avg_latency)    AS avg,
       rows_examined, rows_sent,
       tmp_disk_tables, full_scan
FROM sys.statement_analysis
ORDER BY total_latency DESC
LIMIT 20;
```

```sql
-- 95th-percentile slow statements
SELECT * FROM sys.statements_with_runtimes_in_95th_percentile LIMIT 20;
```

If P_S is off, enable the slow log instead **[WRITE]**:
```sql
SET GLOBAL slow_query_log = 'ON';
SET GLOBAL long_query_time = 1;       -- seconds
SET GLOBAL log_queries_not_using_indexes = 'ON';
-- then analyze: pt-query-digest /var/lib/mysql/<host>-slow.log
```

## EXPLAIN

```sql
EXPLAIN ANALYZE <query>;        -- 8.0.18+, actual timings
EXPLAIN FORMAT=JSON <query>;    -- detailed cost/row estimates
```
Red flags: `"access_type": "ALL"`, `"key": null`, `"using_filesort": true`,
`"using_temporary_table": true`, rows_examined ≫ rows_produced.

## Live sessions & lock waits

```sql
-- What's running now (P_S version of SHOW PROCESSLIST)
SELECT id, user, db, command, time, state, LEFT(info,80) AS query
FROM performance_schema.processlist
WHERE command <> 'Sleep'
ORDER BY time DESC;
```

```sql
-- Who is blocking whom (InnoDB lock waits)
SELECT * FROM sys.innodb_lock_waits\G
```

```sql
-- Full InnoDB internals: deadlocks, pending I/O, history list length
SHOW ENGINE INNODB STATUS\G
```

Kill a session **[WRITE]**: `KILL <id>;` (or `KILL QUERY <id>;` to stop just the statement).

## InnoDB buffer pool & I/O

```sql
-- Buffer pool hit ratio (want very close to 100%)
SELECT
  (1 - (
     (SELECT VARIABLE_VALUE FROM performance_schema.global_status
        WHERE VARIABLE_NAME='Innodb_buffer_pool_reads')
   / NULLIF((SELECT VARIABLE_VALUE FROM performance_schema.global_status
        WHERE VARIABLE_NAME='Innodb_buffer_pool_read_requests'),0)
  )) * 100 AS buffer_pool_hit_pct;
```

```sql
-- Temp tables spilling to disk (filesort/temporary pressure)
SHOW GLOBAL STATUS LIKE 'Created_tmp_disk_tables';
SHOW GLOBAL STATUS LIKE 'Created_tmp_tables';
```

## Index usage

```sql
-- Unused indexes (drop candidates) — needs P_S, ignore right after restart
SELECT * FROM sys.schema_unused_indexes;

-- Indexes with redundant/duplicate definitions
SELECT * FROM sys.schema_redundant_indexes;

-- Tables doing the most full scans
SELECT * FROM sys.statements_with_full_table_scans LIMIT 20;
```

Add an index online on a large table (preferred over blocking ALTER):
```bash
pt-online-schema-change --alter "ADD INDEX idx_customer_created (customer_id, created_at)" \
  D=shop,t=orders --execute
# or: gh-ost --alter="ADD INDEX ..." --table=orders --execute
```

## Table sizes

```sql
SELECT table_schema, table_name,
       ROUND((data_length + index_length)/1024/1024, 1) AS total_mb,
       ROUND(data_length/1024/1024,1)  AS data_mb,
       ROUND(index_length/1024/1024,1) AS index_mb,
       table_rows
FROM information_schema.tables
WHERE table_schema NOT IN ('mysql','sys','information_schema','performance_schema')
ORDER BY (data_length + index_length) DESC
LIMIT 20;
```

## Replication

```sql
-- On the replica (MySQL 8.0.22+ syntax; older: SHOW SLAVE STATUS)
SHOW REPLICA STATUS\G
-- Watch: Seconds_Behind_Source, Replica_SQL_Running, Last_Error,
--        Retrieved_Gtid_Set vs Executed_Gtid_Set
```

```sql
-- Parallel replication workers (to fix single-threaded apply lag) [WRITE]
SET GLOBAL replica_parallel_workers = 4;
SET GLOBAL replica_parallel_type = 'LOGICAL_CLOCK';
```

## Quick config audit (non-defaults worth checking)

```sql
SHOW VARIABLES WHERE Variable_name IN (
  'innodb_buffer_pool_size','innodb_flush_log_at_trx_commit','innodb_flush_method',
  'innodb_redo_log_capacity','innodb_log_file_size','innodb_io_capacity',
  'max_connections','sort_buffer_size','join_buffer_size','tmp_table_size');
```
