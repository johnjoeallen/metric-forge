# Architecture

## Purpose

Describe the system's major components, how they compose, and why Kafka is
the backbone rather than an implementation detail.

## Scope

Component-level architecture. Step-by-step event walkthrough is in
[`event-flow.md`](event-flow.md); component internals are in their own
documents (linked below).

## Requirements

See [`requirements.md`](requirements.md). The architecture must satisfy
generic message handling, configurable matching, first-class dimensions, a
pluggable processor model, scoped state, configurable emission, and
configuration-driven routing, while keeping Kafka as the distribution
mechanism (no redundant router service).

## Proposed design

```mermaid
flowchart LR
    P[Event Producers] --> K1[Input Kafka Topics]
    K1 --> M[Matcher and Dimension Extraction]
    M --> C[Metric Processors]
    C --> E[Emission Policies]
    E --> R[Configured Output Routes]
    R --> K2[Metric Kafka Topics]
    K2 --> S1[Dimension Sink Consumers]
    K2 --> A[Rollup Aggregators]
    A --> K3[Aggregate Metric Topics]
    K3 --> S2[Aggregate Sink Consumers]
    S1 --> D1[(Datastores)]
    S2 --> D2[(Aggregate Stores)]
    D1 --> Q[Query and Dashboard Layer]
    D2 --> Q
```

### Components

- **Input Kafka topics** — one or more topics carrying events, partitioned
  by a stable key where per-key ordering is required.
- **Matching and dimension extraction** — evaluates each event against
  configured matchers ([`configuration-model.md#matchers`](configuration-model.md#matchers)),
  and for each match extracts the configured dimensions
  ([`dimensions-and-keying.md`](dimensions-and-keying.md)). An event may
  match zero, one, or multiple processor instances.
- **Metric processors** — pluggable components
  ([`processor-spi.md`](processor-spi.md)) that maintain state
  ([`state-management.md`](state-management.md)) scoped by processor
  instance, dimension key, partition, and/or window, and compute metric
  values.
- **Emission policies** — decide when a processor instance's accumulated
  state becomes metric event(s)
  ([`emission-policies.md`](emission-policies.md)).
- **Output routes** — configuration-driven mapping from metric events to
  destination topic, key, and partitioning strategy
  ([`routing-and-partitioning.md`](routing-and-partitioning.md)).
- **Metric Kafka topics** — the output distribution mechanism; consumer
  groups downstream, not a bespoke fan-out service.
- **Dimension sink consumers** — write dimensioned metric events to
  datastores ([`datastore-sinks.md`](datastore-sinks.md)).
- **Rollup aggregators** — a second processing stage that repartitions and
  combines partial aggregates into reduced-dimension or global rollups
  ([`distributed-aggregation.md`](distributed-aggregation.md)), themselves
  built from the same matcher/processor/emission/route primitives.
- **Aggregate sink consumers** — write rollups to (possibly different)
  aggregate-oriented datastores.
- **Query and dashboard layer** — reads from dimension stores, aggregate
  stores, or a merging query service; out of scope for implementation in
  this baseline beyond the patterns in
  [`datastore-sinks.md`](datastore-sinks.md).

### Why Kafka is the backbone

Kafka partitioning provides ordering-where-needed and horizontal
distribution; consumer groups provide load-balanced, restart-safe
consumption. The architecture deliberately does not introduce a separate
routing/dispatch service between matching and sinks — that responsibility is
already met by output topics plus routes plus consumer groups. See
[ADR-0001](adr/0001-use-kafka-as-distribution-backbone.md).

### Process boundaries

Matching, extraction, processing, and emission run in one logical service
(the "processing engine"), consuming input topics and producing to metric
topics. Sinks and rollup aggregators are independent consumer applications,
so a sink outage or slow sink does not block upstream processing, and a new
sink can be added by starting a new consumer group against an existing
topic — no change to the processing engine.

## Alternatives considered

- **Single monolithic pipeline** (match → process → persist in one
  consumer, no intermediate topic) — rejected: couples sink availability and
  latency to upstream processing, and prevents multiple independent sinks
  reading the same metric stream.
- **Central router/dispatch service** between matching and sinks — rejected
  as redundant given Kafka topics and consumer groups already provide
  addressable, load-balanced fan-out (see
  [ADR-0001](adr/0001-use-kafka-as-distribution-backbone.md)).
- **Synchronous request/response processing** (e.g. HTTP ingestion) instead
  of a Kafka-native pipeline — rejected: loses ordering guarantees and
  natural backpressure, and doesn't match the existing 50k events/s
  streaming workload.

## Trade-offs

- Splitting processing from persistence via an intermediate topic adds
  end-to-end latency (one extra produce/consume hop) in exchange for
  independent scaling and failure isolation of sinks.
- Kafka-as-backbone means the design inherits Kafka's operational surface
  (partition counts, rebalancing, retention) as a first-class concern rather
  than hiding it behind an abstraction.

## Failure modes

See [`reliability.md`](reliability.md) for the full treatment (malformed
events, processor exceptions, poison messages, duplicate outputs) and
[`scalability.md`](scalability.md) for skew/hot-key failure modes.

## Operational considerations

Each component is independently deployable and scalable via its own
consumer group. Operational metrics per component are defined in
[`observability.md`](observability.md).

## Security considerations

See [`security.md`](security.md); matching and extraction are the primary
untrusted-configuration surface at this layer.

## Unresolved questions

Kafka Streams vs. custom Spring Kafka consumer model (see
[ADR-0006](adr/0006-initial-stream-processing-model.md)) and the eventual
query-layer architecture; see [`open-questions.md`](open-questions.md).
