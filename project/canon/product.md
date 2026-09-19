# Product Canon

Maturity: `ratified`

## Identity

Lazy Plugin Conductor is an Obsidian community plugin for orchestrating community plugin loading.

The project is an independent implementation inspired by Lazy Plugin Loader and lazy.nvim. Public project documentation must credit both inspirations.

## Purpose

Lazy Plugin Conductor replaces Obsidian's all-at-startup community plugin loading experience with explicit load modes, ordering, dependencies, and per-device profiles.

It exists so users can keep large plugin collections without forcing every device to load every plugin at startup.

## Users

The product primarily serves Obsidian users who:

- run many community plugins;
- care about startup performance;
- use both desktop and mobile devices;
- want weak or older devices to run a smaller plugin set;
- do not want separate vaults or manually re-toggled plugin sets per device.

## Success Criteria

The product succeeds when users can:

- define which plugins load at startup, later, or not at all;
- express simple plugin ordering and dependency expectations;
- use named profiles for different devices;
- understand the limits of plugin readiness;
- remove the conductor without being surprised by disabled plugins;
- keep Obsidian's native plugin controls and the conductor's model aligned.

## MVP Scope

The first shippable version includes:

- per-plugin load modes: startup, delayed, and off;
- time-based delays;
- explicit ordering;
- plugin dependencies;
- per-platform filtering;
- named profiles for per-device configuration;
- reconciliation with Obsidian's native plugin toggle state;
- a settings experience for profiles, plugin modes, filters, search, and advanced metadata;
- a session-scoped toggle experience;
- optional per-plugin toggle commands;
- import and export of configuration.

## Post-MVP Scope

Later versions may add on-demand triggers, richer startup time integration, conditional load expressions, readiness probes, and soft dependency distinctions.

## Non-Goals

Lazy Plugin Conductor does not:

- install plugins;
- update plugins;
- manage plugin versions;
- pin plugin versions;
- maintain a lock file;
- replace Obsidian's native community plugin interface;
- require private Obsidian internals;
- solve full plugin readiness after a plugin reports that it has loaded.
