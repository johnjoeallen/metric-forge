# Distributed aggregation

## Purpose

Describe how metrics are aggregated across all values of a dimension — up
to reduced-dimension or global rollups — without funnelling all traffic
through a single bottleneck.

## Scope

Staged/hierarchical aggregation patterns. Base processor state is
[`state-management.md`](state-management.md); the routing primitives used
to repartition are [`routing-and-partitioning.md`](routing-and-partitioning.md).

## Requirements

See [`requirements.md#distributed-aggregation`](requirements.md): must
support aggregating across all values of a dimension without a single
permanent bottleneck.

## Proposed design

### The global hot-partition risk

A naive approach — every event contributes directly to one global counter —
requires either a single state entry updated by all consumers (impossible
without cross-partition coordination on every event, see
[`state-management.md`](state-management.md)) or routing all events to a
single Kafka partition keyed by a constant `global` key, which makes that
one partition a hard throughput ceiling regardless of overall cluster
capacity, and a single point of contention for any consumer processing it.
Both are rejected as the general mechanism.

### Staged aggregation

```text
organisation + product -> organisation
organisation -> global
region + channel -> region
partition partial -> global aggregate
```

1. **Stage 0 (base processors):** dimension-level processor instances (e.g.
   keyed by `organisation-product`) emit partial aggregates as ordinary
   metric events, partitioned by `hash-key` on their dimension key — spread
   across many partitions, no bottleneck (see
   [`routing-and-partitioning.md`](routing-and-partitioning.md)).
2. **Stage 1 (reduction):** a rollup aggregator consumes stage-0 metric
   events and re-keys them by a *reduced* dimension (e.g.
   `organisation-product` → `organisation`), combining partials per
   reduced key. This is itself an ordinary processor instance (a `sum`-style
   processor over incoming metric events rather than raw events) with its
   own emission policy — the same primitives, applied one level up.
3. **Stage 2+ (further reduction):** repeat — `organisation` → `global`, or
   `region + channel` → `region` → `global` — as many stages as the
   dimension hierarchy warrants. Each stage's output is still spread across
   many partitions (keyed by the *new*, still-non-trivial reduced key) until
   the final global stage.
4. **Final global stage:** only the last reduction (to a literal `global`
   dimension) necessarily converges onto a bounded number of partitions —
   by that point, volume has already been reduced by every prior stage's
   combination, so the final stage processes pre-aggregated partials, not
   raw event volume.

This is the same pattern as a distributed reduce tree: fan-in happens
gradually, each stage cutting cardinality, so no single stage receives
un-aggregated raw-event volume for the final result.

### Partition count for the final global stage

Even the final stage should target more than one partition where possible
(e.g. keyed by a coarse secondary dimension like time-bucket-modulo-N, or
processor-instance shard ID) and combined a final time by a downstream sink
aggregation query (see [`mongodb-design.md`](mongodb-design.md)) rather than
Kafka partitioning — pushing the true "everything in one place" step as far
downstream, and as cheap per-event, as possible.

### Worked example

> `organisation + product` metric events (many partitions, high volume) are
> consumed by a rollup aggregator that re-keys to `organisation` alone
> (fewer distinct keys, still many partitions) and combines partial sums
> every 60 seconds, emitting to `metrics.organisation.rollup`. A second
> rollup aggregator consumes that topic, re-keys to the literal `global`
> dimension, and combines into a single global figure every 5 minutes — by
> this point volume is (organisations) × (1 emission per minute), several
> orders of magnitude below raw event volume.

## Alternatives considered

- **Single-stage global aggregation** (all events routed directly to a
  `global`-keyed partition) — rejected: creates the hot-partition bottleneck
  described above.
- **In-memory cross-instance aggregation** (e.g. gossip or a shared
  in-memory grid) — rejected: adds a distributed-systems dependency outside
  Kafka's existing guarantees, contradicting the Kafka-as-backbone principle
  (see [ADR-0001](adr/0001-use-kafka-as-distribution-backbone.md)).
- **Aggregating entirely in the datastore query layer** (no rollup stage in
  the stream) — rejected as the default: pushes potentially expensive
  aggregation to query time on every dashboard load; acceptable only for
  low-cardinality, low-QPS dashboards (see
  [`mongodb-design.md`](mongodb-design.md) for why MongoDB does not
  maintain arbitrary rolling aggregates automatically).

## Trade-offs

Each rollup stage adds latency (an extra emission-interval's worth of delay)
before a fully-global figure is available; deeper hierarchies trade
freshness for lower peak load on any single stage.

## Failure modes

A rollup aggregator's own state is subject to the same recovery/duplicate
concerns as base processors; see
[`state-management.md`](state-management.md) and
[`reliability.md#duplicate-outputs`](reliability.md) — double-counting risk
is higher here because a rollup combines *already-aggregated* values, so a
duplicate partial is not idempotent to re-apply without an idempotency key
per source partial (see
[`mongodb-design.md#idempotency-key`](mongodb-design.md)).

## Operational considerations

Output amplification ratio (rollup output volume vs. input volume) and hot
dimensions at each stage are required operational metrics; see
[`observability.md`](observability.md).

## Security considerations

Not distinct from the base routing/matching threat model; see
[`security.md`](security.md).

## Unresolved questions

How many rollup stages the initial implementation should support
out-of-the-box vs. leaving deeper hierarchies to repeated manual
configuration, and global-aggregation scalability limits at very high
organisation-count; see [`open-questions.md`](open-questions.md).
