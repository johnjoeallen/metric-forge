# Requirements

## Purpose

Enumerate the functional and non-functional requirements the design must
satisfy. This document is the source of truth for "must support"; other
documents describe *how* each requirement is met.

## Scope

Requirements only, organised by area. Design decisions and trade-offs live
in the linked per-area documents.

## Functional requirements

### Generic message handling

The system must not depend on a single message schema. Configuration must
support: message type identification, field extraction, nested field
extraction, optional fields, derived values, composite dimensions,
constants, type conversion, default values, validation, and message
rejection rules. Initial deserialisation targets JSON, with room for Avro,
Protobuf, or custom deserialisers. See
[`configuration-model.md`](configuration-model.md#message-handling) and
[`delivery-roadmap.md`](delivery-roadmap.md#phase-5--additional-formats-and-sinks).

### Configurable matching

A matcher must support: topic, message type, field existence, equality,
inequality, numeric comparison, regular expression, set membership, boolean
expressions, and logical AND/OR/NOT, composable so multiple processor
instances can match the same event. Matching must be deterministic,
side-effect free, observable, and efficient. See
[`configuration-model.md`](configuration-model.md#matchers) and
[`security.md`](security.md#unsafe-expressions).

### Dimensions

Dimensions must be first-class, reusable configuration elements supporting:
single field, multiple fields, derived value, normalised value, hierarchical
value, or absence (global metric). The design must keep business dimensions,
processor state keys, Kafka message keys, Kafka partition selection, and
datastore shard keys as distinct, explicitly-related concepts, and must
define a deterministic canonical encoding for composite dimension keys. See
[`dimensions-and-keying.md`](dimensions-and-keying.md).

### Processor model

Processors must be pluggable via a stable SPI, must receive validated
configuration and (where practical) already-extracted values, and must not
construct Kafka producer records directly — they emit logical metric events
through a framework-owned emitter. Required initial processor types: count,
sum, minimum, maximum, average, rate, histogram, percentile approximation,
state duration, transition count, distinct count. Custom processors must be
addable without core matching/routing changes. See
[`processor-spi.md`](processor-spi.md).

### Stateful processing

State must be scopable per processor instance, dimension key, Kafka
partition, and/or processing window, and must preserve ordering for events
sharing a required key. See [`state-management.md`](state-management.md).

### Emission policies

Must support at minimum: fixed count, fixed interval, count-or-interval
(first threshold wins), event-time window boundary, and explicit
flush/shutdown. Exact semantics for threshold precedence, reset behaviour,
empty-interval emission, partial batches, shutdown, rebalance, and retry
after emission failure must be documented. See
[`emission-policies.md`](emission-policies.md).

### Output routing

Routing must be configuration-driven: destination topic, output key,
partitioning strategy, optional explicit partition, serializer, headers,
schema version, and sink classification, all validated and sanitised before
use. See [`routing-and-partitioning.md`](routing-and-partitioning.md).

### Distributed aggregation

The design must support aggregating across all values of a dimension without
a single permanent bottleneck, via staged/hierarchical aggregation. See
[`distributed-aggregation.md`](distributed-aggregation.md).

### Datastore model

Datastore persistence must live outside the processor core, behind a sink
abstraction, with MongoDB as the first implementation and a documented path
to PostgreSQL, time-series stores, object storage, and analytics warehouses.
See [`datastore-sinks.md`](datastore-sinks.md) and
[`mongodb-design.md`](mongodb-design.md).

## Constraints

### Kafka-only interconnects (business mandate)

All interconnects between components — event ingestion, metric-event
distribution, rollup inputs/outputs, state changelogs — must use Kafka.
This is an externally-imposed business mandate, not a discretionary
architecture choice: no RPC between pipeline stages, no shared external
state stores, no non-Kafka message brokers as component-to-component
transport. Terminal boundaries (producers publishing into input topics;
sinks writing to their datastores; dashboards querying datastores) are the
pipeline's ends, not interconnects. See
[ADR-0001](adr/0001-use-kafka-as-distribution-backbone.md).

## Non-functional requirements

### Throughput and scalability

Must support horizontal scaling meaningfully beyond the ~50,000 events/second
baseline of the existing specialised implementation, with documented
assumptions rather than an unqualified linear-scalability claim. See
[`scalability.md`](scalability.md).

### Reliability

Must define behaviour for malformed events, unmatched events, processor
exceptions, retriable vs. non-retriable failures, poison messages,
dead-letter/retry topics, duplicate outputs, idempotent persistence,
configuration errors, incompatible configuration/processor-version changes,
replay, and disaster recovery. See [`reliability.md`](reliability.md).

### Observability

Must expose the operational metrics, structured logs, traces, correlation
IDs, health, and readiness checks listed in
[`observability.md`](observability.md), without unbounded-cardinality
operational metrics.

### Security

Must constrain configuration expressions to a sandboxed evaluator, validate
and sanitise all configuration-derived values used in generated strings
(topic names, keys, headers, paths, queries), and address the threats listed
in [`security.md`](security.md).

### Configuration lifecycle

Configuration must be versioned, schema-validated, semantically validated,
fail closed on invalid input at startup, and support the reuse, rollout, and
rollback properties described in
[`configuration-model.md`](configuration-model.md#lifecycle).

## Out of scope for this baseline

- A query/dashboard UI (only the data model and query patterns are in scope).
- A general-purpose scripting or plugin marketplace.
- A specific SLA or uptime commitment.
- Multi-region/multi-datacenter replication design (tracked as an open
  question, see [`open-questions.md`](open-questions.md)).

## Unresolved questions

See [`open-questions.md`](open-questions.md).
