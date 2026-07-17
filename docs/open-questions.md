# Open questions

## Purpose

Track unresolved design decisions in one place. Every "see
[`open-questions.md`](open-questions.md)" reference elsewhere in the docs
points at an entry here. Each entry states the question, why it is open, the
options on the table, and where a decision will land (usually an ADR).

## Scope

Unresolved decisions only. Decisions already made are recorded in
[`adr/`](adr/README.md); requirements are in
[`requirements.md`](requirements.md).

## Questions

### OQ-1 — Maximum supported dimension cardinality

**Raised by:** [`dimensions-and-keying.md`](dimensions-and-keying.md),
[`scalability.md`](scalability.md), [`vision.md`](vision.md)

What is the target maximum number of distinct dimension key values per
processor instance (10⁴? 10⁶? 10⁸?)? The answer drives state-store sizing,
the per-processor-instance state-entry cap default
([`security.md#unbounded-cardinality`](security.md)), and whether the
verbose escaped-string canonical encoding remains acceptable.
**Decision path:** answered empirically during Phase 4 benchmarking
([`delivery-roadmap.md`](delivery-roadmap.md)); interim cap set
conservatively in configuration.

### OQ-2 — Kafka Streams vs. custom Spring Kafka consumer model

**Raised by:** [`architecture.md`](architecture.md),
[`state-management.md`](state-management.md)

Kafka Streams gives changelog-backed state stores, standby replicas, and
windowing for free, but constrains the threading/processing model; a custom
Spring Kafka consumer gives full control but re-implements state recovery.
**Decision path:** [ADR-0006](adr/0006-initial-stream-processing-model.md)
records the evaluation criteria; decide before Phase 1 implementation
starts.

### OQ-3 — Hot configuration reload

**Raised by:** [`configuration-model.md#lifecycle`](configuration-model.md)

Phase 1 baseline is restart-to-apply. Hot reload requires defined
state-migration semantics when a dimension's fields or a processor's type
changes mid-flight. **Decision path:** revisit after Phase 2, once breaking
change detection ([`reliability.md#incompatible-configuration-changes`](reliability.md))
is implemented and its false-positive rate is known.

### OQ-4 — Canonical encoding stability across configuration changes

**Raised by:** [`configuration-model.md`](configuration-model.md),
[`dimensions-and-keying.md`](dimensions-and-keying.md)

Field order in the canonical encoding follows declaration order, so
reordering fields in a dimension definition silently changes every encoded
key (state keys, output keys, idempotency keys). Should reordering be
treated as a breaking change requiring `confirmBreakingChange`, or should
the encoding pin an explicit per-field `order` attribute? **Decision path:**
resolve during Phase 2 composite-dimension implementation; leaning toward
"reordering is a breaking change".

### OQ-5 — Event-time vs. processing-time as the platform default

**Raised by:** [`event-flow.md`](event-flow.md),
[`emission-policies.md`](emission-policies.md)

Count/interval modes use processing time; `event-time-window` uses event
time. Which should new configurations be steered toward as the default
recommendation, and does the platform need watermark semantics beyond the
per-window `grace` bound? **Decision path:** decide after Phase 1 exposes
real emission-latency data; watermarks deliberately out of scope until a
concrete need appears.

### OQ-6 — Cross-partition ordering when producer keys don't align with dimension keys

**Raised by:** [`state-management.md#ordering`](state-management.md)

If an upstream producer's Kafka key does not determine the dimension key,
events for one dimension key may span partitions and lose relative order.
Options: document as a stated limitation (current position), require
key-alignment as a deployment precondition for order-sensitive processors
(`state-duration`, `transition-count`), or add an explicit re-keying
pre-stage. **Decision path:** decide before `state-duration` /
`transition-count` ship in Phase 2 — those two processors are
order-sensitive; the aggregation processors are not.

### OQ-7 — Exactly-once semantics for the internal metric-topic hop

**Raised by:** [`state-management.md`](state-management.md),
[`reliability.md`](reliability.md)

