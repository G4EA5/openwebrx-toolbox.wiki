# Troubleshooting

**Keywords:** openwebrx toolbox not showing, plugins.load failed, websocket reconnect openwebrx, band survey conflict, varnish cache toolbox.js

Toolbox is a **browser plugin**. Many “receiver went away” messages come from **OpenWebRX itself**, not Toolbox.

---

## Toolbox button missing

1. Hard-refresh (**Ctrl+Shift+R** / **Cmd+Shift+R**).
2. Confirm `Plugins.load("toolbox")` or your CDN URL in `plugins/receiver/init.js`.
3. Open the **receiver** page (waterfall), not map-only.
4. **Settings → Check install** / **Help → Copy diagnostic report**.

---

## Pasted CDN into bash — syntax error

The `(async () => { … Plugins.load(…) })();` block is **JavaScript for `init.js`**, not a shell download. Paste into `init.js` on the host. To save files on disk use `git clone` or `curl` ([Install](Install)).

---

## Band Survey and Toolbox both loaded

Edit `init.js` to load **only** `toolbox`. Never both — they clash.

---

## WebSocket closed / “Attempting to reconnect…”

OpenWebRX lost its live socket (audio, waterfall, tune). Toolbox does **not** own that socket.

Common causes: server/SDR restart, Wi‑Fi/VPN blip, reverse-proxy idle timeout, laptop sleep, host overload, bad profile frequency.

Wait for reconnect; hard-refresh if the UI looks stale; check host logs / proxy timeouts.

---

## No waterfall / no profiles

Wait for OpenWebRX to finish loading. Confirm the SDR connector is running. Profiles must exist for the bands you want to survey.

---

## Explore layout weird / boxes won’t hide

Hard-refresh; **Settings → Reset Explore layout**. Unticked Explore boxes should stay hidden after factory reset / lean preset (recent builds fix CSS `[hidden]` vs `display:flex`).

---

## Settings scroll jumps on Pi lean / Safe defaults

Current builds preserve Settings scroll on bulk actions. Hard-refresh to the latest Toolbox if you still see jumps.

---

## S-meter looks wrong vs OpenWebRX

Toolbox calibration only shifts **Toolbox** meters. Stock OpenWebRX meter is unchanged ([S-Meter-Calibration](S-Meter-Calibration)). Clear cal if you want relative-only Toolbox readings again.

---

## Pi feels slow

Use **Raspberry Pi / low power**, hide Analyzer/Identify, turn off unused Extras, browse from a laptop when surveying ([Raspberry-Pi](Raspberry-Pi)).

---

## Cache after file updates (Varnish)

Restart Varnish/nginx on images that cache static JS, then hard-refresh clients.

---

## Still stuck?

- In-panel **Help** tab
- [GitHub issues](https://github.com/G4EA5/openwebrx-toolbox/issues)
- [OpenWebRX+ groups.io](https://groups.io/g/openwebrx)
- Repo `docs/troubleshooting.md` and `docs/clear-toolbox-browser-data.md`
