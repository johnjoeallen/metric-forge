# Testing strategy

## Purpose

Define what gets tested, at what level, and with what tooling, once
implementation begins.

## Scope

Testing approach and levels. Does not itself contain test code — `src/`
placeholders exist only as package/interface sketches (see
[`processor-spi.md`](processor-spi.md)).

## Requirements

See [`requirements.md`](requirements.md) generally; this document operationalises
the "high automated coverage... including mutation testing for important
matching, routing, and emission-policy logic" requirement from the original
design brief.

## Proposed design

### Test levels

| Level | Covers | Tooling |
|---|---|---|
| Configuration schema tests | YAML validates/rejects against `schemas/platform-config.schema.json` | JUnit 5 + a JSON Schema validator |
| Semantic configuration validation | Reference resolution, threshold bounds, breaking-change detection (see [`configuration-model.md#lifecycle`](configuration-model.md)) | JUnit 5 |
| Matcher tests | Predicate correctness, AND/OR/NOT composition, determinism | JUnit 5, property-based where useful |
| Dimension extraction tests | Single/composite/derived/normalised/hierarchical/global forms, canonical encoding | JUnit 5 |
| Processor contract tests | A shared test suite every `MetricProcessor` implementation runs against (init/process/flush contract) | JUnit 5 |
| State recovery tests | Changelog replay reproduces pre-crash state | Testcontainers (Kafka) |
| Emission timing tests | Count, interval, count-or-interval, event-time-window semantics from [`emission-policies.md`](emission-policies.md) | JUnit 5 with an injectable test clock |
| Count threshold tests | Exact-boundary behaviour (Nth event triggers, not N-1th or N+1th) | JUnit 5 |
| Count-or-interval race tests | Simultaneous threshold reach emits once, not twice | JUnit 5 with controlled clock + controlled event sequencing |
| Kafka rebalance tests | Cooperative rebalance preserves/recovers state correctly (see [`state-management.md#rebalance-behaviour`](state-management.md)) | Testcontainers (multi-instance Kafka) |
| Duplicate delivery tests | At-least-once redelivery doesn't double-count where idempotency is expected | Testcontainers |
| Idempotency tests | `idempotencyKey` derivation is deterministic; sink upsert dedupes | JUnit 5 + sink-specific integration test |
| Routing tests | Route resolution produces expected topic/key/partition/headers for each partitioning strategy | JUnit 5 |
| Partition-distribution tests | `hash-key` routing doesn't skew under representative dimension-key distributions | Statistical assertion over simulated key sets |
| Hot-key tests | Behaviour under a single dominant dimension key (memory, latency, no starvation of other keys) | Load test harness |
| Sink contract tests | A shared test suite every `MetricSink` implementation runs against | JUnit 5 |
| MongoDB integration tests | Document shape, shard key behaviour, TTL, idempotent upsert (see [`mongodb-design.md`](mongodb-design.md)) | Testcontainers (MongoDB) |
| Replay tests | Resetting consumer offsets and reprocessing produces idempotent, correct results | Testcontainers |
| Performance tests | Throughput/latency under the benchmark methodology in [`scalability.md#benchmark-methodology`](scalability.md) | JMH / a dedicated load-test harness |
| Soak tests | Extended-duration runs surface memory leaks, state growth, or slow degradation | CI-scheduled long-running job (Phase 4) |
| Fault-injection tests | Broker unavailability, sink failure, malformed input, mid-batch crash | Testcontainers with induced failures (e.g. Toxiproxy) |

### Mutation testing

Matching, routing, and emission-policy logic are high-value-of-correctness,
easy-to-get-subtly-wrong areas (see the semantics documented in
[`emission-policies.md`](emission-policies.md) and
[`routing-and-partitioning.md`](routing-and-partitioning.md)); these are
targeted for mutation testing (e.g. PIT) once implemented, to catch
assertions that pass despite not actually exercising the boundary
conditions they claim to.

### Contract tests as the plugin-safety net

Because processors and sinks are pluggable (see
[`processor-spi.md`](processor-spi.md),
[`datastore-sinks.md`](datastore-sinks.md)), the shared contract test
suites are the primary guarantee that a new plugin behaves correctly
without needing to trust every plugin author to write equivalent tests from
scratch.

## Alternatives considered

- **Testing only at the integration level** (no unit-level matcher/emission
  tests) — rejected: race conditions like count-or-interval ties are much
  cheaper to pin down with a controlled clock at the unit level than to
  reproduce reliably in a full integration test.
- **Skipping mutation testing entirely** — rejected for the specific
  high-risk areas named above, given how easy off-by-one and boundary
  errors are in threshold/routing logic; not required project-wide.

## Trade-offs

Contract test suites add authoring overhead for the first processor/sink of
each kind but pay for themselves on every subsequent plugin.

## Failure modes

Not applicable — this document describes verification, not runtime failure.

## Operational considerations

CI should run configuration schema tests, matcher/dimension/processor unit
tests, and routing tests on every change; Testcontainers-based integration
tests and performance/soak tests run on a slower cadence (e.g. pre-merge for
integration, scheduled for soak) given their cost.

## Security considerations

Fault-injection and hot-key tests double as validation for the
denial-of-service mitigations in
[`security.md#denial-of-service-through-hot-keys`](security.md).

## Unresolved questions

Exact mutation-testing coverage targets and which CI stage soak tests run
in; see [`open-questions.md`](open-questions.md).
