# Processor SPI

## Purpose

Define the pluggable interface metric processors implement, and the initial
built-in processor catalogue.

## Scope

The processor-facing contract only. State storage mechanics are in
[`state-management.md`](state-management.md); emission timing is in
[`emission-policies.md`](emission-policies.md); output delivery is in
[`routing-and-partitioning.md`](routing-and-partitioning.md).

## Requirements

See [`requirements.md#processor-model`](requirements.md). Processors must be
pluggable, receive validated configuration and extracted values, never
construct Kafka producer records directly, and be addable as modules without
touching core matching/routing code.

## Proposed design

### Interface sketch

```java
package dev.metricforge.processor;

public interface MetricProcessor {

    /** Called once per processor instance at startup with validated config. */
    void initialize(ProcessorConfig config, ProcessorContext context);

    /** Called for each event that matched this processor instance's matcher. */
    void process(MatchedEvent event, DimensionSet dimensions, ProcessorState state,
                 MetricEmitter emitter);

    /** Called by the emission policy when a flush is triggered for a given key. */
    void flush(FlushContext flushContext, ProcessorState state, MetricEmitter emitter);
}
```

```java
public record MatchedEvent(
        String sourceTopic,
        int sourcePartition,
        long sourceOffset,
        Instant eventTime,
        Instant processingTime,
        Map<String, Object> extractedFields,
        Object rawPayload) {}

public record DimensionSet(String dimensionName, String canonicalKey,
                            Map<String, String> components) {}

/**
 * Everything a processor needs to build MetricEvents at flush time that is
 * not part of its accumulated state: which state entry is being flushed,
 * its window bounds, and why the flush fired.
 */
public record FlushContext(
        DimensionSet dimensions,
        int sourcePartition,
        Instant windowStart,
        Instant windowEnd,
        FlushTrigger trigger) {}

public enum FlushTrigger { COUNT, INTERVAL, WINDOW, SHUTDOWN, REBALANCE }

public interface ProcessorState {
    <T> Optional<T> get(String field, Class<T> type);
    void put(String field, Object value);
    void merge(String field, Object value, BinaryOperator<Object> combiner);
    void clear();
}

public interface ProcessorContext {
    String processorInstanceName();
    String processorVersion();
    Clock clock();
    MeterRegistry metrics();
}

public interface MetricEmitter {
    void emit(MetricEvent event);
}

public record MetricEvent(
        String processorInstanceName,
        String processorVersion,
        String metricName,
        DimensionSet dimensions,
        int sourcePartition,
        Instant windowStart,
        Instant windowEnd,
        Map<String, Object> values,
        String idempotencyKey) {}

public interface EmissionPolicy {
    boolean shouldEmit(ProcessorState state, ProcessorContext context);
    void onEmitted(ProcessorState state, ProcessorContext context);
}

public interface RouteResolver {
    ResolvedRoute resolve(MetricEvent event, RouteConfig config);
}

public record ResolvedRoute(String topic, String key, Integer partition,
                             Map<String, String> headers) {}
```

`ProcessorConfig` is the processor-specific configuration fragment
(deserialised and schema-validated by the framework before `initialize` is
called — see [`configuration-model.md`](configuration-model.md)).
Processors never see raw, unvalidated configuration.

### Emission is framework-owned

`process` and `flush` only ever call `MetricEmitter.emit`; they never touch
a Kafka `Producer` or construct a `ProducerRecord`. The framework — not the
processor — resolves the `MetricEvent` to a `ResolvedRoute` via the
configured `RouteResolver` and performs the actual send (see
[`routing-and-partitioning.md`](routing-and-partitioning.md)). This keeps
processors testable without a Kafka dependency and keeps routing/sanitisation
logic in one place (see [`security.md`](security.md)).

### Idempotency key derivation

The framework — not the processor — derives `idempotencyKey`
deterministically from
`(processorInstanceName, dimensionKey, sourcePartition, windowStart)`.
`sourcePartition` is a required component: state is partition-scoped
([`state-management.md#scoping`](state-management.md)), so the same
dimension key on two input partitions legitimately produces two partials
for the same window — a key without the partition component would make
downstream dedup collapse those partials into one, silently losing data
(see [`mongodb-design.md#idempotency-key`](mongodb-design.md) and
[ADR-0004](adr/0004-at-least-once-with-idempotent-sinks.md)).

### Initial processor catalogue

| Processor | `type` | State | Notes |
|---|---|---|---|
| Count | `counter` | running count | simplest case |
| Sum | `sum` | running total | requires numeric field |
| Minimum | `min` | running min | |
| Maximum | `max` | running max | |
| Average | `average` | sum + count | emits sum/count/average |
| Rate | `rate` | count + window bounds | events per unit time over the emission window |
| Histogram | `histogram` | bucketed counts | fixed or configured bucket boundaries |
| Percentile approximation | `percentile` | t-digest or similar sketch | approximate, not exact, by design — see trade-offs |
| State duration | `state-duration` | last-seen state + timestamp | measures time spent in a derived state per dimension key |
| Transition count | `transition-count` | last-seen state | counts state-to-state transitions |
| Distinct count | `distinct-count` | HyperLogLog or similar sketch | approximate cardinality, bounded memory |
| Custom | (plugin-defined) | processor-defined | see below |

### Custom processors as plugins

Custom processors implement `MetricProcessor` and are registered via Java's
`ServiceLoader` SPI (a `META-INF/services` entry) or an equivalent Spring
Boot auto-registration mechanism, packaged as a separate module/JAR. Adding
one requires no change to the matching, extraction, emission, or routing
engine — only a new `type` becomes available for `processors.*.type` in
configuration. See [`security.md#processor-plugins`](security.md) for the
trust boundary this implies.

### One processor instance, multiple metrics

A single processor instance may emit more than one `MetricEvent` per flush
(e.g. `average` emitting `sum`, `count`, and `average` as related metric
events, or a single `process()` call emitting to multiple metric names). The
SPI does not restrict `MetricEmitter.emit` call count; this is called out
explicitly as an open question for whether it should be constrained (see
[`open-questions.md`](open-questions.md)).

## Alternatives considered

- **Annotation-based processor definition** (like a servlet/controller
  model) — rejected for the initial version as unnecessary indirection over
  a plain interface; revisit if boilerplate becomes a problem.
- **Processors writing directly to Kafka** — rejected: violates
  separation-of-concerns (see
  [ADR-0003](adr/0003-separate-processing-from-persistence.md)), makes
  testing require a Kafka broker, and removes the framework's ability to
  validate/sanitise routing.
- **Script-based custom processors** (e.g. embedded scripting engine) —
  rejected in favor of compiled JVM plugins; see
  [`security.md`](security.md) for why arbitrary scripting is out of scope.

## Trade-offs

Approximate processors (percentile, distinct-count) trade exactness for
bounded memory — required at target scale (see
[`scalability.md`](scalability.md)) but must be clearly labelled as
approximate in emitted metric event metadata so downstream consumers don't
assume exactness.

## Failure modes

Processor exceptions during `process`/`flush` are caught by the framework,
not allowed to crash the consumer thread; see
[`reliability.md#processor-exceptions`](reliability.md).

## Operational considerations

Processor invocation rate, latency, and state size/memory are required
operational metrics per processor instance; see
[`observability.md`](observability.md).

## Security considerations

Plugin JARs are a distinct trust boundary from configuration; see
[`security.md#processor-plugins`](security.md).

## Unresolved questions

Whether one processor instance emitting multiple metric names/types should
be formally constrained, and whether processors may share intermediate
state across processor instances; see [`open-questions.md`](open-questions.md).
