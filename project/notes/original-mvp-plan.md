# Lazy Plugin Conductor — Build Plan

> This file is the source-of-truth spec for the LLM building this plugin.
> Treat it as authoritative. If something here conflicts with a tutorial or
> Stack Overflow post, this file wins. If something here conflicts with the
> Obsidian official docs or `obsidian.d.ts`, **the docs/types win** — and
> open a question for the human to resolve the spec.

---

## 1. Project identity

- **Display name:** Lazy Plugin Conductor
- **Manifest `id`:** `lazy-plugin-conductor`
- **Repo:** `obsidian-lazy-plugin-conductor`
- **License:** MIT
- **Heritage:** Inspired by [Lazy Plugin Loader](https://github.com/alangrainger/obsidian-lazy-plugins) by Alan Grainger and [lazy.nvim](https://github.com/folke/lazy.nvim) by folke. Independent implementation — not a fork.
- **README must credit both** in the opener.

---

## 2. Mission (one paragraph)

Orchestrate Obsidian community plugin loading. Replace Obsidian's all-at-startup default with explicit load order, dependencies, delayed loading, and per-device configuration via named profiles. Designed so heavy plugins stay dormant until needed, and so weak devices (e.g., an old iPad) can run a minimal subset without forcing the user to maintain separate config folders or manually re-toggle plugins across devices.

---

## 3. How LPC works (mechanism)

LPC has no privileged access to Obsidian. It manipulates plugin loading via the public `app.plugins` API:

- LPC calls `app.plugins.disablePluginAndSave(id)` for plugins it wants to defer. This persists to `community-plugins.json` so Obsidian won't load them at next startup.
- LPC itself loads at startup, reads its own per-device config from `data.json`, then calls `app.plugins.enablePlugin(id)` on its schedule.
- **LPC owns the enable/disable state of every plugin it tracks.** `community-plugins.json` becomes a side-effect file; LPC's `data.json` is the source of truth.

**Critical consequence — clean removal:** if LPC is uninstalled while plugins are set to `delayed` or `off`, those plugins will appear disabled in Obsidian until manually re-enabled. The README must have a prominent **"Before uninstalling"** section instructing the user to set everything back to `startup` first.

**Critical consequence — reconciliation:** if the user toggles a plugin in Obsidian's native Community Plugins UI, LPC must observe that change and update its active profile to match. Otherwise LPC will revert the change on next reload, looking like a bug. Listen for `app.plugins` state events (verify exact event names in `obsidian.d.ts`).

---

## 4. Non-goals

The plugin **does not**:

- Install, update, or manage versions of other plugins (Obsidian's store does that).
- Maintain a lock file or pin versions.
- Replace Obsidian's plugin enablement UI — it coexists with and reconciles against it.
- Hack Obsidian internals beyond the public `app.plugins` API.

If a feature requires patching Obsidian or reaching into private internals, it's out of scope. Document and skip.

---

## 5. Scope

### v1 (ship this first)

- Load modes per plugin: `startup`, `delayed`, `off`.
- Time-based delays in milliseconds.
- Explicit ordering via `priority` (lower = earlier within same dependency wave).
- Dependencies: plugin A waits for plugin B's `enablePlugin` to resolve before loading.
- Per-platform filtering: `desktop`, `mobile`, `ios`, `android`.
- **Named profiles** for per-device configuration.
- Reconcile with Obsidian's plugin toggle UI (observe `app.plugins` state changes).
- Settings tab using Obsidian's `Setting` helper class, with fuzzy search and filter chips over the plugin list.
- Toggle modal (`FuzzySuggestModal`) for session-scoped plugin toggling.
- Optional per-plugin toggle commands (opt-in checkbox).
- Import/export config as JSON.

### v2 (later; do not build in v1)

- On-demand triggers: `event`, `cmd`, `keys`, `codeblock`, `fileExtension`.
- Integration with Obsidian's built-in Startup Time overlay.
- Conditional load expressions beyond platform.
- Readiness probes (wait until a specific API symbol exists, not just `onload` resolves).
- Soft vs hard dependency distinction.

### Out of scope (always)

- Plugin installation, updates, version pinning, lock files.

---

## 6. Tracking model

- **Enable/disable state:** LPC tracks **every** installed community plugin. Every active profile has an entry per plugin. This is how cross-device enable state stays consistent.
- **Load-order metadata** (`dependencies`, `priority`, `platforms`, `registerToggleCommand`): **opt-in per plugin.** Sparse map. Only present in `settings.global` for plugins that have it. Most plugins won't.

When a new plugin is installed: LPC adds a default `startup` entry for the active profile only. Other devices/profiles add their own on next launch when they encounter the new plugin.

When a plugin is uninstalled: LPC keeps the historical entries in profiles (in case of reinstall). Skip with no-op at orchestration time. Optional v2: prune-on-demand button in settings.

---

## 7. Data model

```typescript
// data.json (synced across devices)
type Settings = {
  schemaVersion: 1;
  global: Record<string, GlobalPluginEntry>;   // sparse — only plugins with metadata
  profiles: Record<string, Profile>;            // keyed by user-chosen profile name
};

type GlobalPluginEntry = {
  dependencies?: string[];          // plugin ids that must load first
  priority?: number;                // default 100; lower = earlier within wave
  platforms?: Platform[];           // allowlist; empty/undefined = all platforms allowed
  exclude?: Platform[];             // denylist (applied after allowlist)
  registerToggleCommand?: boolean;  // register a "Toggle <PluginName>" command
};

type Profile = {
  plugins: Record<string, ProfilePluginEntry>;  // dense — entry per installed plugin
};

type ProfilePluginEntry = {
  load: "startup" | "delayed" | "off";
  delayMs?: number;                 // required when load = "delayed"
};

type Platform = "desktop" | "mobile" | "ios" | "android";
```

```typescript
// localStorage (per-device, NOT synced)
// key: "lazy-plugin-conductor:local"
type LocalState = {
  activeProfile: string;            // name of the profile this device uses
};
```

**Bootstrap:**

- First launch on any device → if no profiles exist in `data.json`, create one named `Default`. Set localStorage `activeProfile = "Default"`.
- If localStorage references a profile name that's missing in `data.json` (e.g., deleted on another device, sync lag) → fall back to `Default`, recreate it if missing, surface a Notice explaining the fallback.

**Resolution per plugin id at startup:**

1. Look up `global[id]` for load-order metadata (deps, priority, platforms). Absent → defaults (no deps, priority 100, all platforms allowed).
2. Apply platform filter. If excluded → skip (treat as `off`).
3. Look up `profiles[activeProfile].plugins[id]` for runtime config. Absent → default `startup`.
4. Order via topological sort on dependencies, then ascending priority within each wave.

---

## 8. Dependencies & ordering — semantics and the leak

**Algorithm:**

1. Filter all installed plugin ids by active profile and platform filter.
2. Topological sort by `dependencies`. Detect cycles; refuse to load any plugin in a cycle and surface a warning.
3. Within each topo wave, sort by `priority` ascending (lower number = earlier).
4. Load sequentially: `await app.plugins.enablePlugin(id)` for each `startup` plugin.
5. Schedule `delayed` plugins via `setTimeout`. Each delayed plugin still respects its dependencies — wait until deps are enabled before scheduling its timer.

**Cascade off:** if A depends on B and B is `off` (or platform-excluded) on the current profile → A also does not load. Log a clear warning to console with `[LPC]` prefix.

**The leaky abstraction — document prominently in README:**

> "Loaded" means the plugin's `onload()` resolved. Many plugins do further async work after `onload()` (build indexes, register views, fetch data). Dependencies in Lazy Plugin Conductor wait for `onload()`, not for full readiness. If a downstream plugin races a dependency's post-load init, ordering alone won't fix it — the proper fix is on the downstream plugin's side.

**Edge cases to handle:**

- Dependency points at a plugin not installed → warn, skip dependent.
- Dependency cycle → warn, skip the entire cycle.
- Plugin uninstalled while still listed in a profile → silent skip at orchestration time.

---

## 9. Per-device model via profiles

- **Profile** = a named bundle of per-plugin runtime config (`load`, `delayMs`).
- **Active profile** = the profile this device uses. Stored in localStorage. Not synced.
- Users can create, rename, duplicate, and delete profiles via settings.
- Two devices can share a profile (e.g., two iPads both use "Mobile") or each pick their own.

**Platform detection** uses `Platform` from `obsidian`:

- `Platform.isDesktopApp` → `"desktop"`
- `Platform.isIosApp` → `"ios"` + `"mobile"`
- `Platform.isAndroidApp` → `"android"` + `"mobile"`

Tablet detection is not first-class in v1. iPads report as `isIosApp` + `isMobile`. If iPad-specific behavior is needed, the user creates an "iPad" profile and points only their iPad(s) at it.

---

## 10. Settings tab UI

One settings tab, top-to-bottom:

### 10.1 Profile section
- Active profile selector (dropdown) — switches which profile this device uses. Writes to localStorage.
- Profile management: create, rename, duplicate, delete. Confirm destructive actions.
- Platform readout: e.g., "Detected as: iOS, mobile."

### 10.2 Plugin list (per-profile)
- Lists **every installed community plugin**, including those set to `off`.
- Filter chips above the list: `All` | `Startup` | `Delayed` | `Off`.
- Fuzzy search input.
- Per row: plugin name, load mode dropdown (`startup`/`delayed`/`off`), delay input (visible only when mode = `delayed`).

### 10.3 Plugin metadata (global, expandable per plugin)
- "Advanced" expand for each plugin to set dependencies, priority, platforms, register-toggle-command checkbox.
- Editing these affects `settings.global` (synced across devices).
- Must work even for plugins currently set to `off` on this device.

### 10.4 Import / export
- Export current `data.json` to clipboard.
- Import from pasted JSON, with a confirmation prompt and a sanity check on `schemaVersion`.

**Implementation constraint:** use Obsidian's `Setting` helper class throughout. No custom HTML/CSS beyond what `Setting` provides in v1.

---

## 11. Toggle modal

Command id: `lazy-plugin-conductor:toggle-plugin`
Command name: `Lazy Plugin Conductor: Toggle plugin...`

**Behavior:**

- Opens a `FuzzySuggestModal` over the list of installed community plugins.
- Each item shows the plugin's current enabled state (e.g., `✓ Tasks` enabled, `○ Excalidraw` disabled).
- Selecting a plugin toggles its **live Obsidian state** via `enablePlugin`/`disablePlugin` (no `AndSave` variant — we don't want to persist via Obsidian, LPC owns persistence).
- Changes are **session-only**: on next reload, LPC reasserts the active profile's config, reverting any modal toggles.
- The modal is **blocked until LPC's startup orchestration completes**. If invoked too early, show a Notice: *"Lazy Plugin Conductor still initializing — try again in a moment."*
- If the user toggles a `delayed` plugin **before its timer fires**, cancel the pending timer cleanly.

**Dependency cascade — Option A (auto-enable):**

When the user enables a plugin via the modal, LPC walks its dependency chain. Any deps currently off are auto-enabled in dependency order. A single Notice summarizes: *"Enabled Auto-Complete (also enabled dependency: Tasks)."*

Rationale: low friction, session-only so no permanent state change. If the user wants to enable just one plugin without its deps, they can use Obsidian's native Community Plugins settings instead.

**Optional per-plugin toggle commands:**

If a plugin has `registerToggleCommand: true` in `settings.global`, LPC registers a dedicated command at startup: `Toggle <PluginName>`. Behavior identical to selecting that plugin in the modal. Setting is global (synced), not per-profile.

---

## 12. Reference materials

Clone these into `references/` at repo root for the LLM to read during development. **Add `references/` to `.gitignore`** — these are local-only reading material. Do not commit them; they retain their original licenses (LPL and lazy.nvim are Apache 2.0) and committing them would pull licensing obligations into your MIT-licensed repo.

The LLM may read them; the LLM **may not** fetch external URLs autonomously.

1. **`node_modules/obsidian/obsidian.d.ts`** — single source of truth for the API. Installed via `npm install obsidian`.
2. **`references/obsidian-sample-plugin/`** — official template. Copy its build config, tsconfig, esbuild setup.
3. **`references/obsidian-lazy-plugins/`** — LPL source. Read for orchestration patterns. **Do not port code.** Apache 2.0; structural copying would force re-licensing.
4. **`references/obsidian-plugin-groups/`** — second reference. Check its license before reading; if GPL, drop it. Same do-not-port rule.
5. **`references/lazy-nvim-README.md`** — design vocabulary only. Lua source intentionally excluded.

---

## 13. Research rules (hard rules for the LLM)

1. **Before using any Obsidian API symbol, grep `node_modules/obsidian/obsidian.d.ts`** to verify it exists with the signature you expect. If it doesn't, stop and ask.
2. **Do not port code verbatim** from LPL or Plugin Groups. Read, understand, write fresh.
3. **Do not fetch external URLs** or run web searches autonomously. If you need information not in `references/` or `obsidian.d.ts`, stop and ask the human.
4. **Do not consult AI-generated blog posts** or unverified Stack Overflow answers as primary references.
5. **If the spec is ambiguous, stop and ask** rather than guessing. A clarification turn is cheaper than a refactor.

---

## 14. Implementation rules

- **Language:** TypeScript, `strict` mode on.
- **Build:** esbuild, config copied from sample plugin.
- **Imports:** all Obsidian symbols imported from `'obsidian'`. No deep paths.
- **No Node APIs.** This plugin must run on iOS and Android. `fs`, `path`, `child_process`, etc., are forbidden.
- **Persistence:** `loadData()` / `saveData()` for `data.json`. `window.localStorage` for `LocalState`.
- **Async hygiene:** every `enablePlugin` call awaited. Top-level orchestration in an async function called from `onload()`.
- **Error handling:** wrap each plugin enable in try/catch; one failure does not abort the chain. Log to console with `[LPC]` prefix.
- **State observation:** subscribe to `app.plugins` lifecycle events (verify exact names in `obsidian.d.ts`) so manual toggles in Obsidian's UI update the active profile.
- **No global state** outside the plugin class.

---

## 15. Definition of done (per task)

Before claiming a task complete, the LLM must:

1. Run `tsc --noEmit` and report zero errors.
2. Confirm `manifest.json` is valid JSON and matches Obsidian's manifest schema.
3. For UI changes: describe the behavior in the PR/commit message (what was added, what it looks like).
4. For orchestration changes: describe the manual smoke test that should be run, and what the expected outcome is.

The human runs the smoke test. The LLM does not assume it passed.

---

## 16. Distribution plan

- **v0.1.x:** BRAT-only. Repo public. README marked beta. Used by the author daily.
- **After ~1 month of self-use with no major bugs:** tag v0.x.0, write CHANGELOG.
- **After v1 scope complete and stable:** submit to community plugin store. Expect 4–12 week review queue.
- **Do not submit to the store on day one.** Once submitted, you are signing up for user support.

---

## 17. Known traps & edge cases

- **"Loaded" ≠ "ready."** See section 8. Document; do not try to solve in v1.
- **Clean removal:** README must instruct users to set all plugins back to `startup` before uninstalling LPC, or every managed plugin will appear disabled. This is the single biggest UX hazard. Surface it.
- **Manual toggle drift.** Without reconciliation, a user-initiated toggle in Obsidian's UI will be silently reverted on next reload. Listen for events; update the active profile when this happens.
- **iOS quirks:** indexedDB timing, slow startup, no Node APIs. Test on a real iOS device early, not last.
- **Restricted Mode.** Obsidian's Restricted Mode disables all community plugins, including LPC. No special handling — just behave normally when re-enabled.
- **Sync conflicts.** `data.json` is last-write-wins under all sync backends. Two devices editing the same profile simultaneously may lose one edit. Document; do not try to solve.
- **Profile referenced in localStorage but missing in data.json.** Fall back to `Default`, recreate if missing, Notice the user.
- **Cycle in dependencies.** Detect, refuse to load the cycle, surface warning. Do not silently break.
- **Plugin uninstalled while still in profile entries.** Skip at orchestration time. Keep entries for potential reinstall.

---

## 18. First tasks (work order)

Each task = one self-contained chunk for the LLM. Complete in order. Do not skip ahead.

1. **Scaffold.** Repo from `obsidian-sample-plugin`. Update `manifest.json`, `package.json`, README opener with attribution. Add LICENSE (MIT). Add CHANGELOG.md skeleton. Add `references/` to `.gitignore`.
2. **Types.** Define `Settings`, `GlobalPluginEntry`, `Profile`, `ProfilePluginEntry`, `LocalState`, `Platform` in `src/types.ts`.
3. **Storage.** `src/storage.ts`: `loadSettings()`/`saveSettings()` against `data.json`; `loadLocalState()`/`saveLocalState()` against localStorage. Bootstrap a `Default` profile if missing.
4. **Plugin enumeration.** `src/plugins.ts`: walk `app.plugins.manifests`, expose list of installed community plugins. Helper to read current enabled state.
5. **Settings tab — skeleton.** `src/settings-tab.ts`: profile selector and profile CRUD only. No plugin list yet.
6. **Orchestrator — startup mode only.** `src/conductor.ts`: topological sort + sequential await for `startup` plugins in active profile. Platform filter applied. No delays, no off-mode handling yet.
7. **Off mode.** Wire up: at startup, plugins set to `off` get `disablePluginAndSave` called.
8. **Delayed mode.** `setTimeout`-based. Each delayed plugin still respects deps.
9. **Reconciliation.** Subscribe to plugin lifecycle events. On manual toggle in Obsidian UI, update the active profile.
10. **Settings tab — full plugin list.** Filter chips, fuzzy search, load mode dropdown, delay input.
11. **Settings tab — global metadata (advanced expand).** Dependencies, priority, platforms, register-toggle-command checkbox.
12. **Toggle modal.** `FuzzySuggestModal` with current enabled state shown. Session-only toggles. Gated on startup-complete. Cancels pending delayed timers. Cascade-on per Option A.
13. **Per-plugin toggle commands.** Conditionally registered based on `registerToggleCommand` flag.
14. **Import / export JSON.**
15. **README polish.** Feature list, install instructions, attribution, screenshots, the readiness leak, **clean removal**.
16. **Smoke test on desktop. Then on real iOS device. Iterate.**

---

## 19. Open questions

All design questions answered for v1. The LLM should not invent new design decisions; if something feels underspecified during implementation, ask the human.