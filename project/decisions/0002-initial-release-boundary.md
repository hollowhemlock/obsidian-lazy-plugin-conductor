# Decision 0002: Initial Release Boundary

## Status

Accepted

## Context

The product canon defines what Lazy Plugin Conductor should become. The initial release needs a bounded implementation target so development can proceed in ordered chunks.

## Canon Reference

- `project/canon/product.md`
- `project/canon/behavior.md`
- `project/canon/constraints.md`

## Decision

The first release implements the first-version scope from canon: load modes, delays, ordering, dependencies, platform filtering, profiles, reconciliation, settings, session toggles, optional toggle commands, and import/export.

Post-MVP capabilities such as event triggers, command triggers, key triggers, code block triggers, file-extension triggers, startup-time integration, conditional expressions, readiness probes, and soft dependencies remain out of the initial release.

## Alternatives Considered

- Build trigger-based loading first. Rejected because baseline profile and ordering behavior must exist before richer triggers are useful.
- Build a smaller profile-only release. Rejected because ordering, dependencies, and delayed loading are central to the product value.

## Consequences

- The first release is large enough to prove the product model.
- Later trigger work has a stable foundation.
- The implementation order should still be incremental, even though the release boundary includes several features.

## Reversal Condition

Revisit if the first release proves too large to stabilize or if daily use shows that a smaller public beta is safer.
