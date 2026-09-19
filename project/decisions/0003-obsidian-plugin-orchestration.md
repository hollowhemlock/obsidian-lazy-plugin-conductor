# Decision 0003: Obsidian Plugin Orchestration

## Status

Accepted

## Context

Canon requires Lazy Plugin Conductor to orchestrate community plugin loading while coexisting with Obsidian's native plugin interface and avoiding private internals.

## Canon Reference

- `project/canon/behavior.md`
- `project/canon/constraints.md`

## Decision

Implement orchestration through Obsidian's public plugin APIs only.

Lazy Plugin Conductor will persist intended managed state through its own plugin data and use Obsidian plugin enablement and disablement APIs to make the runtime match that intent. It must verify exact API symbols against the installed Obsidian type definitions before relying on them.

Manual changes made through Obsidian's native community plugin controls must be observed and reconciled into the active profile.

## Alternatives Considered

- Patch private Obsidian internals. Rejected by canon and too fragile for plugin store expectations.
- Treat Obsidian's native enabled-plugin file as the source of truth. Rejected because per-device profiles and delayed/off modes need Lazy Plugin Conductor's model to be authoritative.

## Consequences

- The plugin stays within the supported Obsidian extension model.
- Some lifecycle behavior is constrained by what public APIs expose.
- Clean removal must be documented because Obsidian's persisted enabled state may reflect the conductor's last managed state.

## Reversal Condition

Revisit only if Obsidian exposes a better official orchestration API or if the current public APIs cannot support the canon behavior.
