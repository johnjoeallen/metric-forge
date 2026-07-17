# MongoDB design

## Purpose

Define the MongoDB sink's document model, indexing, sharding, and retention
approach as the first concrete sink implementation.

## Scope

MongoDB-specific design. General sink architecture is in
[`datastore-sinks.md`](datastore-sinks.md).

## Requirements

See [`requirements.md#datastore-model`](requirements.md). Must document
time-series collections, shard keys, required fields, TTL/retention,
rollup collections, compound indexes, and avoiding unbounded document
growth, and must clarify that MongoDB does not automatically maintain
arbitrary rolling aggregates.

## Proposed design

### Document shape

```json
{
  "_id": "b6f1...idempotency-hash",
  "processorInstance": "payment-count",
  "processorVersion": "3",
  "metricName": "count",
  "dimension": "organisation-product",
  "dimensionKey": "organisation-product:organisationId=acme|productType=CARD",
  "dimensionComponents": { "organisationId": "acme", "productType": "CARD" },
  "windowStart": "2026-07-17T10:00:00Z",
  "windowEnd": "2026-07-17T10:00:10Z",
  "values": { "count": 1000 },
  "sourceTopic": "metrics.organisation",
  "sourcePartition": 4,
  "idempotencyKey": "payment-count|organisation-product:organisationId=acme|productType=CARD|4|2026-07-17T10:00:00Z"
}
```

Required fields, per the requirement list: dimension fields
(`dimensionKey`/`dimensionComponents`), metric name, window start/end,
processor version, source topic and partition, and an idempotency key.

### Collection type: regular collection, not time-series

MongoDB
[time-series collections](https://www.mongodb.com/docs/manual/core/timeseries-collections/)
would give automatic bucketing and efficient range queries, but they
restrict updates/upserts and custom `_id`/unique-index usage — which is
incompatible with the `_id`-as-idempotency-key upsert deduplication the
reliability model depends on
([`reliability.md#duplicate-outputs-and-idempotent-persistence`](reliability.md)).
Phase 1 therefore uses a **regular sharded collection** with `_id` set to
the idempotency key, upserted on write. Moving to a time-series collection
later requires either exactly-once delivery on the sink's input hop (so
dedup is unnecessary — see
[ADR-0004](adr/0004-at-least-once-with-idempotent-sinks.md)) or query-time
deduplication; tracked as OQ-13 in
[`open-questions.md`](open-questions.md).

### Shard keys

Shard key: `{ dimensionKey: "hashed" }` combined with a coarse time
component where write volume per `dimensionKey` is itself high enough to
create a monotonic-key hot-shard risk — in that case
`{ dimensionKeyPrefix: 1, windowStart: 1 }` (a prefix of the dimension key
plus window) balances write distribution against range-query locality for
"all recent windows for this dimension key" queries, the platform's most
common read pattern. The shard key is explicitly **not** identical to the
processing-layer dimension key (see
[`dimensions-and-keying.md`](dimensions-and-keying.md)) — it's derived from
it, chosen for MongoDB's write-distribution and query-pattern needs.

### Idempotency key

`idempotencyKey` (also used as `_id`, giving natural upsert-based
deduplication) is deterministically derived from
`(processorInstanceName, dimensionKey, sourcePartition, windowStart)` —
reprocessing the same window for the same dimension key from an
at-least-once redelivery upserts the same document rather than creating a
duplicate. `sourcePartition` must be part of the key: state is
partition-scoped ([`state-management.md#scoping`](state-management.md)), so
the same dimension key on two input partitions legitimately produces two
partial documents per window — without the partition component, those
partials would collide on `_id` and overwrite each other. Queries and
rollups summing "the value for a dimension key and window" must therefore
aggregate across partitions (the compound indexes below cover this).

