# Updating OpenWebRX Toolbox

**Keywords:** update openwebrx toolbox, upgrade band survey to toolbox, cdn @main reload, settings update toolbox

## Already installed

**Settings → Update Toolbox** (admin):

- **CDN `@main` installs** — checks GitHub and reloads.
- **Local / pinned installs** — downloads a zip of the latest `toolbox.js` + `toolbox.css` to copy onto the host (the browser cannot write radio files itself).

You can always `git pull` / re-copy from [G4EA5/openwebrx-toolbox](https://github.com/G4EA5/openwebrx-toolbox).

Hard-refresh (**Ctrl+Shift+R**) after every update so the browser is not stuck on a cached plugin.

## After OpenWebRX+ package upgrades

`init.js` and a local `toolbox/` folder may be reset. Restore `Plugins.load`, re-copy files, hard-refresh. See [Install](Install).

## From Band Survey (`band_survey`)

Remove the old load line; load **only** `toolbox`. Never both.

## Pinning versions

For production CDN pins, prefer a **tag** or commit instead of floating `@main`. Releases and legacy snapshots: see the repo README → Versions and downloads.

Next: [Install](Install) · [Troubleshooting](Troubleshooting) · [Changelog on GitHub](https://github.com/G4EA5/openwebrx-toolbox/blob/main/CHANGELOG.md)
