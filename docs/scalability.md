# Scalability

## Purpose

Document what drives throughput and latency, and state explicitly what
scaling this design supports and under what assumptions — without claiming
unqualified linear scalability.

## Scope

Throughput/scaling concerns. Distributed aggregation's specific
hot-partition mitigation is in
[`distributed-aggregation.md`](distributed-aggregation.md).

## Requirements

See [`requirements.md#throughput-and-scalability`](requirements.md): must
support horizontal scaling meaningfully beyond the ~50,000 events/second
baseline, with documented assumptions.

## Proposed design

### Cost model

End-to-end cost per event is approximately:

```
matching cost (× matcher count evaluated)
+ dimension extraction cost (× matched processor instances)
+ processing cost (× matched processor instances, state read/write)
+ emission-policy check cost (× matched processor instances)
+ output amplification (metric events produced per input event, ≤ 1 typically, but > 1 possible if one processor instance emits multiple metric names)
+ producer send cost (batched, amortised)
```

Matching cost dominates when many matchers are configured and most don't
short-circuit early (e.g. topic/message-type checks first, cheap field
checks before regex checks) — matcher predicate ordering is therefore a
configuration-authoring concern, not just a framework one.

### Key scaling levers

| Lever | Effect |
|---|---|
| Kafka partition count (input) | Upper bound on consumer parallelism for a topic; must be set with headroom for target instance count |
| Consumer concurrency | Threads/tasks per instance up to the partition count assigned to that instance |
| Producer batching | Amortises per-record send overhead; increases latency per batch |
| Compression (e.g. lz4/zstd) | Reduces network/broker I/O at CPU cost |
| Asynchronous sends | Decouples emission from send-latency blocking the processing thread |
| Datastore write batching | Reduces per-write overhead at the sink; see [`datastore-sinks.md`](datastore-sinks.md) |
| Backpressure | Bounded internal queues between consume and produce prevent unbounded memory growth under a slow downstream |

### Backpressure and lag monitoring

Consumer lag (input and metric topics) is the primary backpressure signal;
sustained growth indicates processing or downstream (send/sink) capacity is
below input rate. See [`observability.md`](observability.md) for the
required lag metrics. The processing engine does not silently drop events
under backpressure — it slows consumption (standard Kafka consumer
backpressure via poll-loop pacing) rather than shedding load, by default.

### Hot-key detection and partition skew

A small number of dimension keys (or a small number of input Kafka
partitions) receiving disproportionate volume creates localised bottlenecks
even when aggregate capacity is sufficient. Detection: per-partition and
per-dimension-key volume/latency percentiles (see
[`observability.md#hot-dimensions`](observability.md)), not just aggregate
throughput. Mitigation is architectural (staged aggregation, see
[`distributed-aggregation.md`](distributed-aggregation.md)) rather than
purely operational — no amount of instance scaling fixes a single
overloaded partition.

### Scaling limits

Horizontal scaling of the processing engine is bounded by input topic
partition count (cannot usefully run more consumer instances/threads than
partitions) and by any single dimension key's volume (a hot key's state is
owned by one partition, hence one thread — see
[`state-management.md#scoping`](state-management.md)). Both are documented,
addressable limits, not silently absorbed by "add more instances."

### Benchmark methodology

A throughput claim beyond the ~50,000 events/second baseline must specify:
event size and shape, matcher/processor-instance count and complexity,
dimension cardinality and skew, emission policy (interval/count and their
effect on output amplification), partition count, instance count and
sizing, and sink write latency under the benchmark's load — a bare
"N events/second" number without this context is not comparable across
deployments and should not be treated as a platform-wide guarantee.
Benchmark methodology and results are tracked as part of
[`delivery-roadmap.md#phase-4`](delivery-roadmap.md), not asserted here in
advance of running one.

## Alternatives considered

- **Asserting linear scalability** — rejected per explicit requirement; any
  scaling statement here is conditional on partition count, key
  distribution, and downstream capacity, all called out above.
- **Load-shedding under backpressure** (dropping events rather than
  slowing consumption) — rejected as the default: silently dropping metric
  input contradicts the platform's role as a metrics source of truth;
  revisit only as an explicit, opt-in degradation mode if needed.

## Trade-offs

Backpressure-via-slowing (rather than shedding) protects correctness at the
cost of increasing end-to-end latency under sustained overload — acceptable
for a metrics pipeline where late-but-correct beats fast-but-wrong.

## Failure modes

Sustained backpressure that isn't resolved by scaling eventually exhausts
input topic retention before events are consumed — a data-loss risk that
should alert well before retention expiry (see
[`observability.md`](observability.md) lag metrics).

## Operational considerations

Consumer lag, hot-dimension detection, and partition skew are required
operational metrics (see [`observability.md`](observability.md)).

## Security considerations

Not directly applicable; hot-key-induced resource exhaustion overlaps with
[`security.md#denial-of-service-through-hot-keys`](security.md).

## Unresolved questions

Maximum supported dimension cardinality and formal scaling-limit numbers
pending Phase 4 benchmarking; see [`open-questions.md`](open-questions.md).
