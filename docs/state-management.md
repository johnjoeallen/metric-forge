# State management

## Purpose

Define state ownership, scoping, consistency, and recovery semantics for
stateful processors.

## Scope

Processor state only (in-process and its persistence/recovery). Emission
timing that reads this state is in
[`emission-policies.md`](emission-policies.md). Kafka Streams vs. custom
consumer trade-offs are decided in
[ADR-0006](adr/0006-initial-stream-processing-model.md); this document
describes the state model both approaches must satisfy.

## Requirements

See [`requirements.md#stateful-processing`](requirements.md): state must be
scopable per processor instance, dimension key, Kafka partition, and/or
window, and must preserve ordering for events sharing a required key.

## Proposed design

### Scoping

State is keyed by `(processorInstanceName, dimensionKey, sourcePartition[,
windowStart])`. Including `sourcePartition` in the key means:

- state for a given dimension key is only ever mutated by the single
  consumer thread/task owning that input partition (assuming the dimension
  key's fields are derivable independent of cross-partition state), which
  gives lock-free, single-threaded access to each state entry;
- the same dimension key appearing on two different input partitions
  (because the producer's Kafka key differs from the dimension key — see
  [`dimensions-and-keying.md`](dimensions-and-keying.md)) produces two
  separate state entries, which must be combined downstream (rollup stage,
  see [`distributed-aggregation.md`](distributed-aggregation.md)) rather
  than assumed to be one logical counter.

This is a deliberate trade-off: it sacrifices a single global counter per
dimension key in exchange for embarrassingly parallel, contention-free
processing. See [`distributed-aggregation.md`](distributed-aggregation.md)
for how per-partition partials become a single logical total.

### Ordering

Because state mutation for a given `(dimensionKey, sourcePartition)` happens
only on the thread/task consuming that partition, and Kafka guarantees
in-partition order, ordering is preserved for any two events that (a) land
on the same input partition and (b) resolve to the same dimension key —
which covers the common case where the producer's Kafka key already
determines or subsumes the dimension key. If a producer's key does *not*
align with the dimension key, cross-partition ordering for that dimension
key is not guaranteed by this design; see
[`open-questions.md`](open-questions.md).

### Storage options

| Option | Recovery | Scale limit | Notes |
|---|---|---|---|
| In-memory only | none — cold start | bounded by heap | fastest; acceptable only where state loss on restart is tolerable or windows are short |
| Local persistent (e.g. RocksDB) | replay changelog or local disk | bounded by local disk | Kafka Streams' default state-store model |
| Kafka Streams state store (changelog-backed) | automatic via changelog topic + standby replicas | bounded by local disk, distributed via partitions | recommended default, see below |
| External state store (e.g. Redis) | store's own durability | store-dependent | **not permitted** — a shared external store is a non-Kafka interconnect, ruled out by the Kafka-only mandate ([ADR-0001](adr/0001-use-kafka-as-distribution-backbone.md)); listed for completeness |

**Recommendation:** Kafka Streams-style local persistent state backed by a
changelog topic (whether via Kafka Streams itself or a custom
implementation using the same pattern — see
[ADR-0006](adr/0006-initial-stream-processing-model.md)). Rationale: state
is naturally partition-scoped (matching the scoping model above), recovery
is automatic via changelog replay, and standby replicas bound
rebalance-induced downtime — all without operating a separate stateful
external system.

### Restoration after restart

On restart, a task recovers its state by replaying the changelog topic (or,
with standby replicas warmed on another instance, promoting that standby)
before resuming consumption. Recovery time is proportional to state size per
partition, which is why state expiry (below) matters operationally.

### Rebalance behaviour

A consumer-group rebalance reassigns partitions (and their associated state)
to different instances. Cooperative/incremental rebalancing is preferred
over eager rebalancing to avoid a stop-the-world pause across all partitions
when only some are reassigned. State for a reassigned partition must be
either already replicated (standby) or replayed from the changelog before
the new owner resumes processing that partition — during that gap, events
for that partition queue in Kafka rather than being dropped.

### Duplicate delivery, idempotency, and delivery semantics

At-least-once delivery from the input topic is the baseline assumption:
consumer offset commits happen after (not before) state mutation and metric
emission, so a crash between mutation and commit can replay an event.
Processors must therefore either be naturally idempotent for their
operation (e.g. `max` is idempotent under replay) or rely on the
`idempotencyKey` carried on emitted `MetricEvent`s (see
[`processor-spi.md`](processor-spi.md)) so downstream sinks can deduplicate
(see [`mongodb-design.md#idempotency-key`](mongodb-design.md)). Exactly-once
Kafka semantics (transactional producer + `read_committed` consumers) is
evaluated as a stronger guarantee for the internal metric-topic hop, not
assumed by default; see [ADR-0006](adr/0006-initial-stream-processing-model.md)
and [`open-questions.md`](open-questions.md).

### State expiry and cleanup

State entries for inactive dimension keys must be expirable, or memory (and
changelog size) grows unbounded as new dimension key values appear over
time. Expiry is time-window-scoped by default (state tied to a window is
dropped once the window closes and its grace period elapses, see
[`emission-policies.md`](emission-policies.md)); for non-windowed processors
(e.g. a running lifetime counter), an explicit inactivity TTL configuration
is required before Phase 2 ships non-windowed long-lived processors (see
[`delivery-roadmap.md`](delivery-roadmap.md)).

### Memory limits, hot dimensions, skewed partitions

Per-instance memory is bounded by (active dimension keys) × (state size per
key) × (partitions owned by that instance). A small number of
disproportionately active dimension keys ("hot dimensions") or an uneven
distribution of dimension keys across partitions ("skewed partitions") can
blow this budget on specific instances even when aggregate cluster memory is
sufficient. See [`scalability.md#hot-key-detection`](scalability.md) for
detection and [`distributed-aggregation.md`](distributed-aggregation.md) for
the staged-aggregation mitigation.

## Alternatives considered

- **Global (partition-independent) state keyed only by dimension key** —
  rejected: requires cross-partition coordination (locking or a shared
  store) on every event, which does not scale to the target throughput; see
  [`scalability.md`](scalability.md).
- **External store (e.g. Redis) as the state backend** — rejected: adds a
  network hop and an operational dependency per event, and — decisively — a
  shared external store is a non-Kafka interconnect, which the business
  mandate in [ADR-0001](adr/0001-use-kafka-as-distribution-backbone.md)
  prohibits. Cases needing cross-instance state combination go through
  topics ([`distributed-aggregation.md`](distributed-aggregation.md)).
- **Stateless processing with all aggregation deferred to the datastore** —
  rejected: contradicts the requirement that rolling metrics be computed by
  the stream-processing layer (see
  [`mongodb-design.md`](mongodb-design.md)), and loses the ability to batch
  emission.

## Trade-offs

Partition-scoped state trades a single global counter per dimension key for
contention-free parallelism, pushing global correctness to an explicit
rollup stage rather than the base processor.

## Failure modes

Changelog replay failure or corruption; see
[`reliability.md#disaster-recovery`](reliability.md). Processor exceptions
during state mutation are caught without corrupting the state entry; see
[`reliability.md#processor-exceptions`](reliability.md).

## Operational considerations

State count and state memory per processor instance are required
operational metrics; see [`observability.md`](observability.md).

## Security considerations

Unbounded dimension cardinality is a memory-exhaustion vector; see
[`security.md#unbounded-cardinality`](security.md).

## Unresolved questions

State-store implementation choice (Kafka Streams vs. custom), exact-once
requirements, and cross-partition ordering guarantees when producer keys
don't align with dimension keys; see [`open-questions.md`](open-questions.md).
