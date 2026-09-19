# Decision 0008: Mobile-Safe TypeScript Build

## Status

Accepted

## Context

Canon requires Lazy Plugin Conductor to work across desktop and mobile Obsidian environments.

## Canon Reference

- `project/canon/constraints.md`
- `project/canon/behavior.md`

## Decision

Implement the plugin in strict TypeScript with an esbuild-based Obsidian plugin build modeled on the official sample plugin.

Plugin runtime code must not use Node-only runtime APIs. All Obsidian imports must come from the public `obsidian` package. Each task must run type checking before being considered complete once the scaffold exists.

Quality gates include type checking, manifest validation, and task-specific manual smoke-test descriptions for behavior that must be verified in Obsidian.

## Alternatives Considered

- Plain JavaScript. Rejected because typed contracts reduce agent mistakes.
- A custom build stack. Rejected because the official sample plugin provides a proven baseline.
- Desktop-only implementation first. Rejected because mobile compatibility is core to the product.

## Consequences

- The build remains close to common Obsidian plugin practice.
- Mobile constraints influence implementation from the start.
- Some convenience APIs and libraries are unavailable in runtime code.

## Reversal Condition

Revisit if Obsidian plugin tooling changes materially or if strict TypeScript blocks necessary platform support.
