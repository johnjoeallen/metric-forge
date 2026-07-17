# Vision

## Purpose

Explain why metric-forge exists and what "done" looks like at a high level.

## Scope

Product vision and guiding principles. Not a requirements list (see
[`requirements.md`](requirements.md)) and not an architecture (see
[`architecture.md`](architecture.md)).

## Problem

Metric-generation pipelines over event streams share a recurring shape:
consume events, decide which ones matter, extract grouping values, compute
some aggregate, decide when to publish it, and write it somewhere queryable.
Teams repeatedly rebuild this shape as a one-off, coupled to a single message
schema, a single set of metrics, and a single datastore. Each rebuild
re-solves (or fails to solve) the same hard problems: ordering guarantees,
state recovery after restart, emission-timing races, hot-key skew, and
routing metrics to more than one destination.

The immediate driver is a specialised financial-health metric-generation
service running at roughly 50,000 events/second. That system encodes its
domain (message schema, dimension set, metric definitions) directly into
code. metric-forge generalises the reusable core of that system — matching,
dimension extraction, processing, stateful aggregation, emission, and
routing — into configuration, while keeping the domain-specific pieces (what
a "successful payment" is, which fields matter) entirely in configuration
and pluggable processors.

## Goals

- Make adding a new metric a configuration change, not a code change, for
  the common cases (counts, sums, rates, simple derived dimensions).
- Make adding a genuinely new computation a small, isolated processor plugin
  that does not touch matching, routing, or persistence code.
- Support horizontal scaling meaningfully beyond the ~50,000 events/second
  baseline (see [`scalability.md`](scalability.md) for what "support" means
  and its assumptions).
- Decouple business dimensions, Kafka keys, and datastore shard keys as
  distinct concepts that can be independently tuned (see
  [`dimensions-and-keying.md`](dimensions-and-keying.md)).
- Support more than one downstream datastore without coupling processors to
  any of them (see [`datastore-sinks.md`](datastore-sinks.md)).
- Remain honest about what is and is not solved yet; see
  [`open-questions.md`](open-questions.md).

## Non-goals

See the README's [Non-goals](../README.md#non-goals-for-this-design-baseline)
section — this is intentionally not a general stream-processing framework,
not a query/dashboard product, and not a scripting platform.

## Guiding principles

1. **Kafka is the backbone**, not an implementation detail — and by
   business mandate, all component interconnects use Kafka. Partitioning
   and consumer groups provide distribution and decoupling; the design does
   not add a redundant routing service where Kafka already does the job,
   and may not add non-Kafka side channels at all (see
   [ADR-0001](adr/0001-use-kafka-as-distribution-backbone.md) and
   [`requirements.md#constraints`](requirements.md)).
2. **Processing is separate from persistence.** Processors emit logical
   metric events; they never construct datastore writes or Kafka producer
   records directly (see
   [ADR-0003](adr/0003-separate-processing-from-persistence.md)).
3. **Configuration is sandboxed, not a scripting language.** Matchers and
   extraction expressions are constrained and validated; there is no path
   from configuration to arbitrary code execution (see
   [`security.md`](security.md)).
4. **Dimensions, keys, and partitions are related but distinct.** Conflating
   them is a common source of bugs in bespoke pipelines; metric-forge keeps
   them as separate, explicitly-mapped concepts (see
   [`dimensions-and-keying.md`](dimensions-and-keying.md)).
5. **Scalability claims are qualified, not asserted.** Every throughput or
   latency statement documents the assumptions it depends on (see
   [`scalability.md`](scalability.md)).
6. **No premature abstraction.** Each delivery phase ships only what it
   needs; speculative generality for a later phase's imagined requirements
   is deferred until that phase makes them concrete (see
   [`delivery-roadmap.md`](delivery-roadmap.md)).

## Unresolved questions

See [`open-questions.md`](open-questions.md) for the full list; the ones
most relevant to vision-level scope are the target maximum dimension
cardinality and the eventual query-layer architecture.
