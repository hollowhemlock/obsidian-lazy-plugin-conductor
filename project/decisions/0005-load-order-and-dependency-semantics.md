# Decision 0005: Load Order And Dependency Semantics

## Status

Accepted

## Context

Canon requires startup, delayed, and off load modes with dependency-aware ordering and diagnosable failures.

## Canon Reference

- `project/canon/behavior.md`
- `project/canon/constraints.md`

## Decision

Load eligible plugins by dependency waves, then by ascending priority inside each wave.

Startup plugins load sequentially. Delayed plugins are scheduled only after their dependencies have loaded according to the conductor's model. Off or platform-excluded dependencies cascade to dependents, which do not load.

Missing dependencies, dependency cycles, and plugin enable failures must be diagnosable. One plugin failure must not abort unrelated plugins.

"Loaded" means the plugin's declared load step completed. It does not mean all background initialization work is complete.

## Alternatives Considered

- Load everything in priority order only. Rejected because dependencies need explicit precedence.
- Load plugins in parallel. Rejected for the initial version because predictable sequencing matters more than maximum speed.
- Treat missing dependencies as warnings while still loading dependents. Rejected because dependent behavior would be unreliable.

## Consequences

- Ordering behavior is predictable and explainable.
- Some load sequences may be slower than parallel loading.
- Users must understand the "loaded is not fully ready" limitation.

## Reversal Condition

Revisit if real-world use shows sequential loading is too slow or if Obsidian exposes richer readiness signals.
