# Decision 0007: Reference Materials And Research Policy

## Status

Accepted

## Context

The project uses local reference material to avoid repeated external lookups and to keep implementation grounded in real Obsidian plugin examples.

## Canon Reference

- `project/canon/constraints.md`

## Decision

Use local reference material under `references/` for implementation context:

- the official Obsidian sample plugin;
- Lazy Plugin Loader;
- Obsidian Plugin Groups;
- lazy.nvim design vocabulary.

References are local-only reading material and must not be committed as project source. Agents may read them but must not port code verbatim. Exact Obsidian API symbols must be verified against the installed Obsidian type definitions.

Agents must not fetch external URLs or perform autonomous web research for implementation. If required information is not present locally or in Obsidian types, ask the human.

## Alternatives Considered

- Allow web searches as needed. Rejected because the project wants repeatable local context and source control over reference quality.
- Copy reference implementation code. Rejected because of licensing and maintainability risks.
- Ignore references and build from memory. Rejected because Obsidian plugin behavior should be grounded in real examples and official types.

## Consequences

- Development has a stable local reference base.
- Agents must surface missing information rather than guessing.
- Reference licenses remain isolated from the project implementation.

## Reversal Condition

Revisit if the project adopts a formal dependency on an external reference or if official Obsidian documentation is vendored into the repo.