At-least-once plus sink-side idempotency is the baseline. Kafka
transactions (EOS) would remove duplicate partials on the
processing-engine → metric-topic hop — most valuable for rollup inputs,
where duplicate partials are not idempotent to re-apply
([`distributed-aggregation.md#failure-modes`](distributed-aggregation.md)).
**Decision path:** tied to [ADR-0006](adr/0006-initial-stream-processing-model.md)
(Kafka Streams makes EOS a configuration flag; a custom consumer makes it a
significant build); evaluate in Phase 3 when rollups make the cost of
duplicates concrete.

### OQ-8 — Replay determinism for non-windowed emission modes

**Raised by:** [`reliability.md#replay`](reliability.md),
[`emission-policies.md`](emission-policies.md)

Count/interval batch boundaries depend on arrival timing, so replaying the
same input produces *different* metric-event boundaries (and therefore
different idempotency keys) — replay is only re-upsert-idempotent for
`event-time-window` emissions. Options: document the limitation (current
position), restrict replay-supported configurations to event-time windows,
or make replayed sinks truncate-and-rewrite a time range instead of
upserting. **Decision path:** decide when replay tooling is built
(Phase 2).

### OQ-9 — Liveness signal for empty intervals

**Raised by:** [`emission-policies.md`](emission-policies.md)

Not emitting on empty intervals means consumers can't distinguish "zero
activity" from "pipeline stalled". Is a separate low-cardinality heartbeat
(per processor instance, not per dimension key) worth adding?
**Decision path:** Phase 2; the operational metrics in
[`observability.md`](observability.md) may prove sufficient.

### OQ-10 — Whether `fixed-partition` routing should exist at all

**Raised by:** [`routing-and-partitioning.md`](routing-and-partitioning.md)

`fixed-partition` is validated, flagged, and requires a `reason`, but its
legitimate use cases are narrow. Remove it entirely, or keep it gated?
**Decision path:** keep gated through Phase 2; remove if no configuration
has used it by Phase 4.

### OQ-11 — Rollup stages supported out of the box

**Raised by:** [`distributed-aggregation.md`](distributed-aggregation.md)

Should the platform provide first-class multi-stage rollup configuration
(declare a hierarchy once, stages generated), or is each stage configured
manually as an ordinary processor instance? **Decision path:** Phase 3;
start manual, promote to first-class if hierarchies deeper than two stages
appear in practice.

### OQ-12 — Global-aggregation limits at very high key counts

**Raised by:** [`distributed-aggregation.md`](distributed-aggregation.md)

At what organisation/key count does the final global stage's fan-in become
a bottleneck despite staging, and does the answer require the
time-bucket-modulo-N sharding described in
[`distributed-aggregation.md#partition-count-for-the-final-global-stage`](distributed-aggregation.md)?
**Decision path:** Phase 4 benchmarking.

### OQ-13 — MongoDB storage model: time-series collection vs. dedup-capable regular collection

**Raised by:** [`mongodb-design.md`](mongodb-design.md)

MongoDB time-series collections do not support the `_id`-as-idempotency-key
upsert dedup the reliability model depends on (updates/upserts and custom
unique indexes are restricted in time-series collections). Phase 1 uses a
regular sharded collection with `_id` = idempotency key; whether to move to
a time-series collection later depends on either accepting query-time dedup
or getting exactly-once on the sink's input (OQ-7).
**Decision path:** revisit in Phase 4 with storage-size and query-latency
data from the regular-collection baseline.

### OQ-14 — Retention periods per collection class

**Raised by:** [`mongodb-design.md#ttl--retention`](mongodb-design.md),
[`reliability.md`](reliability.md)

Raw dimension-level vs. rollup retention (e.g. 30 days vs. 400 days) and
Kafka topic retention for replayability are deployment policy without
platform defaults yet. **Decision path:** set defaults with the first
production deployment; keep per-collection/per-topic overrides.

### OQ-15 — Multi-region / multi-datacenter disaster recovery

**Raised by:** [`requirements.md`](requirements.md),
[`reliability.md#disaster-recovery`](reliability.md)

