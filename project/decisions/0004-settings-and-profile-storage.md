# Decision 0004: Settings And Profile Storage

## Status

Accepted

## Context

Canon requires synced profile configuration with a per-device active profile choice.

## Canon Reference

- `project/canon/product.md`
- `project/canon/users.md`
- `project/canon/behavior.md`

## Decision

Store synced Lazy Plugin Conductor settings in the plugin's saved data. Store the active profile selection in per-device browser storage so profile choice does not sync across devices.

The synced settings model contains global plugin metadata and named profiles. Each profile contains dense per-plugin load mode state for installed plugins encountered on that device. Global metadata remains sparse and exists only for plugins with additional metadata.

On first launch, create a default profile when none exists. If the per-device active profile is missing, fall back to the default profile and notify the user.

## Alternatives Considered

- Store the active profile in synced settings. Rejected because that would make devices fight over one active profile.
- Maintain separate configuration files per device. Rejected because canon requires one vault configuration with per-device behavior.
- Drop historical entries for uninstalled plugins immediately. Rejected because retaining them supports reinstall recovery.

## Consequences

- Device-specific behavior works without separate vaults.
- Sync remains last-write-wins for shared settings.
- Simultaneous profile edits on multiple devices may conflict and should be documented.

## Reversal Condition

Revisit if Obsidian provides a first-class per-device settings mechanism or if sync conflict behavior becomes unacceptable.
