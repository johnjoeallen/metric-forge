# Delivery roadmap

## Purpose

Lay out a phased plan from this design baseline to a horizontally-scaled,
resilient, multi-format, multi-sink platform.

## Scope

Phasing and per-phase scope. Does not commit to dates — this is a
dependency-ordered plan, not a schedule.

## Requirements

Each phase should be independently shippable and should not require
speculative work for a later phase's needs (see the "no premature
abstraction" principle in [`vision.md`](vision.md)).

## Proposed design

### Phase 0 — Design baseline (this repository, current state)

- Terminology ([`terminology.md`](terminology.md))
- Architecture ([`architecture.md`](architecture.md), [`event-flow.md`](event-flow.md))
- Configuration schema ([`configuration-model.md`](configuration-model.md),
  [`schemas/platform-config.schema.json`](../schemas/platform-config.schema.json))
- Processor SPI ([`processor-spi.md`](processor-spi.md))
- Decisions ([`adr/`](adr/)) and open questions ([`open-questions.md`](open-questions.md))

### Phase 1 — Minimal vertical slice

- JSON input only
- Basic matcher (equality/existence predicates)
- One dimension per processor instance (no composites yet)
- `counter` processor only
- `count-or-interval` emission
- One Kafka output route
- MongoDB sink (see [`mongodb-design.md`](mongodb-design.md))
- Operational metrics (see [`observability.md`](observability.md)) for the
  above, end to end

Goal: prove the full pipeline (produce → match → extract → count → emit →
route → sink → query) works for the simplest possible case before adding
breadth.

### Phase 2 — Extensibility

- Composite dimensions (see
  [`dimensions-and-keying.md#dimension-forms`](dimensions-and-keying.md))
- Multiple processor types beyond `counter` (sum, min, max, average, rate at
  minimum; see [`processor-spi.md#initial-processor-catalogue`](processor-spi.md))
- Multiple processor instances matching the same event
- Multiple routes per processor instance
- Processor plugin SPI (third-party `MetricProcessor` modules, see
  [`processor-spi.md#custom-processors-as-plugins`](processor-spi.md))
- Retry and dead-letter handling (see [`reliability.md`](reliability.md))
- Replay support (see [`reliability.md#replay`](reliability.md))

### Phase 3 — Distributed aggregation

- Partial aggregates (see [`distributed-aggregation.md`](distributed-aggregation.md))
- Reduced-dimension rollups
- Global aggregation
- Aggregate datastore (rollup collections, see
  [`mongodb-design.md#rollup-collections`](mongodb-design.md))
- Dashboard query patterns (dimension store, aggregate store, merging query
  service — see [`datastore-sinks.md#query-layer`](datastore-sinks.md))

### Phase 4 — Scale and resilience

- Benchmark beyond 50,000 events/second, per the methodology in
  [`scalability.md#benchmark-methodology`](scalability.md)
- Partition-skew management (see
  [`scalability.md#hot-key-detection-and-partition-skew`](scalability.md))
- State restoration validation under real failure injection (see
  [`testing-strategy.md`](testing-strategy.md))
- Rolling upgrades
- Configuration rollout process hardening (see
  [`configuration-model.md#lifecycle`](configuration-model.md))
- Chaos and soak testing

### Phase 5 — Additional formats and sinks

- Avro or Protobuf deserialisation
- Schema registry integration
- PostgreSQL or time-series sink (see
  [`datastore-sinks.md#supported-sink-types-target`](datastore-sinks.md))
- Object-storage archival sink
- Analytics warehouse sink

## Alternatives considered

- **Building distributed aggregation before a working single-stage
  pipeline** — rejected: Phase 1's narrow vertical slice de-risks the
  hardest integration points (Kafka Streams/consumer model, state recovery,
  MongoDB sink) before adding aggregation complexity on top.
- **Building all processor types before proving one end-to-end** — rejected
  for the same reason; `counter` alone in Phase 1 is deliberately minimal.

## Trade-offs

Phase 1's narrowness means early feedback only covers the simplest path;
composite dimensions, multiple processors, and rollups — likely sources of
design surprises — aren't validated until Phase 2/3.

## Failure modes

Not applicable to a roadmap document.

## Operational considerations

Each phase should ship with the operational metrics relevant to what it
introduces (see [`observability.md`](observability.md)) rather than
deferring observability to a later phase.

## Security considerations

Phase 1 must still satisfy the baseline security requirements
([`security.md`](security.md)) — expression sandboxing and injection
prevention are not deferrable to a later phase.

## Unresolved questions

Whether Phase 2's plugin SPI needs stronger isolation before external
(non-core-team) plugin authors are supported; see
[`open-questions.md`](open-questions.md).
