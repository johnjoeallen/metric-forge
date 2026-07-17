# Contributing

metric-forge is currently in its **design baseline** phase (see
[`docs/delivery-roadmap.md`](docs/delivery-roadmap.md)). Most contributions at
this stage are to documentation and configuration schemas rather than to
production code.

## Ground rules

- Keep the architecture domain-neutral. Do not introduce concepts specific to
  any single deployment (see [`docs/terminology.md`](docs/terminology.md)).
- Prefer editing an existing design document over creating a new one. If a new
  document is genuinely needed, link it from [`docs/index.md`](docs/index.md).
- Record significant, hard-to-reverse design decisions as an
  [ADR](docs/adr/README.md).
- Keep examples in `examples/` valid YAML/JSON and consistent with
  `schemas/platform-config.schema.json`.
- Open questions belong in [`docs/open-questions.md`](docs/open-questions.md),
  not buried in prose — link to them rather than re-litigating them in every
  document that touches the same ambiguity.

## Proposing a change

1. Open an issue or discussion describing the problem before proposing a
   design change to an existing ADR.
2. For new design documents, follow the structure described in
   [`docs/index.md`](docs/index.md) (purpose, scope, requirements, proposed
   design, alternatives considered, trade-offs, failure modes, operational
   considerations, security considerations, unresolved questions).
3. Once implementation begins (Phase 1 onward), all code changes require
   passing tests (`mvn test`) and, for matching/routing/emission logic,
   mutation-tested coverage as described in
   [`docs/testing-strategy.md`](docs/testing-strategy.md).

## Code of conduct

Be direct, be kind, assume good faith. Disagreements about architecture
should be resolved with written trade-off analysis, not authority.
