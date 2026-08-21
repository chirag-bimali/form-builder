# Domain Docs

This document defines how engineering skills consume the repository's domain documentation.

## Layout

This is a single-context repository.

- `CONTEXT.md` at the repository root contains the domain glossary.
- `docs/adr/` contains system-wide architectural decision records.
- There is no `CONTEXT-MAP.md`.
- Context-specific ADR directories are not used.

## Before Exploring

1. Read the root `CONTEXT.md`.
2. Read ADRs in `docs/adr/` that affect the area under consideration.
3. If either location does not exist, proceed silently. Domain-modeling workflows create documents lazily when terms or decisions are resolved.

## Use The Glossary's Vocabulary

Use canonical terms from `CONTEXT.md` when naming domain concepts in issue titles, specifications, proposals, tests, and code discussions. Do not drift to synonyms that the glossary explicitly marks as avoided.

If a required concept is absent, reconsider whether it belongs to this domain. If it represents a real gap, record it for the domain-modeling workflow rather than silently inventing competing terminology.

## Flag ADR Conflicts

If proposed work contradicts an existing ADR, surface the conflict explicitly rather than silently overriding the recorded decision.
