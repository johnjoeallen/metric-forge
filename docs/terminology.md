# Terminology

## Purpose

Establish a single, consistent vocabulary used across every document and,
eventually, every configuration file and API in this platform. When a term
here conflicts with common usage in a specific technology (e.g. Kafka's own
"key" or "partition"), the disambiguation below wins for this project's
documentation.

## Scope

Definitions only. Design rationale for why concepts are kept separate lives
in [`dimensions-and-keying.md`](dimensions-and-keying.md) and
[`architecture.md`](architecture.md).

## Core terms

| Term | Definition |
|---|---|
| **Event** | An incoming message consumed from an input Kafka topic. |
| **Dimension** | One or more extracted or derived values used to group, aggregate, correlate, route, or partition events. A named, reusable configuration element. |
| **Dimension key** | The canonical, deterministic encoding of a dimension's (or composite dimensions') resolved values for one event. See [`dimensions-and-keying.md`](dimensions-and-keying.md#canonical-encoding). |
| **Matcher** | Configuration that deterministically decides whether a processor instance applies to a given event. |
| **Processor** | A pluggable metric-generation component (e.g. `counter`, `sum`, `percentile`). |
| **Processor instance** | A configured use of a processor: a matcher, one or more dimensions, an emission policy, and one or more routes, all bound together under a name. |
| **Metric event** | The output produced by a processor instance when its emission policy fires. |
| **Emission policy** | Rules defining when a processor instance's accumulated state is emitted as metric event(s). |
| **Route** | Configuration defining the Kafka destination topic, key, partitioning strategy, serializer, and headers for emitted metric events. |
| **Sink** | A downstream consumer or datastore writer that reads metric events from a Kafka topic and persists or forwards them. |
| **Rollup** | A derived aggregate computed over a larger time period and/or a wider (reduced-cardinality or global) set of dimensions than the metric event(s) it is derived from. |

## Explicitly distinct concepts

These are commonly conflated in bespoke pipelines. metric-forge treats them
as separate, independently configurable concepts, related by explicit
mappings rather than assumed to be identical. Full rationale in
[`dimensions-and-keying.md`](dimensions-and-keying.md).

| Concept | What it controls | Example |
|---|---|---|
| Business dimension | What the metric is grouped by, semantically | `organisation-product` |
| Processor state key | How a processor instance's in-memory/persisted state is keyed | `(processor-instance-id, dimension-key, partition)` |
| Kafka message key (input) | Input event ordering/partitioning, set by producers | a stable identifier chosen upstream |
| Kafka message key (output) | Output metric event partitioning, set by a route | usually the dimension key, but configurable |
| Kafka partition selection | Which broker partition a message lands on | derived from the message key by default, hash- or fixed-partition otherwise |
| Datastore shard key | How a sink's datastore distributes documents/rows | e.g. a MongoDB shard key, which may combine dimension key and time window |

## Avoided terms

The generic architecture avoids **FI, financial institution, customer,
tenant, account, and principal** except inside clearly labelled
domain-specific examples (e.g. a callout box titled "Example: financial-health
deployment"). If you find one of these terms in a generic (non-labelled)
section of the docs, that's a terminology bug.

## Example: financial-health deployment

> The following is a labelled example of how generic terms map onto the
> initial deployment domain. It is illustrative only and does not belong in
> the generic architecture.
>
> - Dimension `organisation-product` might, in this deployment, represent an
>   account holder plus a product type.
> - A matcher named `successful-payment` might match events where
>   `eventType = PAYMENT_COMPLETED` and `status = SUCCESS`.
> - A rollup might aggregate `organisation-product` metrics up to a
>   `region` or `global` dimension for a health dashboard.

## Related documents

- [`dimensions-and-keying.md`](dimensions-and-keying.md) — deep dive on the key concepts table above
- [`architecture.md`](architecture.md) — how these concepts compose into the system
- [`configuration-model.md`](configuration-model.md) — how these terms map onto configuration keys
