# ADR-0004 — At-least-once delivery with idempotent sinks

**Status:** Accepted

## Context

A crash between state mutation/emission and offset commit replays events;
a produce retry can duplicate metric events. The alternatives are
exactly-once semantics (Kafka transactions on every hop — significant cost
and constrains the processing model, see OQ-7 in
[`../open-questions.md`](../open-questions.md)) or at-least-once with
downstream deduplication.

## Decision

At-least-once is the baseline for every hop. Every emitted `MetricEvent`
carries a deterministic `idempotencyKey` derived from
`(processorInstanceName, dimensionKey, sourcePartition, windowStart)`
([`../processor-spi.md`](../processor-spi.md)), and sinks deduplicate on it
([`../mongodb-design.md#idempotency-key`](../mongodb-design.md)). Offset
commits happen after state mutation and emission, never before.

## Consequences

- Every sink implementation must provide keyed deduplication; this is part
  of the `MetricSink` contract tests
  ([`../testing-strategy.md`](../testing-strategy.md)).
- Deduplication is only as good as key determinism: count/interval emission
  boundaries are not deterministic under replay, so replay idempotency is
  limited to event-time-window emissions (OQ-8 in
  [`../open-questions.md`](../open-questions.md)).
- Rollup aggregators consume already-aggregated partials, where a duplicate
  is not naturally idempotent — the strongest argument for revisiting
  exactly-once on that hop (OQ-7).
