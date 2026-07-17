# ADR-0003 — Separate processing from persistence

**Status:** Accepted

## Context

Processors could write results directly to datastores (simplest possible
pipeline), or emit logical metric events that independent sink consumers
persist. Direct writes couple processing throughput to datastore write
capacity, and make "same metric stream into two datastores" impossible
without touching processor code.

## Decision

Processors emit logical `MetricEvent`s through a framework-owned
`MetricEmitter` ([`../processor-spi.md`](../processor-spi.md)); they never
construct Kafka producer records or datastore writes. Metric events land on
output topics; persistence is done by independent sink consumer
applications ([`../datastore-sinks.md`](../datastore-sinks.md)), each with
its own consumer group.

## Consequences

- A slow or failed sink backs up its own consumer lag without stalling
  processing or other sinks.
- New datastores are added by deploying a new sink consumer — no processor,
  matching, or routing changes.
- Every metric takes one extra produce/consume hop of latency versus direct
  writes — accepted in [`../architecture.md#trade-offs`](../architecture.md).
- Processors are unit-testable without Kafka or a datastore.
