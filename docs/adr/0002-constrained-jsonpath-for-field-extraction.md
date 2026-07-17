# ADR-0002 — Constrained JSONPath for field extraction

**Status:** Accepted

## Context

Configuration needs a path language for field extraction and matcher
predicates. Candidates: full JSONPath (filters/scripting vary by
implementation and can execute unsafe constructs), JSON Pointer (too
limited — no optional/derived access), JMESPath (safe and well-specified
but less familiar), or a custom language (build cost, no ecosystem). Full
comparison in
[`../configuration-model.md#expression-mechanism`](../configuration-model.md).

## Decision

Use a constrained subset of JSONPath — dot/bracket field access and array
indexing only; no filter expressions, no script extensions, no function
calls — purely for field *addressing*. Transforms, type conversion, and
defaults are separate explicit configuration keys (`transform`, `type`,
`default`), never embedded in path expressions.

## Consequences

- No path from configuration to code execution; satisfies the sandboxing
  requirement in [`../security.md#unsafe-expressions`](../security.md).
- The evaluator must be configured (or chosen) to reject the excluded
  syntax at configuration-load time, not silently support it.
- Derived-value composition is limited; JMESPath is the designated fallback
  if this proves too restrictive during Phase 1
  ([`../configuration-model.md`](../configuration-model.md)).
