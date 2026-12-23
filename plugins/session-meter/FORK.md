# Local fork

- Upstream: [arasovic/claude-code-mods — session-meter](https://github.com/arasovic/claude-code-mods/tree/main/session-meter)
- Upstream version: `0.7.0`
- Forked: 2026-11-09
- License: MIT — see [LICENSE](LICENSE), copyright (c) 2026 Mehmet Aras

## What changed

- The plugin is installed as `session-meter`, and its tool/state namespace matches that name, so the engine accepts its writes:
  - `RESET_TOOL` is `mcp__session-meter__context_reset` (`hooks/register.tsx:23`).
  - The ten persisted atoms use `plugin: 'session-meter'` (`hooks/register.tsx:51-66`).
  - `types/index.d.ts` declares the `session-meter` plugin state.
  - The test helper and desktop mount use the same namespace.
- README image path points at this plugin's own `docs/session-meter.png`.
- `autoOpen` now defaults to `false` (upstream: `true`): the pane stays closed until `/ctx`, and turning the option on still opens it at session start.
- `hooks/register.tsx`: `await refresh($)` is wrapped in `.catch(() => undefined)` in the display/refresh paths (session.start, command.run, session.measure, commit nudge / textAfterCall) so a failed usage read does not break the hook; the decision paths (prompt.submit, tool.call reset, compact) keep the bare await.
- `hooks/register.tsx`: the `/ctx` command is registered `immediate: true`, and returns `{}` when the pane opens instead of a `Session pane opened.` line, so toggling it prints nothing in the transcript.
- No threshold, compaction or persistence behaviour was changed.

## Why this copy exists

So an upstream release cannot change the behaviour under this installation. Update it by copying a newer upstream source deliberately, not automatically. The `/ctx` command and the `autoOpen`, `contextAction`, `contextAt` and `commitNudge` options are otherwise unchanged.

## Band open-bridge (2026-11-20)

- `hooks/register.tsx` adds an `engine.create` noun (`sessionMeter.open`) whose hook calls `$.ui.open` on this plugin's own pane, so cc-band-pro can open it mid-turn without a queued slash command. Ownership and drawing stay in this plugin, sidestepping the cross-plugin blank-pane regression (anthropics/claude-code#110615). No existing behaviour changed; the slash command still works.
- `types/index.d.ts` declares the noun on `EngineInterface`.
