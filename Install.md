# Install OpenWebRX Toolbox

**Keywords:** install openwebrx plugin, openwebrx+ toolbox setup, init.js Plugins.load, CDN jsDelivr openwebrx, local htdocs plugin, docker openwebrx toolbox, no installer

> **There is no installer.** First-time setup is a **manual** edit of one file on the radio host: `plugins/receiver/init.js`.  
> The `(async () => { … Plugins.load(…) })();` snippet is **JavaScript for `init.js`** — **do not** paste it into bash / a terminal.

Requires **[OpenWebRX+](https://github.com/luarvique/openwebrx)** (the luarvique `+` fork with the **plugins API**). Vanilla OpenWebRX cannot load plugins.

---

## Checklist

1. Confirm **OpenWebRX+** (not vanilla OpenWebRX).
2. On the **radio host**, open `plugins/receiver/init.js`.
3. Add **one** `Plugins.load(…)` line — CDN **or** local (not both Band Survey and Toolbox).
4. Hard-refresh the receiver (**Ctrl+Shift+R** / **Cmd+Shift+R**).
5. Click **Toolbox** → **Settings** → **Check install** (green = OK).

---

## Where is `init.js`?

Under OpenWebRX+ **htdocs** (folder that contains `openwebrx.js`):

| Typical host | Path |
| --- | --- |
| Debian / Ubuntu package | `/usr/lib/python3/dist-packages/htdocs/plugins/receiver/init.js` |
| Docker | Same relative path inside the container (or your bind-mount) |
| Custom / source | `$HTDOCS/plugins/receiver/init.js` |

Find htdocs: `find / -name openwebrx.js 2>/dev/null`

---

## Option A — CDN (easiest)

Paste into `init.js` on the radio host. The **browser** loads `toolbox.js` + `toolbox.css` from jsDelivr when the receiver page opens — nothing is saved under Downloads.

```js
(async () => {
  await Plugins.load("https://cdn.jsdelivr.net/gh/G4EA5/openwebrx-toolbox@main/toolbox.js");
})();
```

Pin a release/tag instead of `@main` for production when you can.

---

## Option B — local copy (offline / pin exact files)

```bash
git clone https://github.com/G4EA5/openwebrx-toolbox.git
cd openwebrx-toolbox

HTDOCS=/usr/lib/python3/dist-packages/htdocs   # adjust if needed
sudo mkdir -p "$HTDOCS/plugins/receiver/toolbox"
sudo cp -a toolbox.js toolbox.css "$HTDOCS/plugins/receiver/toolbox/"
```

In `init.js`:

```js
(async () => {
  await Plugins.load("toolbox");
})();
```

---

## After OpenWebRX+ package upgrades

Package upgrades can reset `init.js` and wipe a local `toolbox/` folder. Put the `Plugins.load` line back, re-copy files if needed, hard-refresh.

Pi images with **Varnish**: after file changes, restart Varnish/nginx so clients are not stuck on an old cached `toolbox.js`.

---

## Docker notes

Edit `init.js` **inside** the container or on the bind-mounted htdocs volume. Same CDN or local steps. Ensure the receiver page (waterfall), not only a map hub, is what you open in the browser.

---

## Upgrading from Band Survey

Load **only** `toolbox` — never both `band_survey` and `toolbox` in `init.js`. They clash. Toolbox includes every Band Survey feature plus Explore, Identify, Watch, More, and more.

Frozen **v440** snapshot: [`v440/`](https://github.com/G4EA5/openwebrx-toolbox/tree/main/v440) on GitHub.

---

## Next

- [Quick start](Quick-Start)
- [Updating](Updating)
- [Troubleshooting](Troubleshooting)
- [Raspberry Pi](Raspberry-Pi)
