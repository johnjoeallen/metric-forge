# ADR-0001 — Use Kafka as the distribution backbone

**Status:** Accepted

## Context

The platform must fan metric events out to multiple independent consumers
(sinks, rollup aggregators), preserve per-key ordering where required, and
scale horizontally. The predecessor system and its event producers already
run on Kafka at ~50,000 events/second. A common design in bespoke pipelines
is a central router/dispatch service that receives processed metrics and
forwards them to registered destinations.

## Decision

Kafka topics, keys, partitions, and consumer groups are the platform's
distribution mechanism. Emitted metric events are produced to configured
output topics ([`../routing-and-partitioning.md`](../routing-and-partitioning.md));
every downstream capability — a new sink, a rollup stage, an ad hoc
consumer — is a new consumer group on an existing topic. No router,
dispatcher, or fan-out service is built.

## Consequences

- Adding a downstream consumer requires no change to the processing engine.
- Per-key ordering and load-balanced consumption come from Kafka semantics
  rather than bespoke code.
- The platform inherits Kafka's operational surface (partition counts,
  rebalancing, retention) as a first-class design concern — see
  [`../scalability.md`](../scalability.md).
- Anything Kafka cannot express directly (e.g. single global aggregation
  point) must be solved with Kafka-native patterns — see
  [`../distributed-aggregation.md`](../distributed-aggregation.md) — rather
  than a side channel.
