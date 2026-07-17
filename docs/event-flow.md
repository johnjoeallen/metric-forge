# Event flow

## Purpose

Walk through the lifecycle of a single event end to end, tying together the
components described in [`architecture.md`](architecture.md).

## Scope

Sequential narrative of one event's journey plus the numbered flow it
implements. Component design detail lives in the linked documents.

## Requirements

Must cover every step from producer to dashboard, matching the numbered flow
in [`architecture.md`](architecture.md) and [`requirements.md`](requirements.md).

## Proposed design

1. **Produce.** One or more producers publish an event to an input Kafka
   topic, keyed for stable ordering where required.
2. **Partition.** Kafka places the event on a partition determined by its
   producer-assigned key (see
   [`dimensions-and-keying.md#kafka-message-key-input`](dimensions-and-keying.md)).
3. **Match.** The matching layer evaluates configured matchers against the
   event ([`configuration-model.md#matchers`](configuration-model.md#matchers)).
   Zero, one, or multiple processor instances may match.
4. **Extract dimensions.** For each matching processor instance, its
   configured dimension(s) are extracted and encoded into a canonical
   dimension key ([`dimensions-and-keying.md`](dimensions-and-keying.md)).
5. **Process.** Each matched processor instance updates its state, scoped by
   processor instance, dimension key, partition, and/or window
   ([`state-management.md`](state-management.md);
   [`processor-spi.md`](processor-spi.md)).
6. **Evaluate emission policy.** After each update, the processor instance's
   emission policy is checked: count threshold, interval elapsed,
   count-or-interval, window boundary, or explicit flush/shutdown
   ([`emission-policies.md`](emission-policies.md)).
7. **Emit.** On trigger, the processor instance emits one or more metric
   events through the framework-owned emitter — never a direct Kafka
   producer call ([`processor-spi.md#metricemitter`](processor-spi.md)).
8. **Route.** Each metric event is routed per its processor instance's
   configured route(s): destination topic, key, partitioning strategy
   ([`routing-and-partitioning.md`](routing-and-partitioning.md)).
9. **Publish.** The metric event is produced to the destination metric
   topic.
10. **Consume for persistence.** Dimension sink consumers read the metric
    topic and write to configured datastores
    ([`datastore-sinks.md`](datastore-sinks.md)).
11. **Consume for rollup (optional).** Rollup aggregators independently
    consume the same metric topic (or a partial-aggregate topic), repartition
    by a reduced or global dimension key, and combine partial results into
    rollups ([`distributed-aggregation.md`](distributed-aggregation.md)).
12. **Publish rollups.** Rollups are emitted as metric events to a dedicated
    aggregate metric topic, through the same route/emit mechanism.
13. **Persist rollups.** Aggregate sink consumers write rollups to
    (possibly separate) aggregate-oriented stores.
14. **Query.** Dashboards query dimension-specific stores, pre-aggregated
    stores, or a query service that merges both
    ([`datastore-sinks.md`](datastore-sinks.md)).

### Worked example

> Example (financial-health deployment, illustrative only): a
> `PAYMENT_COMPLETED` / `SUCCESS` event on topic `payments.events` matches
> processor instance `payment-count`, which extracts dimension
> `organisation-product` (composite: `organisationId` + `product.type`),
> increments a counter keyed by `(payment-count, organisation-product-key,
> partition)`, and — once 1000 matching events have accumulated or 10 seconds
> have elapsed, whichever comes first — emits a metric event to topic
> `metrics.organisation`, keyed by the dimension key. A rollup aggregator
> separately consumes `metrics.organisation`, repartitions by
> `organisationId` alone, sums partials, and emits to
> `metrics.organisation.rollup` every 60 seconds.

## Alternatives considered

See [`architecture.md#alternatives-considered`](architecture.md) — the
step-by-step flow here assumes the topic-mediated, Kafka-backbone design
chosen there.

## Trade-offs

Each hop (input topic → processing → metric topic → sink; metric topic →
rollup → aggregate topic → sink) is a Kafka produce/consume boundary, adding
latency in exchange for independent scaling, replay, and multiple consumers
per topic. See [`scalability.md`](scalability.md) for the latency budget
this implies.

## Failure modes

- Steps 3–4 (match/extract): see
  [`reliability.md#malformed-events`](reliability.md) and
  [`reliability.md#unmatched-events`](reliability.md).
- Step 5 (process): see
  [`reliability.md#processor-exceptions`](reliability.md) and
  [`state-management.md#restoration-after-restart`](state-management.md).
- Steps 6–9 (emit/route/publish): see
  [`reliability.md#retriable-failures`](reliability.md) and
  [`emission-policies.md#retry-after-emission-failure`](emission-policies.md).
- Steps 10–13 (sinks/rollups): see
  [`datastore-sinks.md`](datastore-sinks.md) and
  [`distributed-aggregation.md`](distributed-aggregation.md).

## Operational considerations

Every step emits the operational metrics catalogued in
[`observability.md`](observability.md), so a stall or drop can be localised
to a specific step.

## Security considerations

Steps 3–4 are the primary untrusted-configuration surface; see
[`security.md`](security.md).

## Unresolved questions

Event-time vs. processing-time semantics for step 6 window boundaries; see
[`open-questions.md`](open-questions.md).
