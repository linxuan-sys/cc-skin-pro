# skins (local fork)

Forked from [hellosverre/claude-skins](https://github.com/hellosverre/claude-skins) 0.5.16, synced to upstream 0.6.0, MIT, © hellosverre.

Local changes:

- `hooks/command.ts`: `DEFAULT_PREFS.band` is `false` instead of upstream's `true`, so the usage band above the prompt is off by default. The band is not removed: `/skin band on` turns it on, and `/skin band off` turns it off again.

- `hooks/updates.ts`: `LATEST_URL` points at this fork's manifest (`linxuan-sys/cc-skin-pro`, `plugins/skins/.claude-plugin/plugin.json`) instead of upstream's, so the update check reports this marketplace's releases.

- `themes/catppuccin-mocha.json`: not upstream. It ships the Catppuccin Mocha custom theme in the plugin's default `themes/` folder, so installing skins puts it in `/theme`, marked as from skins. Bump `version` in `.claude-plugin/plugin.json` whenever this file changes (0.5.17).

To take a later upstream release, copy its files over this folder and re-apply these local changes; re-check `hooks/command.ts`, `hooks/updates.ts` and `themes/catppuccin-mocha.json`.
