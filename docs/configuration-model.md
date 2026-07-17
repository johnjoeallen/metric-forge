# Configuration model

## Purpose

Define the configuration schema, its expression mechanism, and its
lifecycle (validation, versioning, rollout, rollback).

## Scope

Covers message handling configuration, matchers, dimensions, processors,
emission policies, routes, and sinks, plus the configuration lifecycle.
Processor *behaviour* is in [`processor-spi.md`](processor-spi.md); routing
*behaviour* is in [`routing-and-partitioning.md`](routing-and-partitioning.md).

## Requirements

See [`requirements.md#generic-message-handling`](requirements.md),
[`requirements.md#configurable-matching`](requirements.md), and
[`requirements.md#configuration-lifecycle`](requirements.md).

## Proposed design

### Expression mechanism

Field extraction needs a path language. Options considered:

| Option | Pros | Cons |
|---|---|---|
| JSONPath | Familiar, widely implemented, supports filters/wildcards | Filter/script syntax varies by implementation; some implementations allow expensive or unsafe constructs |
| JSON Pointer (RFC 6901) | Tiny, unambiguous, trivially safe | No wildcards, filters, or computed access — too limited for optional/nested/derived extraction |
| JMESPath | Clean, well-specified, safe (no code execution), good for transforms | Less familiar to most engineers than JSONPath; slightly heavier to embed |
| Constrained custom expression language | Exactly the surface needed, easiest to sandbox tightly | Build/maintain cost; no ecosystem tooling |

**Recommendation:** a constrained subset of JSONPath (dot/bracket field
access, array indexing, no scripting/filter-function extensions) for the
first implementation, used purely for field addressing — not as a general
transform language. Derived values and type conversion are expressed as
separate, explicit configuration keys (`transform`, `type`, `default`), not
embedded in the path expression. This keeps the path language declarative
and side-effect free, satisfies the "no arbitrary code execution" security
requirement (see [`security.md`](security.md)), and matches the field
addressing model most engineers already know from JSONPath/JMESPath tooling.
JMESPath is the fallback if constrained JSONPath proves too limited for
derived-value composition during Phase 1.

### Message handling

```yaml
message-types:
  payment-completed:
    topic: payments.events
    format: json
    identify:
      path: $.eventType
      equals: PAYMENT_COMPLETED
    fields:
      - name: organisationId
        path: $.organisationId
        type: string
        required: true
      - name: amount
        path: $.payment.amount
        type: decimal
        required: true
        default: "0"
      - name: region
        path: $.metadata.region
        type: string
        required: false
      - name: productType
        path: $.product.type
        type: string
        validation:
          oneOf: [CHECKING, SAVINGS, CARD]
    reject:
      - path: $.payment.amount
        lessThan: 0
```

`format: json` is the only supported value initially; the schema reserves
`format` for `avro` / `protobuf` / custom deserialisers (see
[`delivery-roadmap.md#phase-5`](delivery-roadmap.md)). Nested field
extraction uses path segments (`$.payment.amount`); composite dimensions
reference multiple named fields (see
[`dimensions-and-keying.md`](dimensions-and-keying.md)). `reject` rules drop
(or dead-letter, see [`reliability.md`](reliability.md)) an event before
matching runs.

### Matchers

```yaml
matchers:
  successful-payment:
    all:
      - path: $.eventType
        equals: PAYMENT_COMPLETED
      - path: $.status
        equals: SUCCESS
  large-or-flagged:
    any:
      - path: $.payment.amount
        greaterThan: 10000
      - path: $.flags.review
        equals: true
  not-test-traffic:
    not:
      - path: $.metadata.source
        equals: TEST
```

Supported predicates: `exists`, `equals`, `notEquals`, `greaterThan` /
`lessThan` (and `orEqual` variants), `matches` (regular expression, see
[`security.md#malicious-regular-expressions`](security.md) for ReDoS
mitigation), and `in` (set membership against a configured list). `all`,
`any`, and `not` compose predicates or nested matcher blocks (AND/OR/NOT).
Matchers may additionally scope by `topic` and reference a `message-type`.
Matching is required to be deterministic and side-effect free — predicates
read only the event and static configuration, never external state.

### Dimensions

See [`dimensions-and-keying.md`](dimensions-and-keying.md) for full design;
summary schema:

```yaml
dimensions:
  organisation-product:
    fields:
      - path: $.organisationId
        type: string
      - path: $.product.type
        type: string
  global:
    fields: []
```

