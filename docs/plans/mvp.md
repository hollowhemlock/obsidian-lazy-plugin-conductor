# MVP Plan Migration Pointer

This file is no longer the source of truth for Lazy Plugin Conductor.

The original MVP plan was preserved verbatim at `project/notes/original-mvp-plan.md` before this file was replaced.

Use the canon-first project context instead:

1. `project/canon/` - ratified upstream product and behavior truth.
2. `project/decisions/` - accepted implementation decisions that satisfy canon.
3. `project/guides/` - explanatory documentation.
4. `project/notes/` - archived or non-binding context.

## Migration Coverage

| Original MVP section | New destination |
|---:|---|
| 1. Project identity | `project/canon/product.md`, `project/canon/constraints.md`, `project/decisions/0009-distribution-and-release-path.md` |
| 2. Mission | `project/canon/product.md`, `project/canon/users.md` |
| 3. How LPC works (mechanism) | `project/canon/behavior.md`, `project/decisions/0003-obsidian-plugin-orchestration.md` |
| 4. Non-goals | `project/canon/product.md`, `project/canon/constraints.md` |
| 5. Scope | `project/canon/product.md`, `project/decisions/0002-initial-release-boundary.md` |
| 6. Tracking model | `project/canon/behavior.md`, `project/decisions/0004-settings-and-profile-storage.md` |
| 7. Data model | `project/decisions/0004-settings-and-profile-storage.md` |
| 8. Dependencies and ordering | `project/canon/behavior.md`, `project/decisions/0005-load-order-and-dependency-semantics.md` |
| 9. Per-device model via profiles | `project/canon/users.md`, `project/canon/behavior.md`, `project/decisions/0004-settings-and-profile-storage.md` |
| 10. Settings tab UI | `project/canon/product.md`, `project/canon/behavior.md`, `project/decisions/0006-settings-ui-and-toggle-modal.md` |
| 11. Toggle modal | `project/canon/behavior.md`, `project/decisions/0006-settings-ui-and-toggle-modal.md` |
| 12. Reference materials | `AGENTS.md`, `project/decisions/0007-reference-materials-and-research-policy.md` |
| 13. Research rules | `AGENTS.md`, `project/decisions/0007-reference-materials-and-research-policy.md` |
| 14. Implementation rules | `AGENTS.md`, `project/decisions/0003-obsidian-plugin-orchestration.md`, `project/decisions/0008-mobile-safe-typescript-build.md` |
| 15. Definition of done | `AGENTS.md`, `project/decisions/0008-mobile-safe-typescript-build.md` |
| 16. Distribution plan | `project/canon/constraints.md`, `project/decisions/0009-distribution-and-release-path.md` |
| 17. Known traps and edge cases | `project/canon/behavior.md`, `project/canon/constraints.md`, `project/decisions/0003-obsidian-plugin-orchestration.md`, `project/decisions/0005-load-order-and-dependency-semantics.md` |
| 18. First tasks (work order) | Archived in `project/notes/original-mvp-plan.md`; superseded by current implementation requests |
| 19. Open questions | Archived in `project/notes/original-mvp-plan.md`; no active questions were carried forward |

If a detail is not present in canon or an accepted decision, consult the preserved original only as historical context and promote the relevant detail before implementing from it.