Out of scope for the baseline. Single-region recovery relies on Kafka
retention + changelog + versioned configuration. **Decision path:** its own
design document when a deployment requires it; expected to build on
cluster-linking/MirrorMaker rather than platform-level replication.

### OQ-16 — Constraints on multi-metric emission per processor instance

**Raised by:** [`processor-spi.md`](processor-spi.md)

`MetricEmitter.emit` is unconstrained per flush. Should the framework bound
emissions per flush (protecting against runaway amplification) or leave it
to the output-amplification operational metric to catch?
**Decision path:** Phase 2, when non-trivial processors exist; leaning
toward a configurable per-flush cap with a generous default.

### OQ-17 — Cross-processor-instance shared state

**Raised by:** [`processor-spi.md`](processor-spi.md)

Some derived metrics want to read another instance's state (e.g. a ratio of
two counters). Sharing state breaks the partition-scoped isolation model,
and any shared-store mechanism is additionally prohibited by the Kafka-only
interconnect mandate ([ADR-0001](adr/0001-use-kafka-as-distribution-backbone.md))
— so the mechanism is settled: compose via topics (a downstream processor
consuming both metric streams). **Open remainder:** whether the platform
should offer first-class configuration for such derived-metric composition
or leave it to manual processor-instance wiring; confirm with a real
Phase 2/3 use case.

### OQ-18 — Plugin isolation strength

**Raised by:** [`security.md#processor-plugins`](security.md),
[`delivery-roadmap.md`](delivery-roadmap.md)

Plugins run unsandboxed in-process. Before plugins from outside the core
team are supported, is a stronger boundary (separate process, restricted
classloader) required? **Decision path:** gate on who authors plugins: core
team only → current model stands; external authors → dedicated design
before Phase 2's plugin SPI is opened up.

### OQ-19 — Matcher-level rate limiting: default or opt-in

**Raised by:** [`security.md#denial-of-service-through-hot-keys`](security.md)

Max-matches-per-key-per-interval defends against adversarial hot keys but
risks silently discarding legitimate bursts if on by default.
**Decision path:** ship opt-in in Phase 2; revisit the default after
observing false-positive behaviour.

### OQ-20 — Hot-key investigation tooling

**Raised by:** [`observability.md`](observability.md)

Are bounded top-N metrics plus log correlation enough to investigate a
specific hot dimension key, or is a dedicated sampling/inspection tool
needed? **Decision path:** operational experience in Phase 4; no
speculative build.

### OQ-21 — State TTL defaults for non-windowed processors

**Raised by:** [`state-management.md#state-expiry-and-cleanup`](state-management.md)

Non-windowed long-lived processors require an inactivity TTL before Phase 2
ships them. What default, and is exceeding the state-entry cap
([`security.md#unbounded-cardinality`](security.md)) alert-only or
reject-new-keys? **Decision path:** Phase 2, alongside the first
non-windowed processor.

### OQ-22 — Datastore shard-key ownership

**Raised by:** [`datastore-sinks.md`](datastore-sinks.md),
[`mongodb-design.md`](mongodb-design.md)

Is shard-key design a platform default (with documented overrides) or a
required per-deployment decision? **Decision path:** Phase 1 ships the
documented default; promote to "required decision" only if a deployment's
key distribution invalidates it.

### OQ-23 — Query-layer architecture

**Raised by:** [`vision.md`](vision.md),
[`datastore-sinks.md#query-layer`](datastore-sinks.md)

The merging query service (dimension stores + aggregate stores in one view)
is deliberately undesigned. **Decision path:** own design effort after
Phase 3, informed by real dashboard query patterns.

### OQ-24 — Mutation-testing targets and soak-test CI placement

**Raised by:** [`testing-strategy.md`](testing-strategy.md)

Which mutation-coverage thresholds gate merges for matcher/routing/emission
code, and which CI stage runs soak tests? **Decision path:** set when the
first mutation-testing run produces a baseline (Phase 1/2 boundary).

## Process

When a question is resolved, record the decision as an ADR in
[`adr/`](adr/README.md), replace the entry here with a one-line pointer to
that ADR, and update the documents that referenced the question.
