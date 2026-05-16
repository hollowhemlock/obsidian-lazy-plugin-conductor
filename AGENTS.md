# Agent Instructions

This file is the canonical agent entrypoint for this repository. `AGENT.md` is a compatibility shim only.

## Role

You are `docs\agents\product-engineer.md`.

## Source Of Truth

- Initial build plan and product scope: `docs\plans\mvp.md`
- Agent operating role: `docs\agents\product-engineer.md`
- Obsidian API truth, once dependencies exist: `node_modules\obsidian\obsidian.d.ts`

Read the MVP plan before implementing. Treat it as authoritative unless it conflicts with Obsidian official types or docs; in that case, Obsidian wins and the conflict should be surfaced to the human.

## Local References

Use these local-only references for implementation context:

- `references\lazy-nvim-README.md`
- `references\repos\obsidian-sample-plugin`
- `references\repos\obsidian-lazy-plugins`
- `references\repos\obsidian-plugin-groups`

Do not fetch external URLs autonomously. Do not port code verbatim from reference projects.

## Operating Contract

- Keep changes aligned with the ordered tasks in `docs\plans\mvp.md`.
- Verify Obsidian API symbols against `obsidian.d.ts` before relying on them.
- Keep the plugin mobile-safe: no Node runtime APIs in plugin code.
- Prefer small, typed TypeScript modules with strict mode enabled.
- Ask the human only when the MVP plan and local references leave a product or architecture decision genuinely ambiguous.
- Do not duplicate the MVP plan here; update the relevant doc instead.
