# MongoDB diagnostic commands (mongosh)

Read-only unless marked **[WRITE]**. Run in `mongosh`. Replace `db`/`coll` as needed.

## Profiler: capture slow ops

```javascript
// Level 1 = log ops slower than slowms; set a threshold (ms) [WRITE-ish: changes profiling state]
db.setProfilingLevel(1, { slowms: 100 });

// Read the slowest captured ops
db.system.profile.find({ millis: { $gt: 100 } })
  .sort({ ts: -1 }).limit(20)
  .pretty();

// Turn it back off when done
db.setProfilingLevel(0);
```

## Explain a query / aggregation

```javascript
db.orders.find({ customerId: 123, status: "open" })
         .sort({ createdAt: -1 })
         .explain("executionStats");

db.orders.aggregate([ /* pipeline */ ]).explain("executionStats");
```
Read: `stage: "COLLSCAN"` (bad), `totalDocsExamined` vs `nReturned`,
`totalKeysExamined`, presence of a blocking `SORT` stage, and `executionTimeMillis`.

## Indexes

```javascript
// What indexes exist
db.orders.getIndexes();

// Usage stats — find unused indexes (accesses.ops == 0 over uptime)
db.orders.aggregate([ { $indexStats: {} } ]);

// Create a compound index following ESR (Equality, Sort, Range) [WRITE]
db.orders.createIndex(
  { customerId: 1, createdAt: -1 },   // equality on customerId, sort on createdAt
  { name: "customer_created" }
);

// Drop an unused index [WRITE]
db.orders.dropIndex("old_index_name");
```

## Live operations

```javascript
// Long-running / current ops (filter to >1s active ops)
db.currentOp({ "active": true, "secs_running": { $gt: 1 } });

// Kill an op by opid [WRITE]
db.killOp(opid);
```

## WiredTiger cache & server health

```javascript
const ss = db.serverStatus();

// Cache: used vs configured, and eviction/read pressure
ss.wiredTiger.cache["bytes currently in the cache"];
ss.wiredTiger.cache["maximum bytes configured"];
ss.wiredTiger.cache["bytes read into cache"];
ss.wiredTiger.cache["tracked dirty bytes in the cache"];

// Concurrency tickets available (0 = saturation/queuing)
ss.wiredTiger.concurrentTransactions;

// Connection + opcounter overview
ss.connections;
ss.opcounters;
```

Quick live throughput view from the shell:
```bash
mongostat --rowcount 20      # ops/s, dirty %, used %, queues
mongotop 5                   # time spent read/write per collection
```

## Collection / storage sizes

```javascript
db.orders.stats(1024*1024);   // sizes in MB: size, storageSize, totalIndexSize
// All collections by storage size:
db.getCollectionNames().map(c => ({
  c, sizeMB: +(db[c].stats().storageSize/1048576).toFixed(1)
})).sort((a,b) => b.sizeMB - a.sizeMB);
```

## Replica set health

```javascript
rs.status();                          // member states, health, election info
rs.printSecondaryReplicationInfo();   // per-secondary lag
rs.printReplicationInfo();            // oplog size + time window (how far back you can recover)
```

## Sharding health

```javascript
sh.status();                          // chunk distribution, balancer state
// Per-shard data size for a collection — look for imbalance / jumbo chunks
use config;
db.chunks.aggregate([
  { $group: { _id: "$shard", chunks: { $sum: 1 } } },
  { $sort: { chunks: -1 } }
]);
```

## Schema sampling (understand an unfamiliar collection)

```javascript
db.orders.findOne();                          // shape of one doc
db.orders.find().sort({ $natural: -1 }).limit(3);   // most recent docs
```
