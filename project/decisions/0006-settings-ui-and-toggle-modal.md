# Decision 0006: Settings UI And Toggle Modal

## Status

Accepted

## Context

Canon requires users to manage profiles, plugin load modes, global metadata, import/export, and session-scoped toggles.

## Canon Reference

- `project/canon/product.md`
- `project/canon/users.md`
- `project/canon/behavior.md`

## Decision

Implement one settings tab for profile management, plugin list filtering/search, per-plugin load mode editing, advanced metadata editing, and import/export.

Use Obsidian's settings UI helpers for the initial version and avoid custom UI systems unless later canon or decisions require them.

Provide a session-scoped fuzzy toggle modal over installed community plugins. The modal is unavailable until startup orchestration completes. Enabling a plugin through the modal also enables required dependencies for that session. Toggling a delayed plugin before its timer fires cancels the pending delayed action cleanly.

## Alternatives Considered

- Build a custom settings UI. Rejected for the initial version because Obsidian-native settings controls are sufficient and lower risk.
- Make modal toggles persistent. Rejected because canon distinguishes intended profile state from session-only toggles.
- Require users to manually enable dependencies in the modal. Rejected because session-only auto-enable is lower friction.

## Consequences

- The first UI stays native to Obsidian and simpler to maintain.
- The settings tab may be dense, so search and filters are required.
- Session toggles are intentionally temporary and must be described clearly.

## Reversal Condition

Revisit if native settings helpers cannot support the required usability or if users need persistent quick-toggle workflows.