Deduplication only holds where the key is deterministic under
reprocessing: emission modes without deterministic window boundaries
(count/interval) get dedup for redelivery of an already-emitted metric
event, but not for full replays that re-batch differently — see OQ-8 in
[`open-questions.md`](open-questions.md). See [`state-management.md#duplicate-delivery`](state-management.md)
and [`reliability.md#idempotent-persistence`](reliability.md).

### TTL / retention

Retention is enforced via a TTL index on `windowStart`, configured per
collection/route rather than platform-wide, since raw
dimension-level data and global rollups typically warrant different
retention (e.g. 30 days raw, 400 days rollup). Exact retention periods are
an open question (see [`open-questions.md`](open-questions.md)).

### Rollup collections

Rollup metric events (see
[`distributed-aggregation.md`](distributed-aggregation.md)) are written to
**separate** collections from their source dimension-level metrics, not
computed in place — MongoDB does not automatically maintain rolling
aggregates from raw documents through simple configuration (no built-in
continuous materialized view equivalent to a database trigger-maintained
rollup). Rolling/aggregate figures are always the *output* of the
stream-processing rollup stage, persisted as their own result documents,
never a MongoDB-side aggregation pipeline run at query time against raw
data as a substitute for stream-side rollup (that pattern is reserved for
ad hoc dashboard queries over already-small pre-aggregated collections).

### Compound indexes

Beyond the shard key and TTL index: a compound index on
`{processorInstance: 1, dimensionKey: 1, windowStart: -1}` supports the
dominant query pattern ("latest N windows for this processor instance and
dimension key"); a secondary index on
`{processorInstance: 1, windowStart: -1}` supports "all dimension keys for
this processor instance in a time range" (used by rollup aggregators and
cross-dimension dashboard queries).

### Avoiding unbounded document growth

Each metric event is written as its own document per window (not appended
into a growing array on a per-dimension-key document), so document size is
bounded by the fixed `values` field set regardless of how long a dimension
key stays active — this is why the design emits one document per emission,
not one growing document per dimension key.

## Alternatives considered

- **MongoDB time-series collections** — rejected for Phase 1: incompatible
  with `_id`-based upsert deduplication (see
  [Collection type](#collection-type-regular-collection-not-time-series)
  above and OQ-13 in [`open-questions.md`](open-questions.md)).
- **One growing document per dimension key, array-appending each window** —
  rejected: unbounded document growth for long-lived, frequently-emitting
  dimension keys, and defeats time-series collection bucketing.
- **Computing rollups via a MongoDB aggregation pipeline over raw data at
  query time** — rejected as the default: expensive at read time and
  contradicts the platform's stream-side rollup model; retained only for ad
  hoc, low-QPS dashboard queries over already-small collections.
- **Range-based (non-hashed) shard key on raw `dimensionKey`** — rejected as
  the default: risks a monotonically-growing hot shard if dimension key
  distribution is skewed; hashed sharding (or the prefix+time compromise
  above) is preferred.

## Trade-offs

Hashed sharding sacrifices some range-query locality (all documents for one
dimension key may span shards) in exchange for even write distribution;
the prefix+time alternative partially restores locality at the cost of
requiring a well-chosen key prefix.

## Failure modes

Write failures are retried with the idempotency key providing safe
at-least-once retry semantics (see
[`reliability.md#idempotent-persistence`](reliability.md)); a poisoned
document (e.g. exceeding MongoDB's 16MB document limit, not expected given
the bounded per-window document shape) routes to the sink's own
dead-letter handling.

## Operational considerations

Sink write batching and lag are covered in
[`scalability.md#datastore-write-batching`](scalability.md); index and
collection sizing should be monitored against MongoDB's own operational
tooling, out of scope to duplicate here.

## Security considerations

MongoDB credentials are configuration secrets (see
[`security.md#secrets-in-configuration`](security.md)); dimension key
values written into documents inherit the same cardinality/PII
considerations as [`security.md#unbounded-cardinality`](security.md).

## Unresolved questions

Exact retention periods per collection class, and whether shard-key design
is a platform default or a required per-deployment decision; see
[`open-questions.md`](open-questions.md).
