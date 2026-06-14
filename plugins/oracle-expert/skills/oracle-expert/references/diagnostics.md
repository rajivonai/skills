# Oracle diagnostic queries

Read-only unless marked **[WRITE]**. Run as a user with access to `v$`/`dba_` views
(e.g. via SQL*Plus / SQLcl). On multitenant, connect to the correct PDB.
**Licensing:** AWR/ASH/ADDM need the Diagnostics Pack; `DBMS_SQLTUNE` advisors need the Tuning Pack.

## Where is DB Time going? (ASH — last 15 min, no report needed)

```sql
SELECT * FROM (
  SELECT NVL(event,'ON CPU') AS wait, COUNT(*) AS samples,
         ROUND(100*RATIO_TO_REPORT(COUNT(*)) OVER (),1) AS pct
  FROM   v$active_session_history
  WHERE  sample_time > SYSTIMESTAMP - INTERVAL '15' MINUTE
  GROUP BY NVL(event,'ON CPU')
  ORDER BY samples DESC
) WHERE ROWNUM <= 15;
```

## Top SQL by DB Time (from ASH, last 30 min)

```sql
SELECT * FROM (
  SELECT sql_id, COUNT(*) AS samples,
         ROUND(100*RATIO_TO_REPORT(COUNT(*)) OVER (),1) AS pct_db_time
  FROM   v$active_session_history
  WHERE  sample_time > SYSTIMESTAMP - INTERVAL '30' MINUTE
  AND    sql_id IS NOT NULL
  GROUP BY sql_id
  ORDER BY samples DESC
) WHERE ROWNUM <= 20;
```

## Generate an AWR report (Diagnostics Pack)

```sql
-- list snapshot IDs, then run the report between two snaps
SELECT snap_id, begin_interval_time FROM dba_hist_snapshot ORDER BY snap_id DESC FETCH FIRST 20 ROWS ONLY;
@?/rdbms/admin/awrrpt.sql
```

## Real execution plan (the actual one, with row counts)

```sql
SELECT * FROM TABLE(
  DBMS_XPLAN.DISPLAY_CURSOR(sql_id => '&sql_id', format => 'ALLSTATS LAST +PEEKED_BINDS'));
```
Compare **E-Rows vs A-Rows** per line — large divergence = bad cardinality estimate.

Historical plans for a SQL (did the plan flip?):
```sql
SELECT sql_id, plan_hash_value, COUNT(*) execs
FROM   dba_hist_sqlstat
WHERE  sql_id = '&sql_id'
GROUP BY sql_id, plan_hash_value
ORDER BY 3 DESC;
-- view a historical plan:
SELECT * FROM TABLE(DBMS_XPLAN.DISPLAY_AWR('&sql_id', &plan_hash_value));
```

## Blocking sessions (locks)

```sql
SELECT blocker.sid  AS blocker_sid, blocker.serial# AS blocker_serial,
       blocked.sid  AS blocked_sid, blocked.event,
       blocked.seconds_in_wait, bs.sql_id AS blocked_sql
FROM   v$session blocked
JOIN   v$session blocker ON blocked.blocking_session = blocker.sid
LEFT JOIN v$session bs   ON bs.sid = blocked.sid
WHERE  blocked.blocking_session IS NOT NULL;
```
Kill a session **[WRITE]**: `ALTER SYSTEM KILL SESSION '<sid>,<serial#>' IMMEDIATE;`

## Active sessions right now

```sql
SELECT s.sid, s.serial#, s.username, s.status,
       s.event, s.seconds_in_wait, s.sql_id, q.sql_text
FROM   v$session s
LEFT JOIN v$sql q ON q.sql_id = s.sql_id AND q.child_number = s.sql_child_number
WHERE  s.type = 'USER' AND s.status = 'ACTIVE'
ORDER BY s.seconds_in_wait DESC;
```

## Stats freshness (stale optimizer stats)

```sql
SELECT owner, table_name, num_rows, last_analyzed, stale_stats
FROM   dba_tab_statistics
WHERE  owner = '&schema' AND (stale_stats = 'YES' OR last_analyzed IS NULL)
ORDER BY last_analyzed NULLS FIRST;
```
Gather stats for a table **[WRITE]**:
```sql
EXEC DBMS_STATS.GATHER_TABLE_STATS('SCHEMA','TABLE', cascade => TRUE, degree => 4);
```

## Lock a good plan with a SQL Plan Baseline (DBMS_SPM)

```sql
-- load the currently-cached plan for a SQL into a baseline [WRITE]
DECLARE n PLS_INTEGER;
BEGIN
  n := DBMS_SPM.LOAD_PLANS_FROM_CURSOR_CACHE(sql_id => '&sql_id');
END;
/
```

## PGA work areas (sort/hash spilling to TEMP)

```sql
SELECT operation_type, optimal_executions, onepass_executions, multipasses_executions
FROM   v$sql_workarea_histogram
ORDER BY 1;
```

## Tablespace usage

```sql
SELECT df.tablespace_name,
       ROUND(SUM(df.bytes)/1024/1024)                         AS total_mb,
       ROUND((SUM(df.bytes) - NVL(SUM(fs.bytes),0))/1024/1024) AS used_mb,
       ROUND(100*(SUM(df.bytes)-NVL(SUM(fs.bytes),0))/SUM(df.bytes),1) AS pct_used
FROM   dba_data_files df
LEFT JOIN (SELECT tablespace_name, SUM(bytes) bytes FROM dba_free_space GROUP BY tablespace_name) fs
       ON df.tablespace_name = fs.tablespace_name
GROUP BY df.tablespace_name
ORDER BY pct_used DESC;
```

## Current non-default parameters

```sql
SELECT name, value, isdefault
FROM   v$parameter
WHERE  isdefault = 'FALSE'
ORDER BY name;
```
