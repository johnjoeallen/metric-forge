# Architecture decision records

Each ADR records one significant decision: its context, the decision
itself, and its consequences. ADRs are immutable once accepted — a reversed
decision gets a new ADR that supersedes the old one, not an edit.

Statuses: **Proposed** (under discussion), **Accepted** (in force),
**Superseded by ADR-NNNN**.

| ADR | Title | Status |
|---|---|---|
| [0001](0001-use-kafka-as-distribution-backbone.md) | Use Kafka as the distribution backbone | Accepted |
| [0002](0002-constrained-jsonpath-for-field-extraction.md) | Constrained JSONPath for field extraction | Accepted |
| [0003](0003-separate-processing-from-persistence.md) | Separate processing from persistence | Accepted |
| [0004](0004-at-least-once-with-idempotent-sinks.md) | At-least-once delivery with idempotent sinks | Accepted |
| [0005](0005-declaration-order-canonical-key-encoding.md) | Declaration-order canonical dimension-key encoding | Accepted |
| [0006](0006-initial-stream-processing-model.md) | Initial stream-processing model (Kafka Streams vs. custom consumer) | Proposed |

Unresolved decisions that have not yet reached ADR form live in
[`../open-questions.md`](../open-questions.md).
