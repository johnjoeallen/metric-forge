# Datastore sinks

## Purpose

Define the sink abstraction that keeps datastore persistence out of the
processor core, and the general model for supporting multiple datastore
types.

## Scope

Sink architecture and datastore-agnostic concerns. MongoDB-specific design
is in [`mongodb-design.md`](mongodb-design.md).

## Requirements

See [`requirements.md#datastore-model`](requirements.md): persistence must
live outside the processor core, behind a sink abstraction, with MongoDB
first and a documented path to PostgreSQL, time-series stores, object
storage, and analytics warehouses.

## Proposed design

### Sink boundary

A sink is an independent Kafka consumer application (its own consumer
group) reading metric events from one or more metric topics and writing
them to a specific datastore. Processors never know sinks exist; the
boundary is the metric topic itself (see
[`architecture.md#process-boundaries`](architecture.md)). Multiple sinks may
read the same topic independently (e.g. a MongoDB sink and an
object-storage archival sink both consuming `metrics.organisation`), each
with its own consumer group and its own failure/retry/backpressure
behaviour.

```java
package dev.metricforge.sink;

public interface MetricSink {
    void write(MetricEvent event);
    void flush();
}
```

`MetricSink.write` receives the same `MetricEvent` shape emitted by
processors (see [`processor-spi.md`](processor-spi.md)) — sinks consume the
platform's own output format, not raw processor internals.

### Supported sink types (target)

| Sink | Role | Status |
|---|---|---|
| MongoDB | time-series metrics + aggregation, first implementation | Phase 1, see [`mongodb-design.md`](mongodb-design.md) |
| PostgreSQL | relational/queryable metric storage | Phase 5 |
| Time-series database (e.g. InfluxDB/TimescaleDB) | high-resolution time-series queries | Phase 5 |
| Object storage (e.g. S3-compatible) | long-term/archival, cheap cold storage | Phase 5 |
| Analytics warehouse (e.g. a columnar OLAP store) | large-scale ad hoc analytical queries | Phase 5 |
| Search engine (e.g. Elasticsearch/OpenSearch) | full-text/faceted metric exploration | Phase 5 |

Each is a separate module implementing `MetricSink`, selected per-route via
the route's `sink` classification (see
[`routing-and-partitioning.md`](routing-and-partitioning.md)) and consumer
group configuration — adding a new sink type does not require changes to
processors, matching, or routing.

### Query layer

Dashboards query one of:

1. **Dimension-specific stores** — the raw (non-rolled-up) sink output,
   queried directly for a specific dimension key.
2. **Pre-aggregated (rollup) stores** — sink output from a
   [distributed-aggregation](distributed-aggregation.md) stage, queried
   directly for global/reduced-dimension views.
3. **A query service that merges results from multiple stores** — for
   dashboards needing both a specific dimension slice and a global
   comparison in one view; out of scope to design in full for this
   baseline, but the sink/topic separation above is what makes such a
   service possible without touching processing.

## Alternatives considered

- **Processors writing directly to datastores** — rejected: couples
  processing scaling to datastore write capacity, and prevents multiple
  sinks per metric stream; see
  [ADR-0003](adr/0003-separate-processing-from-persistence.md).
- **A single universal sink abstraction that hides all datastore-specific
  concerns** — rejected: datastore-specific concerns (shard keys, TTL,
  index design) are real design decisions that need their own document per
  datastore (e.g. [`mongodb-design.md`](mongodb-design.md)), not a
  lowest-common-denominator interface that hides them.

## Trade-offs

Independent sink consumer groups mean the same metric event is potentially
processed N times (once per sink) — acceptable, since sinks are typically
far fewer in number than dimension keys and this is what enables
multi-datastore support without processor changes.

## Failure modes

A slow or failing sink backs up its own consumer group's lag without
affecting other sinks or upstream processing (see
[`reliability.md`](reliability.md)); sink-side write failures are handled
per sink-specific idempotency design (see
[`mongodb-design.md#idempotency-key`](mongodb-design.md)).

## Operational considerations

Per-sink consumer lag and write batching are required operational metrics;
see [`observability.md`](observability.md) and
[`scalability.md#datastore-write-batching`](scalability.md).

## Security considerations

Sink datastore credentials are configuration secrets; see
[`security.md#secrets-in-configuration`](security.md).

## Unresolved questions

Datastore sharding ownership (is shard-key design a platform concern or a
per-deployment concern?) and query-layer architecture; see
[`open-questions.md`](open-questions.md).
