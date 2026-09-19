# Users Canon

Maturity: `ratified`

## Primary Users

Primary users are Obsidian power users with enough community plugins that startup cost, device differences, or manual enablement become recurring friction.

## Secondary Users

Secondary users include:

- mobile-first Obsidian users who need lighter plugin sets;
- users synchronizing the same vault across multiple devices;
- users experimenting with large plugin collections;
- maintainers or advanced users documenting repeatable plugin loading setups.

## User Goals

Users need to:

- keep one vault configuration while varying plugin behavior by device;
- reduce startup burden on weaker devices;
- avoid manually re-enabling and disabling plugins across devices;
- make plugin loading order understandable and repeatable;
- temporarily toggle plugins for the current session;
- understand when ordering can and cannot fix plugin initialization races.

## User Constraints

Users may have:

- older mobile devices;
- limited patience for startup delays;
- limited technical knowledge of plugin internals;
- sync systems where the latest saved configuration wins;
- existing habits built around Obsidian's native community plugin settings.

## Access Assumptions

The product is controlled by the local Obsidian user. It does not introduce separate accounts, roles, permissions, or remote administration.
