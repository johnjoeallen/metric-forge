# Routing and partitioning

## Purpose

Define how emitted metric events are mapped to Kafka topics, keys, and
partitions, entirely through configuration.

## Scope

Output-side routing only. Input-side partitioning is assumed producer-owned
(see [`event-flow.md`](event-flow.md)). Distributed/staged aggregation that
*uses* routing to repartition is in
[`distributed-aggregation.md`](distributed-aggregation.md).

## Requirements

See [`requirements.md#output-routing`](requirements.md): configuration-driven
topic, key, partitioning strategy, optional explicit partition, serializer,
headers, schema version, sink classification; all configuration values
validated/sanitised before use; explicit-partition risks documented;
key-based partitioning preferred.

## Proposed design

### Route configuration

```yaml
routes:
  organisation-metrics:
    topic: metrics.organisation
    key: { dimension: organisation-product }
    partitioning: hash-key
    serializer: json
    headers:
      schema-version: "1"
    sink: mongodb-timeseries
```

Fields:

- `topic` — destination topic name; validated against an allow-listed
  pattern (see [`security.md#topic-name-injection`](security.md)) — never
  built by concatenating raw field values into a string.
- `key` — how the output Kafka key is derived: `{ dimension: <name> }` (the
  canonical dimension key, see
  [`dimensions-and-keying.md`](dimensions-and-keying.md)), `{ preserveInput:
  true }`, or `{ fixed: "<literal>" }`.
- `partitioning` — strategy, see below.
- `partition` — optional explicit partition number, only valid alongside
  `partitioning: fixed-partition`.
- `serializer` — `json` initially; reserved for `avro`/`protobuf`.
- `headers` — a validated map of static or field-derived header values (see
  [`security.md#header-injection`](security.md)).
- `schema-version` — carried as a header/metadata field on the emitted
  metric event's envelope, not embedded in the payload structurally, so
  consumers can branch on it without a full payload parse.
- `sink` — a classification tag consumed by
  [`datastore-sinks.md`](datastore-sinks.md) configuration, not a direct
  reference to a sink instance (keeps routing and persistence configuration
  independently deployable).

### Partitioning strategies

| Strategy | Behaviour | When to use |
|---|---|---|
| `hash-key` | Kafka's default hash of the resolved output key | Default. Even distribution, key-affinity preserved. |
| `hash-dimensions` | Hash of a configured subset of dimension components (may differ from the full output key) | When output key needs more/less specificity than the partitioning granularity |
| `preserve-key` | Reuses the input event's Kafka key/partition | When downstream ordering relative to the source stream matters more than dimension-based grouping |
| `fixed-partition` | Always partition `N` | Narrow, deliberate use only — see risks below |
| `round-robin` | Kafka's round-robin (no key) | When no ordering guarantee is needed and maximum spread is desired |
| `custom` (`RouteResolver`) | Pluggable `RouteResolver` implementation (see [`processor-spi.md`](processor-spi.md)) | Domain-specific partitioning logic that doesn't fit the built-in strategies |

`hash-key` is the recommended default: it keeps partitioning
key-derived (so downstream consumer-group ordering by key is preserved)
without hard-coding a partition number.

### Risks of explicit partition assignment

`fixed-partition` couples configuration to the destination topic's current
partition count: if the topic is later repartitioned (partition count
increased), a fixed partition number's meaning relative to the overall
key space silently changes, and if the configured partition number equals
or exceeds the new/actual partition count, sends fail outright. It also
defeats Kafka's built-in load distribution — all metric events for that
route land on one broker partition regardless of volume, which is a direct
path to the global-hot-partition problem described in
[`distributed-aggregation.md#the-global-hot-partition-risk`](distributed-aggregation.md).
`fixed-partition` should be reserved for cases with a hard requirement to
co-locate with a specific existing consumer or compaction key, and is
flagged during semantic configuration validation
(see [`configuration-model.md#lifecycle`](configuration-model.md)) as
requiring explicit justification (a required `reason` field) rather than
being silently accepted.

### Sanitisation

Every configuration-sourced value that ends up in a topic name, key,
header, or serialized envelope is validated at configuration-load time
against an explicit allow-listed pattern (alphanumeric, `.`, `-`, `_` for
identifiers; length bounds; no raw field interpolation into topic names).
Field-derived header/key values are escaped using the same canonical
encoding as dimension keys (see
[`dimensions-and-keying.md#canonical-encoding`](dimensions-and-keying.md)).
See [`security.md`](security.md) for the full threat list this defends
against.

## Alternatives considered

- **Always deriving the output key from the input Kafka key** — rejected:
  couples output partitioning to whatever the upstream producer happened to
  choose, which frequently has nothing to do with the metric's dimension
  (see [`dimensions-and-keying.md`](dimensions-and-keying.md)).
- **Allowing arbitrary string templates for topic names** (e.g.
  `metrics.{{organisationId}}`) — rejected: unbounded topic creation is both
  an operational hazard (topic-per-key) and an injection risk; see
  [`security.md#topic-name-injection`](security.md).
- **Defaulting to `fixed-partition`** — rejected in favor of `hash-key`
  default, per the explicit preference in requirements.

## Trade-offs

`hash-key` distributes load well but means "all metric events for one
dimension key" and "all metric events on one partition" are not
independently controllable without also changing the key — acceptable,
since that coupling is exactly what preserves per-key ordering downstream.

## Failure modes

Send failures are handled per
[`emission-policies.md#retry-after-emission-failure`](emission-policies.md)
and [`reliability.md`](reliability.md). A route referencing a non-existent
topic (where topic existence is checked, see
[`configuration-model.md#lifecycle`](configuration-model.md)) fails
configuration validation at startup rather than failing per-event at
runtime.

## Operational considerations

Kafka send latency, send failures, and per-route/per-partition volume are
required operational metrics; see [`observability.md`](observability.md).
Partition-distribution tests (see
[`testing-strategy.md`](testing-strategy.md)) validate that `hash-key`
routes don't skew under representative dimension-key distributions.

## Security considerations

See [`security.md#topic-name-injection`](security.md) and
[`security.md#header-injection`](security.md).

## Unresolved questions

Whether routes may specify explicit partitions at all in the long term (vs.
removing `fixed-partition` entirely); see
[`open-questions.md`](open-questions.md).
