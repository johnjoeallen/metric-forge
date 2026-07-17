# Reliability

## Purpose

Define how the platform handles failure at every stage: bad input, code
errors, transient infrastructure failures, and configuration mistakes.

## Scope

Failure handling policy. State recovery mechanics are in
[`state-management.md`](state-management.md); emission-specific retry is in
[`emission-policies.md`](emission-policies.md).

## Requirements

See [`requirements.md#reliability`](requirements.md).

## Proposed design

### Malformed events

An event that fails deserialisation, required-field extraction (no default
configured), or a configured `reject` rule (see
[`configuration-model.md#message-handling`](configuration-model.md)) is
routed to a dead-letter topic with a reason code and the original payload,
and does not stop processing of subsequent events. Offset commit proceeds
past the malformed event.

### Unmatched events

An event matching no processor instance is not an error — it's counted (see
`unmatched event rate` in [`observability.md`](observability.md)) and
dropped without further action. No dead-lettering for unmatched events by
default, since "unmatched" is an expected, common outcome, not a fault.

### Processor exceptions

An uncaught exception from `MetricProcessor.process` or `flush` (see
[`processor-spi.md`](processor-spi.md)) is caught by the framework at the
call site, logged with correlation context, counted per processor instance,
and treated as a per-event failure for that processor instance only — it
does not affect other processor instances matching the same event, nor
other partitions. Repeated exceptions from the same processor instance
trigger circuit-breaking (temporarily skip that processor instance,
alerting) rather than an unbounded retry-and-fail loop.

### Retriable vs. non-retriable failures

Retriable: transient Kafka send failures, transient sink write failures,
transient state-store I/O errors — retried with bounded exponential
backoff. Non-retriable: serialization failures, schema violations,
programming errors surfaced as exceptions from a processor's own logic on
the same input repeatedly — routed to dead-letter after exhausting retries,
not retried indefinitely.

### Poison messages, dead-letter and retry topics

A dedicated dead-letter topic per input topic (`<topic>.dlq`) receives
malformed events and events that exhaust non-retriable failure handling,
tagged with failure reason, timestamp, and original topic/partition/offset.
A separate retry topic pattern (`<topic>.retry`) is used for retriable
failures that need to be retried after a delay longer than in-process
backoff affords, to avoid blocking the main partition's offset progress
while waiting.

### Duplicate outputs and idempotent persistence

At-least-once delivery (see
[`state-management.md#duplicate-delivery-idempotency-and-delivery-semantics`](state-management.md))
means duplicate metric events are possible; every metric event carries an
`idempotencyKey` (see [`processor-spi.md`](processor-spi.md)) so sinks can
deduplicate via upsert (see
[`mongodb-design.md#idempotency-key`](mongodb-design.md)) rather than the
platform guaranteeing exactly-once end-to-end by default.

### Configuration errors

Invalid configuration (schema or semantic validation failure, see
[`configuration-model.md#lifecycle`](configuration-model.md)) fails startup
— the service does not start in a partially-valid state.

### Incompatible configuration changes

Changing a processor instance's `type`, a dimension's field set, or a
route's topic on an *existing* name is flagged during semantic validation
as a compatibility risk (existing state keyed by the old shape becomes
orphaned; existing consumers of the old topic may be affected) requiring
explicit acknowledgement (e.g. a `confirmBreakingChange: true` flag) rather
than being silently accepted.

### Processor version changes

`processorVersion` (see [`processor-spi.md`](processor-spi.md)) is carried
on every emitted metric event specifically so downstream consumers and
dashboards can detect and reconcile discontinuities caused by a processor's
logic changing, without the platform needing to migrate historical data.

### Replay

Because input events, metric events, and rollups all live in Kafka topics
with configurable retention, replay is a first-class operation: reset a
consumer group's offsets and reprocess. Idempotency keys make replay safe
for sinks (re-upserts, not duplicates) **only where window boundaries are
deterministic given the same input and configuration version** — true for
`event-time-window` emission, but not for count/interval modes, whose batch
boundaries depend on arrival timing and will re-batch differently on
replay, producing new idempotency keys alongside the originals. Replay of
count/interval-emitted metrics therefore needs a sink-side
truncate-and-rewrite of the affected time range, or should be restricted to
event-time-window configurations; see OQ-8 in
[`open-questions.md`](open-questions.md).

### Disaster recovery

Recovery from total instance loss relies on: Kafka topic retention (input
and metric topics) for replay, changelog-topic-backed state recovery (see
[`state-management.md`](state-management.md)), and version-controlled
configuration for redeployment. Multi-region/multi-datacenter DR is out of
scope for this baseline; see [`open-questions.md`](open-questions.md).

## Alternatives considered

- **Fail the whole event on one processor instance's exception** — rejected:
  one buggy or overloaded processor instance shouldn't take down matching
  and other processor instances for the same event.
- **Exactly-once end-to-end by default** — rejected as the default given its
  cost (transactional producers/consumers across every hop); left as an
  opt-in per [ADR-0006](adr/0006-initial-stream-processing-model.md) and
  [`open-questions.md`](open-questions.md).
- **Silently accepting breaking configuration changes** — rejected: an
  accidental dimension-field change should not silently orphan existing
  state without an operator noticing.

## Trade-offs

At-least-once-plus-idempotency is operationally simpler than end-to-end
exactly-once but pushes deduplication responsibility onto every sink.

## Failure modes

Covered inline above per category.

## Operational considerations

Dead-letter rate is a required operational metric (see
[`observability.md`](observability.md)); circuit-breaker state per
processor instance should be visible via health/readiness endpoints.

## Security considerations

Dead-letter topics carry raw payloads and must be subject to the same
access controls and retention limits as input topics (see
[`security.md`](security.md)).

## Unresolved questions

Exact-once requirements and disaster-recovery/retention periods; see
[`open-questions.md`](open-questions.md).
