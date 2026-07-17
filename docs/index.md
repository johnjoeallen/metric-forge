# metric-forge documentation

This is the documentation index for metric-forge, a domain-agnostic
high-throughput metrics processing platform. Start with
[`vision.md`](vision.md) for why this exists, then
[`terminology.md`](terminology.md) for the vocabulary every other document
assumes.

## Reading order

1. [`vision.md`](vision.md) — problem statement and goals
2. [`terminology.md`](terminology.md) — canonical vocabulary
3. [`requirements.md`](requirements.md) — functional and non-functional requirements
4. [`architecture.md`](architecture.md) — system design overview
5. [`event-flow.md`](event-flow.md) — step-by-step walkthrough of one event
6. [`configuration-model.md`](configuration-model.md) — configuration schema and lifecycle
7. [`processor-spi.md`](processor-spi.md) — the pluggable processor interface
8. [`dimensions-and-keying.md`](dimensions-and-keying.md) — dimensions vs. keys
9. [`state-management.md`](state-management.md) — stateful processing
10. [`emission-policies.md`](emission-policies.md) — batching and flush semantics
11. [`routing-and-partitioning.md`](routing-and-partitioning.md) — output routing
12. [`distributed-aggregation.md`](distributed-aggregation.md) — rollups without bottlenecks
13. [`datastore-sinks.md`](datastore-sinks.md) and [`mongodb-design.md`](mongodb-design.md) — persistence
14. [`reliability.md`](reliability.md) — failure handling
15. [`scalability.md`](scalability.md) — throughput and scaling
16. [`observability.md`](observability.md) — metrics, logs, traces
17. [`security.md`](security.md) — threat model and mitigations
18. [`testing-strategy.md`](testing-strategy.md) — how this gets verified
19. [`delivery-roadmap.md`](delivery-roadmap.md) — phased plan
20. [`open-questions.md`](open-questions.md) — unresolved decisions
21. [`adr/README.md`](adr/README.md) — architecture decision records

## Document structure

Every design document in this directory follows the same shape:

- **Purpose** — why the document exists
- **Scope** — what it covers and, explicitly, what it doesn't
- **Requirements** — what the design must satisfy
- **Proposed design** — the design itself
- **Alternatives considered** — what else was evaluated
- **Trade-offs** — what was given up
- **Failure modes** — what breaks and how it's detected/handled
- **Operational considerations** — running it in production
- **Security considerations** — where relevant
- **Unresolved questions** — links into [`open-questions.md`](open-questions.md)

Documents link to each other rather than duplicating content. If you find
the same explanation copy-pasted in two places, that's a bug — file an issue
or fix it.
