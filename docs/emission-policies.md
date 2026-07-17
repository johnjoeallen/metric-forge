# Emission policies

## Purpose

Define exactly when accumulated processor state becomes an emitted metric
event, including edge-case semantics that are easy to get wrong.

## Scope

Policy semantics only. What happens to an emitted `MetricEvent` afterwards
is [`routing-and-partitioning.md`](routing-and-partitioning.md); the state
being emitted is described in [`state-management.md`](state-management.md).

## Requirements

See [`requirements.md#emission-policies`](requirements.md): must support
count, interval, count-or-interval, event-time window, and explicit
flush/shutdown, with documented semantics for threshold precedence, reset,
empty intervals, partial batches, shutdown, rebalance, retry, and
event-time/late-event handling.

## Proposed design

### Modes

```yaml
emission: { mode: count, count: 1000 }
```
Emit once exactly `count` matching events have been accumulated since the
last emission (or since state creation, for the first emission). Count is
per state entry (i.e. per processor instance × dimension key × partition),
not global.

```yaml
emission: { mode: interval, interval: PT10S }
```
Emit every `interval`, measured in processing time from the last emission
(or from first accumulation for a not-yet-emitted state entry). Uses the
`ProcessorContext.clock()` (see [`processor-spi.md`](processor-spi.md)), not
wall-clock directly, so tests can control time.

```yaml
emission: { mode: count-or-interval, count: 1000, interval: PT10S }
```
Emit when *either* threshold is reached — whichever comes first.

```yaml
emission: { mode: event-time-window, size: PT1M, grace: PT10S }
```
Emit when the window closes: at `windowStart + size + grace`, evaluated
against event time (the max event timestamp seen for that window), not
processing time. `grace` bounds how long the window stays open for late
events after its nominal end.

### Interval evaluation without events

Time-based triggers (interval, count-or-interval's interval arm,
event-time-window close) cannot be evaluated only "after each `process()`
call" — a state entry that accumulates events and then goes quiet would
never emit until shutdown. The framework therefore drives time-based
evaluation from a per-partition timer (a Kafka Streams punctuator or an
equivalent scheduled check in a custom consumer — see
[ADR-0006](adr/0006-initial-stream-processing-model.md)) that periodically
sweeps the partition's state entries for elapsed intervals and closed
windows, on the same thread that owns the partition's state so the
single-writer guarantee in
[`state-management.md#scoping`](state-management.md) is preserved. Count
thresholds are still checked inline after each `process()` call; timer
resolution bounds how late an interval emission can fire and is a framework
tuning parameter, not per-processor configuration.

### Semantics

- **Which threshold wins (count-or-interval):** the first condition checked
  after each `process()` call to reach its threshold triggers emission;
  ties (both reached on the same event) emit once, not twice.
- **Reset after emission:** all accumulators for that state entry
  (count-since-last-emission, timer-since-last-emission) reset atomically
  with the emission call — no window of double-counting or dropped counts
  between reset and the next `process()`.
- **Empty interval emissions:** interval-based modes do **not** emit if no
  matching events accumulated since the last emission — an interval elapsing
  with zero accumulated state produces no `MetricEvent`. This avoids
  flooding output topics with empty metric events for inactive dimension
  keys, at the cost of downstream consumers not being able to distinguish
  "zero activity" from "no update yet" without a separate liveness signal
  (see [`open-questions.md`](open-questions.md)).
- **Partial batches:** count-mode state entries with fewer than `count`
  accumulated events at shutdown are flushed as a partial batch (see
  shutdown below), not discarded and not padded.
- **Application shutdown:** on graceful shutdown, every state entry with
  non-empty accumulated state is flushed exactly once (calling
  `MetricProcessor.flush`, see [`processor-spi.md`](processor-spi.md))
  before the process exits, regardless of its emission mode's threshold.
  This is the "explicit flush" trigger.
- **Consumer rebalance:** a partition being revoked triggers a flush of that
  partition's state entries *if and only if* the rebalance protocol grants a
  revocation callback before reassignment (true for cooperative rebalancing
  with `onPartitionsRevoked`); otherwise state is preserved via the
  changelog and resumed by whichever instance is assigned the partition next
  (see [`state-management.md#rebalance-behaviour`](state-management.md)) —
  emission thresholds are not reset by a rebalance that doesn't flush.
- **Retry after emission failure:** if the downstream produce
  (`RouteResolver` + Kafka send, see
  [`processor-spi.md`](processor-spi.md)) fails, the state entry is **not**
  reset — emission is retried (bounded retries with backoff, see
  [`reliability.md#retriable-failures`](reliability.md)) against the same
  accumulated state, so a transient send failure does not silently drop a
  batch. A non-retriable failure routes the metric event to a dead-letter
  path (see [`reliability.md`](reliability.md)) and the state entry is then
  reset to avoid an unbounded retry loop blocking subsequent processing.
- **Event time vs. processing time:** count and interval modes use
  processing time (simple, and matches the count/interval requirement
  literally); event-time-window mode uses event time by definition. Mixing
  is not supported in one policy — a processor needing both uses two
  processor instances (one per policy) rather than a hybrid mode.
- **Late events:** for `event-time-window`, an event arriving after
  `windowStart + size + grace` for its window is treated as unmatched for
  emission purposes — it does not reopen a closed window. It is optionally
  routed to a late-events path (see
  [`reliability.md#configuration-errors`](reliability.md) pattern, applied
  here as a configurable choice) rather than silently dropped, so operators
  can see how much late traffic is being discarded (see
  [`observability.md`](observability.md)).
- **Clock behaviour:** processing-time modes use the framework
  `ProcessorContext.clock()`, defaulting to system time in production and an
  injectable test clock in tests — this is required for the timing tests
  described in [`testing-strategy.md`](testing-strategy.md), particularly
  count-or-interval race conditions.

## Alternatives considered

- **Emitting empty/zero metric events on every interval tick** — rejected as
  the default: multiplies output volume by (inactive dimension keys) ×
  (intervals), which dominates output amplification at scale (see
  [`scalability.md#output-amplification`](scalability.md)); left as a
  per-route opt-in for cases that need liveness signals.
- **Global (cross-key) emission scheduling** — rejected: would require
  cross-partition coordination, contradicting the partition-scoped state
  model (see [`state-management.md`](state-management.md)).
- **Resetting state before confirming a successful send** — rejected: risks
  silent data loss on send failure; the design resets only after a
  successful send or a terminal (dead-lettered) failure.

## Trade-offs

Not emitting on empty intervals is a deliberate volume/observability
trade-off; see [`open-questions.md`](open-questions.md) for whether a
separate low-cardinality liveness heartbeat should be added.

## Failure modes

Send failures (retriable and non-retriable) are handled as described above;
see [`reliability.md`](reliability.md) for the general retry/dead-letter
model this composes with.

## Operational considerations

Flush count by trigger (count/interval/window/shutdown/rebalance) and batch
size distribution are required operational metrics; see
[`observability.md`](observability.md).

## Security considerations

Not directly applicable; emission policy configuration values (count,
interval, window size) are validated as bounded positive durations/integers
during configuration load (see [`configuration-model.md`](configuration-model.md))
to prevent pathological values (e.g. a zero or negative interval) from
causing a tight emission loop.

## Unresolved questions

Whether a low-cardinality liveness heartbeat is needed for empty intervals,
and event-time vs. processing-time as the platform default; see
[`open-questions.md`](open-questions.md).
