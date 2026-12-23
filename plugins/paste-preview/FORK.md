# paste-preview (local fork)

Forked from [alan890104/claude-code-paste-preview](https://github.com/alan890104/claude-code-paste-preview) 0.3.0 (2026-12-02; the fork came from main@d1550099cb and carries 0.3.0's /clear-/resume handling, per-paste state, thumbnail budget and update check), MIT.

Local changes:

- the editor no longer opens automatically on paste; it opens only from the Edit button under a thumbnail;
- a sent message's thumbnails are appended under the row the plugins below draw, so skins keeps its prompt row;
- the above-prompt thumbnails are appended under the band the plugins below draw;
- `.claude-plugin/plugin.json`: description reworded to match the editor-opens-on-click behaviour, and `dependencies: ["skins@cc-skin-pro"]` added;
- it depends on `skins@cc-skin-pro` only to load before skins, so it can read the prompt text skins would otherwise blank;
- the update check reads this fork's manifest (`linxuan-sys/cc-skin-pro`, `plugins/paste-preview/.claude-plugin/plugin.json`) instead of upstream's, so everyone on this marketplace is told when the fork ships; bump the patch version on each release, and keep it a plain `x.y.z` — `isNewer` refuses anything else.

To take a later upstream release, copy its files over this folder and re-apply these changes; re-check `hooks/register.tsx`, which upstream may edit.
