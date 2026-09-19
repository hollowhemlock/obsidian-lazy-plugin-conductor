# Constraints Canon

Maturity: `ratified`

## Product Constraints

Lazy Plugin Conductor must coexist with Obsidian's native community plugin interface.

It must not become a plugin store, plugin updater, version manager, or lock-file manager.

It must not rely on private Obsidian internals for core behavior.

## Portability Constraints

The product must work across desktop and mobile Obsidian environments. Initial behavior must account for iOS and Android as mobile platforms.

The product must not require users to maintain separate vaults, separate plugin folders, or separate manual setup instructions for each device.

## Safety Constraints

User-visible state changes must be explainable and recoverable.

The product must make hazardous lifecycle consequences clear, especially clean removal and dependency failures.

The product must avoid silently changing scope or inventing behavior not present in ratified canon.

## Release Constraints

The initial distribution path is beta-first. The product should be used and hardened before community plugin store submission.

Community plugin store submission should happen only after the first-version scope is complete and stable enough to support users.
