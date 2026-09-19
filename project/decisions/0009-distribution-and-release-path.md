# Decision 0009: Distribution And Release Path

## Status

Accepted

## Context

Canon requires a beta-first release path and cautions against immediate community plugin store submission.

## Canon Reference

- `project/canon/constraints.md`
- `project/canon/product.md`

## Decision

Distribute early versions through a beta path first. Use daily author testing before broader release. Submit to the community plugin store only after the first-version scope is complete, stable, documented, and supportable.

Public documentation must credit Lazy Plugin Loader and lazy.nvim in the opener.

## Alternatives Considered

- Submit to the community plugin store immediately. Rejected because review and support commitments should wait for stability.
- Keep the project private indefinitely. Rejected because eventual public distribution is part of the product path.

## Consequences

- Early iteration can happen before store review constraints.
- Users must understand beta status.
- Store submission waits until clean removal, readiness limits, and major UX hazards are documented.

## Reversal Condition

Revisit if the plugin is no longer intended for public distribution or if beta distribution proves unsuitable.
