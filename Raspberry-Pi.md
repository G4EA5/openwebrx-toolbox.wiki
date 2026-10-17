# Raspberry Pi & small PCs

**Keywords:** raspberry pi openwebrx, pi 4 sdr server, pi 5 web sdr, openwebrx chromium pi, low power openwebrx plugin, mini pc sdr

**Yes for a Pi (or similar) as the radio host. Be careful if the browser also runs on that same Pi.**

Toolbox is mostly **browser JavaScript**. The radio host mainly **serves** the plugin files. OpenWebRX+ plus the SDR (demod, waterfall, USB) is what loads a small board — that cost is there with or without Toolbox.

| Setup | Expectation |
| --- | --- |
| **Pi 4 / 5** (or small Linux PC) as OpenWebRX+ **server**, browse from laptop / phone | Usually fine |
| **Pi 3 / Zero 2** + **Chromium on the device** | Usable; keep Extras lean; avoid heavy features while idle |
| First load / hard-refresh | `toolbox.js` is large (~1.5 MB / ~360 KB gzipped) — parse is slower on weak SoCs |

---

## Light vs heavy

**Light:** Tune / VFO, bookmarks, band ◀/▶ hop, light Peek / Skip.

**Heavier:** band / range **surveys**, **Identify live**, **Analyzer**, audio FFT scope, **Jump loudest** peak hunting.

---

## Settings → Raspberry Pi / low power

**Experimental** one-click preset: hides juicier tabs (Analyzer, Identify, More, Watch, Range) and trims Explore boxes. Undo anytime (show all tabs / Explore boxes).

### Please test and give feedback

Try the preset **on and off**, then exercise different scenarios — other tabs (Bands, Peaks, Explore, Bookmarks, …), a short survey, normal listening, and **on-device Chromium vs a laptop browser**. Note what feels slow, smooth, or broken (Pi model, browser, which tabs were open).

Send reports via:

- [GitHub issues](https://github.com/G4EA5/openwebrx-toolbox/issues)
- [OpenWebRX+ forum (groups.io)](https://groups.io/g/openwebrx)

Real-world Pi reports are how this preset gets better.

---

## Other tips

- Turn off unused **Extras**.
- Untick Analyzer / Identify under Visible tabs if unused.
- Cap **Max peaks** / don’t keep huge peak lists between sessions.
- Prefer a normal PC browser for **long** surveys.
- After file changes on Pi images with Varnish: restart Varnish/nginx ([Install](Install)).

Next: [Install](Install) · [Troubleshooting](Troubleshooting) · [FAQ](FAQ)
