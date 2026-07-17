# metric-forge

A reusable, domain-agnostic platform for consuming high-volume event streams,
matching events through configuration, running pluggable metric processors,
maintaining keyed state, and routing generated metrics to Kafka and
downstream datastores.

> **Status: design baseline.** This repository currently contains
> architecture and design documentation only. No production service is
> implemented yet. See [`docs/delivery-roadmap.md`](docs/delivery-roadmap.md).

## Problem

Turning high-volume event streams into aggregated, dimensioned metrics is a
recurring problem: match events, extract dimensions, compute rolling
counts/sums/rates/percentiles, emit on a batching policy, and land results in
one or more datastores for dashboards and downstream consumers. Every team
that needs this today tends to hand-build a bespoke, single-purpose version
of the same pipeline, coupled to one message schema and one datastore.

metric-forge is a generic platform for this pattern: configuration defines
what to match, what to extract, what to compute, when to emit, and where to
route — without hard-coding a domain. The initial deployment target is
financial-health metric generation, but the platform itself carries no
financial-institution-specific concepts; see
[`docs/terminology.md`](docs/terminology.md).

## Major capabilities

- **Configuration-driven matching** of events by topic, message type, field
  predicates, and boolean combinations — no code changes to add a new metric.
- **First-class dimensions**: single-field, composite, derived, normalised,
  hierarchical, or global (dimensionless) grouping keys, with a canonical
  encoding independent of Kafka keys or datastore shard keys.
- **Pluggable processors** (count, sum, min, max, average, rate, histogram,
  percentile approximation, state duration, transition count, distinct count,
  custom) via a stable SPI, decoupled from routing and persistence.
- **Configurable emission policies**: count-based, interval-based,
  count-or-interval, event-time window, explicit flush/shutdown.
- **Configuration-driven output routing** to Kafka topics with pluggable
  partitioning strategies, independent of internal processor state keys.
- **Distributed, staged aggregation** for reduced-dimension and global
  rollups without funnelling all traffic through one partition.
- **Pluggable sinks** (MongoDB first, with a documented path to PostgreSQL,
  time-series stores, object storage, and analytics warehouses).

## Architecture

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

See [`docs/architecture.md`](docs/architecture.md) and
[`docs/event-flow.md`](docs/event-flow.md) for the detailed walkthrough, and
[`docs/distributed-aggregation.md`](docs/distributed-aggregation.md) for how
the rollup path in the diagram (`A`, `K3`, `S2`) avoids a single global
bottleneck.

## Configuration example

```yaml
platform:
  version: 1

dimensions:
  organisation-product:
    fields:
      - path: $.organisationId
        type: string
      - path: $.product.type
        type: string

matchers:
  successful-payment:
    all:
      - path: $.eventType
        equals: PAYMENT_COMPLETED
      - path: $.status
        equals: SUCCESS

processors:
  payment-count:
    type: counter
    matcher: successful-payment
    dimensions: [organisation-product]
    emission:
      mode: count-or-interval
      count: 1000
      interval: PT10S
    routes: [organisation-metrics]

routes:
  organisation-metrics:
    topic: metrics.organisation
    key: { dimension: organisation-product }
    partitioning: hash-key
```

Full, runnable examples are in [`examples/configuration/`](examples/configuration/),
validated against [`schemas/platform-config.schema.json`](schemas/platform-config.schema.json).

## Terminology

| Term | Meaning |
|---|---|
| Event | An incoming message. |
| Dimension | Extracted/derived value(s) used to group, aggregate, correlate, route, or partition events. |
| Dimension key | The canonical representation of a dimension or composite dimensions. |
| Matcher | Configuration deciding whether a processor applies to an event. |
| Processor | A pluggable metric-generation component. |
| Processor instance | A configured use of a processor. |
| Metric event | An output produced by a processor. |
| Emission policy | Rules defining when accumulated metrics are emitted. |
| Route | Configuration defining the Kafka destination and partitioning behaviour for emitted metrics. |
| Sink | A downstream consumer or datastore writer. |
| Rollup | A derived aggregate over a larger time period or wider set of dimensions. |

Full definitions and disambiguation (e.g. dimension key vs. Kafka key vs.
shard key) are in [`docs/terminology.md`](docs/terminology.md).

## Non-goals (for this design baseline)

- Not a general-purpose stream-processing framework — it is a metrics
  pipeline built on top of Kafka (and, for the initial model, Kafka Streams
  or Spring Kafka; see [ADR-0006](docs/adr/0006-initial-stream-processing-model.md)).
- Not a query/dashboarding product — it produces queryable data; the
  query/dashboard layer is out of scope beyond the patterns described in
  [`docs/datastore-sinks.md`](docs/datastore-sinks.md).
- Not a general expression/scripting platform — configuration expressions are
  intentionally constrained; see [`docs/security.md`](docs/security.md).
- Not committing to exactly-once semantics, sub-50k-event/s-only scale, or
  any specific SLA in this baseline; see [`docs/open-questions.md`](docs/open-questions.md).

## Repository status

Design baseline (Phase 0 of [`docs/delivery-roadmap.md`](docs/delivery-roadmap.md)).
There is no `src/` yet — interface sketches live in
[`docs/processor-spi.md`](docs/processor-spi.md); implementation begins in
Phase 1.

## Proposed technology stack

Java 21 · Spring Boot · Maven · Apache Kafka · Kafka Streams or a custom
Spring Kafka consumer model (decision pending, see
[ADR-0006](docs/adr/0006-initial-stream-processing-model.md)) · Jackson ·
YAML configuration · JSON Schema · Micrometer · OpenTelemetry ·
Testcontainers · JUnit 5 · MongoDB (first sink).

## Documentation

Start at [`docs/index.md`](docs/index.md). Key entry points:

- [`docs/vision.md`](docs/vision.md) — why this exists
- [`docs/terminology.md`](docs/terminology.md) — the vocabulary used everywhere else
- [`docs/requirements.md`](docs/requirements.md) — functional and non-functional requirements
- [`docs/architecture.md`](docs/architecture.md) — the system design
- [`docs/configuration-model.md`](docs/configuration-model.md) — configuration schema and lifecycle
- [`docs/processor-spi.md`](docs/processor-spi.md) — the pluggable processor interface
- [`docs/adr/README.md`](docs/adr/README.md) — architecture decision records
- [`docs/delivery-roadmap.md`](docs/delivery-roadmap.md) — phased plan
- [`docs/open-questions.md`](docs/open-questions.md) — unresolved decisions