An empty `fields` list denotes a global (dimensionless) metric.

### Processors

```yaml
processors:
  payment-count:
    type: counter
    matcher: successful-payment
    dimensions: [organisation-product]
    config: {}
    emission:
      mode: count-or-interval
      count: 1000
      interval: PT10S
    routes: [organisation-metrics]
```

`type` selects a registered processor implementation (see
[`processor-spi.md`](processor-spi.md)); `config` is processor-specific and
validated against that processor's own schema fragment.

### Emission policies

See [`emission-policies.md`](emission-policies.md) for full semantics;
summary forms:

```yaml
emission: { mode: count, count: 1000 }
emission: { mode: interval, interval: PT10S }
emission: { mode: count-or-interval, count: 1000, interval: PT10S }
emission: { mode: event-time-window, size: PT1M, grace: PT10S }
```

### Routes and sinks

See [`routing-and-partitioning.md`](routing-and-partitioning.md) for full
semantics; summary:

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

### Reuse

`dimensions`, `matchers`, `processors`, `emission` (as named presets), and
`routes` are all top-level, named, referenceable blocks — a processor
references a matcher and dimensions by name rather than inlining them, so
the same matcher or dimension definition can back multiple processors.

## Lifecycle

- **Format:** YAML for authoring; validated against
  [`schemas/platform-config.schema.json`](../schemas/platform-config.schema.json)
  (JSON Schema) at load time.
- **Semantic validation** runs after schema validation: matcher/dimension/route
  references resolve, emission thresholds are positive, regular expressions
  pass a complexity check (see [`security.md`](security.md)), and — where a
  Kafka admin client is available — route topics/partition counts are
  checked to exist.
- **Startup failure on invalid configuration**: the service refuses to start
  rather than run with partially-invalid configuration.
- **Versioning:** the top-level `platform.version` is the configuration
  schema version. Each named processor instance and route additionally
  carries an implicit version derived from its content hash, recorded in
  emitted metric events (see [`mongodb-design.md`](mongodb-design.md)) so
  downstream consumers can detect definition changes.
- **Immutable snapshots:** a loaded configuration is treated as an immutable
  snapshot for the lifetime of the process; changing behaviour means loading
  a new snapshot, not mutating the running one.
- **Hot reload vs. restart:** hot reload is an open question (see
  [`open-questions.md`](open-questions.md)) — the safe baseline for Phase 1
  is restart-to-apply, with hot reload considered later once state-migration
  semantics for changed dimensions/processors are designed.
- **Rollout/rollback:** configuration is deployed and versioned the same way
  as application code (e.g. checked into version control, deployed via the
  same pipeline), so rollback is a redeploy of a prior configuration
  snapshot; there is no separate configuration-only rollback mechanism in
  this baseline.
- **Audit trail:** relies on the version-control history of the
  configuration source plus deployment/audit logs; no separate
  configuration-audit subsystem in this baseline.
- **Compatibility checks:** semantic validation flags processor `type`
  changes, dimension field changes, and route topic changes on an existing
  named entity as potentially incompatible (see
  [`reliability.md#incompatible-configuration-changes`](reliability.md)).

## Alternatives considered

- **Full JSONPath with filter expressions** — rejected for the initial
  release due to sandboxing complexity; revisit if constrained JSONPath
  proves insufficient.
- **Code-based configuration** (e.g. a Kotlin/Java DSL) — rejected: fails
  the "configuration change, not code change" goal in
  [`vision.md`](vision.md) and complicates validation/versioning.
- **Database-stored configuration with a live admin UI** — deferred; YAML +
  version control is simpler to audit and matches the "immutable snapshot"
  model for this baseline.

## Trade-offs

Restart-to-apply is operationally simpler and safer than hot reload but
means every configuration change costs a deployment; acceptable for the
baseline, revisited in [`open-questions.md`](open-questions.md).

## Failure modes

Invalid configuration fails startup (fail closed); see
[`reliability.md#configuration-errors`](reliability.md).

## Operational considerations

Configuration version is exposed as an operational metric (see
[`observability.md`](observability.md)) so running instances' active
configuration is visible without log-diving.

## Security considerations

See [`security.md`](security.md) — expression sandboxing, injection
prevention for topic names/keys/headers, and secrets handling all apply
directly to this configuration surface.

## Unresolved questions

Hot reload strategy, canonical composite-key encoding stability across
config changes, and configuration-audit tooling; see
[`open-questions.md`](open-questions.md).
