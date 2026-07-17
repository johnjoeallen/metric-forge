# Dimensions and keying

## Purpose

Define dimensions as a first-class concept and precisely distinguish them
from the other "key-shaped" concepts in the system: processor state keys,
Kafka message keys, Kafka partition selection, and datastore shard keys.

## Scope

Dimension configuration shape and canonical key encoding. Processor state
storage mechanics are in [`state-management.md`](state-management.md);
output-side key usage is in
[`routing-and-partitioning.md`](routing-and-partitioning.md).

## Requirements

See [`requirements.md#dimensions`](requirements.md): dimensions must support
single field, multiple fields, derived, normalised, hierarchical, or absent
(global) forms; the five related-but-distinct concepts must not be treated
as identical; composite dimension keys need a deterministic canonical
encoding.

## Proposed design

### Dimension forms

```text
region                              -- single field
organisationId                      -- single field
organisationId + productType        -- composite (multiple fields)
country + channel + responseCode    -- composite (three fields)
global                               -- absent: dimensionless metric
```

A hierarchical dimension (e.g. `region` containing `country` containing
`city`) is modelled as a normal composite dimension whose canonical encoding
preserves the hierarchy order (`region/country/city`), so a rollup can
truncate the encoded key at a hierarchy boundary rather than needing a
separate hierarchical-key type. A normalised dimension is a field with a
configured `transform` (e.g. lower-casing, trimming, mapping through a
lookup table) applied before encoding — see
[`configuration-model.md#dimensions`](configuration-model.md).

### Canonical encoding

Composite dimension keys are encoded deterministically as:

```text
<dimension-name>:<field1-name>=<field1-value>|<field2-name>=<field2-value>|...
```

with field order fixed by declaration order in configuration (not
alphabetical, not input order), values UTF-8 encoded, and reserved
characters (`|`, `=`, `:`, `%` — the escape character itself, so decoding
is unambiguous — and any raw control characters) percent-escaped.
This guarantees:

- **Determinism** — the same logical dimension always encodes to the same
  string regardless of which field happened to be extracted first from the
  raw event.
- **Collision safety** — escaping prevents e.g. `a=1|b=2` colliding with a
  differently-split encoding of a similar value.
- **Debuggability** — the encoded key is human-readable in logs and
  datastore documents without a decoding step.

A global (dimensionless) metric encodes as the literal dimension name with
no field segment, e.g. `global:`.

### The distinct key-shaped concepts

| Concept | Owned by | Typical value | May equal dimension key? |
|---|---|---|---|
| Business dimension | `dimensions.*` config | the semantic grouping, e.g. `organisation-product` | n/a — this *is* the dimension |
| Processor state key | processing engine | `(processorInstanceName, dimensionKey, partition[, window])` | contains the dimension key as one component, never equals it alone |
| Kafka message key (input) | upstream producers | whatever ordering key the producer chose | often unrelated to any dimension |
| Kafka message key (output) | a route's `key` config | frequently the dimension key, but explicitly configured | may or may not equal the dimension key |
| Kafka partition selection | a route's `partitioning` strategy | derived from the output key by default | derived from, not identical to, the key |
| Datastore shard key | a sink's persistence config | often `(dimensionKey, windowStart)` or similar | derived from the dimension key plus other fields, not identical |

Treating any two of these as interchangeable is the most common source of
subtle bugs in bespoke pipelines (e.g. assuming the input Kafka key
determines output partitioning, or that a MongoDB shard key can just be the
dimension key with no time component). This design keeps every mapping
between them explicit and separately configurable — see
[`routing-and-partitioning.md`](routing-and-partitioning.md) for
input-key-independent output routing, and
[`mongodb-design.md#shard-keys`](mongodb-design.md) for shard key
composition.

### Global metrics

A processor instance with `dimensions: [global]` (empty `fields`) maintains
a single state entry per `(processorInstanceName, partition[, window])` —
i.e. the dimension key component is fixed rather than absent, so the state
key shape stays uniform. See [`distributed-aggregation.md`](distributed-aggregation.md)
for how per-dimension metrics are rolled up into global ones without every
partition writing to one hot state entry.

## Alternatives considered

- **Treating Kafka key as the dimension key** — rejected: producers don't
  control dimension semantics, and this would force every output topic to
  share the input's partitioning scheme.
- **Alphabetically-ordered composite key encoding** — rejected in favor of
  declaration-order encoding: alphabetical ordering is implicit and breaks
  human debuggability (`amount=...|organisationId=...` reads worse than
  `organisationId=...|productType=...` in declared, semantically meaningful
  order).
- **Binary/hashed composite keys** — rejected as the default: opaque keys
  are harder to debug in logs and datastores; a hashed variant remains
  available as a route-level option for cardinality-sensitive Kafka keys
  (see [`routing-and-partitioning.md`](routing-and-partitioning.md)).

## Trade-offs

Declaration-order, escaped-string encoding is more verbose than a hash but
is debuggable without tooling; acceptable given dimension cardinality is
expected to be bounded (see [`open-questions.md`](open-questions.md) for the
unresolved maximum-cardinality question).

## Failure modes

A field required by a dimension but absent from the event (and without a
configured default) causes that dimension to fail extraction for that
event; see [`reliability.md#malformed-events`](reliability.md) for how this
is handled (typically: skip that processor instance for this event, don't
fail the whole event).

## Operational considerations

Hot dimension keys (a small number of keys receiving disproportionate
traffic) are a distinct operational concern from hot Kafka partitions; see
[`scalability.md#hot-key-detection`](scalability.md).

## Security considerations

Unbounded-cardinality dimensions are a memory-exhaustion and
metrics-cardinality risk; see
[`security.md#unbounded-cardinality`](security.md).

## Unresolved questions

Maximum supported dimension cardinality; see [`open-questions.md`](open-questions.md).
