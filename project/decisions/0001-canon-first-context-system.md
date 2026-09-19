# Decision 0001: Canon-First Context System

## Status

Accepted

## Context

The project needs a durable source of truth that future humans and agents can follow without treating implementation notes, old plans, or code as product authority.

## Canon Reference

- `project/canon/product.md`
- `project/canon/behavior.md`
- `project/canon/constraints.md`

## Decision

Use `project/` as the project context system.

Authority order is:

1. `project/canon/`
2. `project/decisions/`
3. `project/guides/`
4. `project/notes/`
5. code

Root `AGENTS.md` is the concise operating contract and navigation map. It must point agents to canon and decisions rather than duplicating them.

## Alternatives Considered

- Keep the existing dense MVP plan authoritative. Rejected because it mixes product canon, implementation decisions, agent rules, and task order.
- Put all detail in `AGENTS.md`. Rejected because it would create a long, brittle instruction file instead of a stable context system.

## Consequences

- Product truth is easier to find and harder to accidentally override.
- Implementation choices can evolve through decisions without rewriting canon.
- The old MVP plan must be preserved as archive, not authority.

## Reversal Condition

Revisit if the project no longer needs agent-readable context or if a different documentation system becomes the project-wide standard.
