# Behavior Canon

Maturity: `ratified`

## Core Model

Lazy Plugin Conductor owns the intended load state for every installed community plugin it tracks.

Each active profile defines whether each plugin should load at startup, load after a delay, or stay off. Additional metadata may define ordering, dependencies, platform eligibility, and toggle command behavior.

## Profiles

A profile is a named bundle of per-plugin runtime choices. A device chooses one active profile for itself.

Different devices may use different profiles. Multiple devices may share the same profile.

If a device references a missing profile, the product must fall back to a default profile and make that fallback visible to the user.

## Plugin Tracking

Every installed community plugin should have an entry in the active profile. New plugins default to startup behavior for the active profile.

Historical entries for uninstalled plugins may be retained so reinstalling a plugin can restore prior intent. Missing installed plugins are skipped at orchestration time.

## Ordering And Dependencies

Plugins that are eligible to load are ordered by dependency requirements and then by explicit priority within the same dependency wave.

If a plugin depends on another plugin that is unavailable, disabled by profile, or excluded on the current platform, the dependent plugin must not load and the product must make the reason diagnosable.

Dependency cycles must not be silently broken. Plugins in a cycle must not load, and the product must surface a warning.

## Delayed Loading

A delayed plugin still respects its dependencies. A delay starts only after its dependencies have loaded according to the conductor's model.

## Platform Behavior

Platform filtering is based on broad Obsidian runtime categories: desktop, mobile, iOS, and Android.

Tablet-specific behavior is not first-class in the initial product. Users who need tablet-specific behavior should use a named profile for that device class.

## Native Toggle Reconciliation

If the user changes plugin enabled state through Obsidian's native community plugin controls, Lazy Plugin Conductor must reconcile the active profile to match rather than silently reverting the user's choice on the next reload.

## Session Toggles

The product provides a session-scoped way to toggle installed plugins without permanently changing the active profile.

Session toggles may enable dependencies automatically for that session. If a delayed plugin is toggled before its pending delay completes, the pending delayed action must be cancelled cleanly.

## Readiness Limit

"Loaded" means the plugin has completed its declared load step. Some plugins may continue background work afterward. Lazy Plugin Conductor ordering does not guarantee full downstream readiness after background initialization.

This limitation must be documented for users.

## Clean Removal

The product must prominently explain how to restore plugins to startup behavior before removal. If users remove the conductor while plugins are delayed or off, those plugins may appear disabled afterward.
