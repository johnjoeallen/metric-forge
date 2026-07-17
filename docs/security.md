# Security

## Purpose

Define the threat model for configuration-driven behaviour and the concrete
mitigations required, since most of this platform's attack surface is
"untrusted configuration," not "untrusted network input" in the traditional
sense.

## Scope

Design-level threats and mitigations. Does not cover infrastructure-level
security (network policy, broker ACLs, secret storage backend) beyond
stating requirements on the platform's use of them.

## Requirements

See [`requirements.md#security`](requirements.md) and the Security
requirements section referenced from the original design brief: constrained
expressions, injection prevention, plugin trust boundaries, secrets
handling, log hygiene, and cardinality/DoS limits.

## Proposed design

### Unsafe expressions

Field-path expressions (constrained JSONPath, see
[`configuration-model.md#expression-mechanism`](configuration-model.md)) are
evaluated by a library/mode that supports no scripting extensions, no
function calls to arbitrary code, and no filter expressions that execute
user-supplied logic — path evaluation is pure data addressing.

### Malicious regular expressions (ReDoS)

Matcher `matches` predicates (see
[`configuration-model.md#matchers`](configuration-model.md)) are compiled
and statically checked for catastrophic-backtracking patterns at
configuration-load time (e.g. nested quantifiers), rejected if they exceed a
complexity budget, and executed with a bounded time budget per evaluation as
a runtime backstop.

### Untrusted configuration

Configuration is treated as a deployment artifact, not user input at
runtime — but since it may be authored by many contributors across teams,
it is schema- and semantically-validated (see
[`configuration-model.md#lifecycle`](configuration-model.md)) as if it were
untrusted, rather than trusted implicitly because it's "internal."

### Topic-name injection / header injection

Topic names, output keys, and header values are never built by directly
concatenating extracted field values into strings used as Kafka
identifiers. Static portions come from configuration validated against an
allow-listed identifier pattern at load time; any field-derived portion is
passed through the same canonical, escaping encoding used for dimension
keys (see
[`dimensions-and-keying.md#canonical-encoding`](dimensions-and-keying.md))
before being placed into a topic name, key, or header value. See
[`routing-and-partitioning.md#sanitisation`](routing-and-partitioning.md).

### Oversized messages, excessive nesting, decompression bombs

Deserialisation enforces: a maximum message size (rejecting before full
deserialisation where the deserialiser supports it), a maximum JSON nesting
depth, and — since Kafka messages may be compressed at the broker/topic
level — reliance on Kafka's own compressed-message size limits rather than
uncompressing arbitrarily large payloads in application code. Violations are
routed to the dead-letter path (see
[`reliability.md#malformed-events`](reliability.md)), not silently
truncated.

### Unbounded cardinality / memory exhaustion

The most metrics-specific DoS vector: a dimension whose extracted field(s)
can take unbounded distinct values (e.g. a raw free-text field used as a
dimension by configuration mistake or malicious input) causes unbounded
state-entry growth (see
[`state-management.md#memory-limits-hot-dimensions-skewed-partitions`](state-management.md)).
Mitigations: state expiry/TTL is mandatory for non-windowed processors (see
[`state-management.md#state-expiry-and-cleanup`](state-management.md)), a
configurable per-processor-instance state-entry cap triggers alerting (and
optionally rejection of new keys) when exceeded, and operational metrics
never expose raw per-key cardinality directly (see
[`observability.md`](observability.md)) which would itself become a second
unbounded-cardinality surface.

### Processor plugins

Plugin JARs run with the same JVM privileges as the platform process — they
are **not** sandboxed at the JVM level in this baseline, so a plugin is a
distinct, higher-trust boundary than configuration: plugin code should only
be sourced from reviewed, version-controlled modules built through the same
pipeline as the core platform, never loaded from arbitrary
runtime-configurable locations. This is a documented limitation, not a
solved problem; see [`open-questions.md`](open-questions.md) for whether
stronger isolation (separate process, restricted classloader) is warranted
later.

### Secrets in configuration

Datastore credentials, Kafka SASL credentials, and similar secrets must not
be embedded as literal values in YAML configuration files; configuration
references secrets by name/path resolved from an external secret store or
environment-injected values at startup, kept out of version control and out
of the configuration snapshot that gets logged/audited (see
[`configuration-model.md#lifecycle`](configuration-model.md)).

### Sensitive data in logs

Structured logs (see
[`observability.md#structured-logging`](observability.md)) never include
raw event payloads or full dimension field values at default log level;
only identifiers (topic/partition/offset, dimension key, correlation ID)
and outcome data. Any field configured as "sensitive" (a configuration flag
on message-type field definitions) is redacted even at debug log level.

### Denial-of-service through hot keys

A small number of extremely active dimension keys can starve processing
capacity for a partition even without malicious intent (see
[`scalability.md#hot-key-detection-and-partition-skew`](scalability.md)).
Where hot-key traffic is suspected to be adversarial (e.g. deliberately
crafted events targeting one dimension key), rate-limiting at the matcher
level (a configurable max-matches-per-key-per-interval, dead-lettering the
excess) is available as a mitigation, distinct from the architectural
staged-aggregation mitigation for legitimate hot keys (see
[`distributed-aggregation.md`](distributed-aggregation.md)).

## Alternatives considered

- **Sandboxing plugins in a separate process/JVM** — deferred: significant
  complexity (IPC for every processor call) for the initial baseline; noted
  as an open question rather than solved now.
- **Full JSONPath with scripting extensions** — rejected; see
  [`configuration-model.md#expression-mechanism`](configuration-model.md).
- **Trusting internal configuration without validation** — rejected: the
  cost of validation is low relative to the blast radius of a
  misconfigured or malicious topic-name/header injection.

## Trade-offs

Not sandboxing plugins keeps the plugin model simple and low-latency at the
cost of requiring organisational trust controls (code review, restricted
publishing) instead of a technical boundary.

## Failure modes

Rejected/oversized/malformed input routes to dead-letter (see
[`reliability.md`](reliability.md)); exceeded cardinality caps alert rather
than silently degrade.

## Operational considerations

Dead-letter rate, hot-dimension top-N, and state-entry-cap breaches are all
required or recommended operational signals; see
[`observability.md`](observability.md).

## Security considerations

This document is the security considerations reference for every other
document in this repository.

## Unresolved questions

Plugin isolation strength, and whether matcher-level rate limiting should be
a platform default or opt-in; see [`open-questions.md`](open-questions.md).
