# ADR-0005 — Declaration-order canonical dimension-key encoding

**Status:** Accepted

## Context

Composite dimension keys need a deterministic string encoding used for
state keys, output Kafka keys, idempotency keys, and datastore documents.
Candidates: alphabetical field ordering (implicit, reads poorly),
binary/hashed encoding (compact but opaque in logs and datastores), or
declaration-order escaped strings.

## Decision

Encode as
`<dimension-name>:<field1>=<value1>|<field2>=<value2>|...` with field order
fixed by declaration order in configuration, values UTF-8, and `|`, `=`,
`:`, `%`, and control characters percent-escaped
([`../dimensions-and-keying.md#canonical-encoding`](../dimensions-and-keying.md)).
A hashed variant remains available as a per-route option for
cardinality-sensitive Kafka keys.

## Consequences

- Keys are human-readable in logs and datastore documents with no decoding
  step.
- Escaping guarantees collision safety between structurally different value
  sets.
- Reordering fields in a dimension definition changes every derived key —
  effectively a breaking configuration change (OQ-4 in
  [`../open-questions.md`](../open-questions.md)).
- Encoded keys are longer than a hash; acceptable while dimension
  cardinality stays bounded (OQ-1).
