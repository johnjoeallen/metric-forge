# Observability

## Purpose

Catalogue the operational metrics, logs, traces, and health signals the
platform must expose.

## Scope

Observability surface only — not the alerting/dashboarding policy built on
top of it.

## Requirements

See [`requirements.md#observability`](requirements.md): the listed metrics,
structured logging, tracing, correlation identifiers, health/readiness
checks, and no unbounded-cardinality operational metrics.

## Proposed design

### Operational metrics

| Metric | Type | Cardinality-bounded by |
|---|---|---|
| Consumed event rate | counter/rate | topic, partition |
| Matched event rate | counter/rate | topic, matcher name |
| Unmatched event rate | counter/rate | topic |
| Processor invocation rate | counter/rate | processor instance name |
| Processor latency | histogram | processor instance name |
| State count | gauge | processor instance name |
| State memory | gauge | processor instance name |
| Emitted metric rate | counter/rate | processor instance name, route |
| Output amplification ratio | gauge (emitted / matched) | processor instance name |
| Kafka send latency | histogram | topic |
| Send failures | counter | topic, failure class |
| Consumer lag | gauge | topic, partition, consumer group |
| Rebalance count | counter | consumer group |
| Dead-letter rate | counter/rate | source topic, reason code |
| Flush count by trigger | counter | processor instance name, trigger (count/interval/window/shutdown/rebalance) |
| Batch size distribution | histogram | processor instance name |
| Hot dimensions | top-N gauge (bounded list, not per-key metric) | processor instance name |
| Configuration version | gauge/info metric | (single value) |
| Processor version | info metric | processor instance name |

Every metric's labels are drawn from a **bounded** set (topic names,
processor instance names, route names, consumer group names — all
configuration-defined, finite) — never a raw dimension key value or field
value, which is unbounded and would create metrics-cardinality explosion.
"Hot dimensions" is deliberately a bounded top-N gauge (see
[`security.md#unbounded-cardinality`](security.md)), not a per-dimension-key
metric series.

### Structured logging

Logs are structured (JSON in production), include a correlation identifier
per event (derived from source topic/partition/offset, propagated through
matching → processing → emission → routing) so a single event's path can be
traced across log lines, and never log full raw event payloads at default
log levels (see [`security.md#sensitive-data-in-logs`](security.md)) —
only identifiers, dimension keys, and outcome/error information.

### Tracing

Distributed tracing (OpenTelemetry, see
[Technology assumptions](../README.md#proposed-technology-stack)) spans
cover consume → match → extract → process → emit → route → produce, with
the correlation identifier as a trace attribute, so latency can be
attributed to a specific stage rather than only measured end-to-end.

### Health and readiness

- **Health endpoint** — process is up and able to serve traffic (basic
  liveness).
- **Readiness endpoint** — consumer group is assigned partitions and
  actively consuming (not mid-rebalance-and-stuck, not blocked on a
  circuit-broken dependency); used by orchestration to gate traffic/restart
  decisions.

## Alternatives considered

- **Per-dimension-key metrics** — rejected: unbounded cardinality is a
  direct operational hazard for most metrics backends; top-N/aggregate
  views are used instead (see
  [`security.md#unbounded-cardinality`](security.md)).
- **Logging full event payloads by default** — rejected: both a
  performance cost and a sensitive-data risk; opt-in, explicitly scoped
  debug logging is the escape hatch instead.

## Trade-offs

Bounded-cardinality metrics mean genuinely investigating one specific
dimension key's behaviour requires log/trace correlation rather than a
direct per-key metric query — an accepted cost of avoiding cardinality
explosion.

## Failure modes

Not applicable in the traditional sense; this document defines the signals
used to detect failure modes described elsewhere.

## Operational considerations

This entire document is operational considerations.

## Security considerations

See [`security.md#sensitive-data-in-logs`](security.md) and
[`security.md#unbounded-cardinality`](security.md).

## Unresolved questions

Whether a dedicated hot-key investigation tool (beyond top-N metrics and
log correlation) is needed; see [`open-questions.md`](open-questions.md).
