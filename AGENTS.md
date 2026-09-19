# Agent Instructions

This file is the canonical agent entrypoint for this repository.

## Project Mission

Lazy Plugin Conductor is an Obsidian community plugin for orchestrating community plugin loading through profiles, load modes, ordering, dependencies, and per-device behavior.

## Authority Order

Before changing behavior, read `project/README.md` and the relevant canon.

1. `project/canon/` - ratified source of truth for what must be true.
2. `project/decisions/` - accepted implementation decisions about how to satisfy canon.
3. `project/guides/` - explanatory documentation.
4. `project/notes/` - archived or non-binding context.
5. Code - authoritative for what currently runs, but not for what the system is supposed to do when it conflicts with ratified canon or accepted decisions.

`docs/plans/mvp.md` is a migration pointer only. The original dense MVP plan is archived at `project/notes/original-mvp-plan.md`.

## Role

Use `docs/agents/product-engineer.md` as the operating posture for product engineering work. It is subordinate to this file, ratified canon, and accepted decisions.

## Local References

Use these local-only references for implementation context:

- `references\lazy-nvim-README.md`
- `references\repos\obsidian-sample-plugin`
- `references\repos\obsidian-lazy-plugins`
- `references\repos\obsidian-plugin-groups`

Do not fetch external URLs autonomously. Do not port code verbatim from reference projects.

## Operating Contract

- Do not invent behavior or requirements that are not present in ratified canon.
- If canon is missing, ambiguous, or internally inconsistent, flag the gap before implementing behavior.
- If an implementation choice is significant, hard to reverse, or changes the architecture, create or update an accepted decision record.
- Verify Obsidian API symbols against the installed Obsidian type definitions before relying on them.
- Keep runtime plugin code mobile-safe; do not use Node-only runtime APIs in plugin code.
- Prefer small, typed TypeScript modules with strict mode enabled once the scaffold exists.
- Keep `AGENTS.md` concise. Put product truth in canon, implementation decisions in decision records, explanations in guides, and scratch or archived context in notes.

## Current Project Status

The repository is still in documentation and scaffold preparation. No runtime plugin scaffold exists yet.

## Quality Gates

When the relevant scaffold exists, run the task-appropriate gates before claiming completion:

- type checking;
- build verification;
- manifest JSON validation;
- tests for changed behavior;
- manual Obsidian smoke-test notes for orchestration or UI changes.

For documentation-only migrations, verify referenced paths, authority claims, and preservation of archived source material.
