# filetree (local fork)

Forked from [data-goblin/claude-code-filetree](https://github.com/data-goblin/claude-code-filetree), MIT, © Kurt Buhler. Kept in step with upstream 0.10.2 (upgraded 2026-12-11 from 0.9.2, which was upgraded 2026-12-02 from 0.8.5, which itself was adopted 2026-11-20; 0.10.x adds the pinned root, the age style, the untracked-file color (new `untracked` palette key), linked-worktree Follow work, subagent-safe Follow work, the Desktop shimmer and content-search fixes and Windows drive-letter path matching, all adopted).

Local changes:

- `hooks/tree.ts`: `DEFAULT_THEME.accent` and `DARK_TERMINAL_THEME.accent` are `#cba6f7` (Catppuccin mauve) instead of upstream's `ansi256(4)`/`ansi256(12)`, so the tree's accent matches the Catppuccin skin on light and dark terminals.
- `.claude-plugin/plugin.json`: Open at start (`start`) defaults to `off` instead of upstream's `on`, and `hooks/register.tsx` treats anything but `on` as closed, so the pane stays closed until `/filetree`.
- `hooks/register.tsx`: the `/filetree` command returns `{}` instead of a `File tree closed.` / `File tree on …` text line, so toggling it prints nothing in the transcript.
- `.claude-plugin/plugin.json`: Transparent background (`transparent`) defaults to `on` instead of upstream's `off`; an older Claude Code keeps it off with a toast.
- Band open-bridge (below).

To take a later upstream release, copy its files over this folder and re-apply these changes; re-check `hooks/register.tsx` and `hooks/tree.ts`, which upstream may edit.

## Band open-bridge (2026-11-20)

- `hooks/register.tsx` adds an `engine.create` noun (`filetree.open`) whose hook calls `$.ui.open` on this plugin's own pane, so cc-band-pro can open it mid-turn without a queued slash command. Ownership and drawing stay in this plugin, sidestepping the cross-plugin blank-pane regression (anthropics/claude-code#110615). No existing behaviour changed; the slash command still works.
- `types/index.d.ts` declares the noun on `EngineInterface`.
