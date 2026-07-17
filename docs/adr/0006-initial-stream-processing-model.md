# ADR-0006 — Initial stream-processing model

**Status:** Proposed (decision required before Phase 1 implementation)

## Context

The processing engine needs partition-assigned consumption, per-partition
state with changelog-backed recovery, timer-driven emission
([`../emission-policies.md#interval-evaluation-without-events`](../emission-policies.md)),
and cooperative rebalancing. Two candidate models:

**Kafka Streams** — state stores, changelog topics, standby replicas,
punctuators (which directly provide the timer-driven emission mechanism),
and optional exactly-once come built in; in exchange it imposes its
topology/task model, and dynamic configuration-driven topologies (matchers
and processor instances defined in YAML, not code) fit it awkwardly.

**Custom Spring Kafka consumer** — full control over the
threading/dispatch model, natural fit for configuration-driven dispatch;
in exchange, state persistence, changelog replay, standby recovery, and
timer scheduling must all be built and proven — the hardest parts of the
platform's reliability story.

## Decision criteria

1. Can the configuration-driven matcher/processor-instance model be
   expressed without fighting the framework?
2. Cost of re-implementing changelog-backed state recovery and rebalance
   safety correctly vs. cost of adapting to the Streams task model.
3. Path to exactly-once on the rollup input hop (OQ-7) if it becomes
   required.
4. Testability with the injectable clock required by
   [`../testing-strategy.md`](../testing-strategy.md).

## Current leaning

Kafka Streams, using a single dynamically-constructed topology whose
processors dispatch to configured processor instances — buying state
recovery, punctuators, and standby replicas rather than rebuilding them —
unless a Phase 1 spike shows the dynamic-dispatch fit is unacceptable.

## Consequences (of deciding either way)

Recorded when the decision is made; whichever model is chosen, the state
model in [`../state-management.md`](../state-management.md) and the
emission semantics in [`../emission-policies.md`](../emission-policies.md)
are the contract it must satisfy — they are deliberately written to be
implementable by both candidates.
