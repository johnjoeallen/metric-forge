# Security Policy

metric-forge is a design baseline; no production build is published yet. This
policy describes how security issues are handled going forward and what
security properties the design commits to. See
[`docs/security.md`](docs/security.md) for the full threat model.

## Reporting a vulnerability

Please open a private security advisory on the repository (GitHub Security
Advisories) rather than a public issue. Do not include exploit details in a
public issue or pull request.

## Design-level commitments

These are binding constraints on any implementation, not aspirations:

- Configuration-driven expressions (matchers, dimension extraction, derived
  values) are evaluated in a constrained, sandboxed evaluator. Arbitrary Java,
  Groovy, JavaScript, shell, or command execution from configuration is not
  permitted. See [ADR-0004](docs/adr/0004-configuration-driven-matching.md).
- All configuration-derived values are validated and sanitised before being
  used to construct topic names, Kafka keys, headers, identifiers, paths, or
  queries. See [`docs/security.md`](docs/security.md).
- Processor plugins are treated as a distinct trust boundary from core
  matching/routing configuration; see
  [`docs/security.md`](docs/security.md#processor-plugins).
- Secrets must not be embedded directly in configuration files; see
  [`docs/security.md`](docs/security.md#secrets-in-configuration).

## Supported versions

No versioned releases exist yet. This section will be populated starting at
Phase 1 (see [`docs/delivery-roadmap.md`](docs/delivery-roadmap.md)).
