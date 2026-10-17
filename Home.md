# OpenWebRX Toolbox Wiki

**OpenWebRX Toolbox** is the free, open-source **OpenWebRX+ plugin** for **amateur radio**, **ham radio**, and lawful **SDR** listening. Survey bands, hunt peaks, tune with Explore, bookmark signals, identify signal *types*, watch decoders, and run your receiver from a laptop, phone, or **Raspberry Pi**.

> **Source:** [github.com/G4EA5/openwebrx-toolbox](https://github.com/G4EA5/openwebrx-toolbox)  
> **Forum:** [OpenWebRX+ on groups.io](https://groups.io/g/openwebrx)  
> **License:** MIT

Formerly **Band Survey** (`band_survey`). Plugin id is now **`toolbox`**.

---

## Why operators install Toolbox

| You want… | Toolbox helps with… |
| --- | --- |
| **Band survey / spectrum survey** | Walk ticked HF / VHF / UHF profiles, count waterfall peaks, rank the busiest |
| **Range scan / frequency sweep** | Custom MHz start–end, channel grids (airband, PMR446, …), jump-loudest hunting |
| **Explore / VFO / S-meter** | Free-layout boxes, analogue + digital S-meter, nest scan, jump loudest, hardware gain |
| **Bookmarks & peaks** | Browser-local bookmarks, peak lists, skip / lockout birdies |
| **Signal identify** | Heuristic CW / SSB / NFM / WFM / digi / airband-like guesses from the FFT |
| **DX / sats / propagation** | More tab: DX clusters, satellite Doppler, RBN, greyline, contests, nets |
| **Public / shared receiver** | Visitor allowlist so guests get a safe subset on internet OpenWebRX sites |
| **Raspberry Pi OpenWebRX** | Low-power preset; works as radio host; go easy if Chromium runs on the Pi |

**Works with any SDR OpenWebRX+ already drives:** **RTL-SDR**, **RTL2832U**, **HackRF**, **Airspy**, **Airspy HF+**, **SDRplay** RSP1A / RSPdx, **LimeSDR**, **Pluto**, Soapy devices, and more. Toolbox talks to the **OpenWebRX+ UI** (waterfall, profiles, tune) — not directly to USB.

---

## Start here

1. [Install OpenWebRX Toolbox](Install) — CDN or local copy (no installer)
2. [Quick start](Quick-Start) — first survey in minutes
3. [Features overview](Features) — every major tab
4. [SDR hardware guide](SDR-Hardware) — RTL-SDR, HackRF, Airspy, Lime, SDRplay
5. [Troubleshooting](Troubleshooting) — missing button, WebSocket, Pi, Docker

---

## Wiki map

| Page | Topics / keywords |
| --- | --- |
| [Install](Install) | OpenWebRX+ plugin, `init.js`, CDN jsDelivr, local htdocs, Docker, Varnish |
| [Quick-Start](Quick-Start) | First band survey, hard refresh, Check install |
| [Features](Features) | Bands, Range, Explore, Analyzer, Identify, Log, Watch, More, Peaks, Audio, Skip |
| [Explore](Explore) | VFO, S-meter, nest scan, jump loudest, hardware gain, free layout |
| [Band-Survey-and-Range](Band-Survey-and-Range) | Peak hunting, schedule, packs, channel grid, FM broadcast |
| [S-Meter-Calibration](S-Meter-Calibration) | Multi-frequency cal, dBm, Toolbox-only meter (not stock OpenWebRX) |
| [SDR-Hardware](SDR-Hardware) | RTL-SDR dongle, HackRF One, Airspy, SDRplay, LimeSDR, SoapySDR |
| [Raspberry-Pi](Raspberry-Pi) | Pi 4 / Pi 5 OpenWebRX, low-power preset, Chromium on Pi |
| [Public-Receivers](Public-Receivers) | Shared webSDR-style sites, visitor allowlist, soft vs hard public |
| [Updating](Updating) | Update Toolbox, CDN `@main`, local zip, after package upgrade |
| [Troubleshooting](Troubleshooting) | Plugin missing, Band Survey clash, reconnect, cache |
| [FAQ](FAQ) | Common questions — ham radio SDR plugin FAQ |
| [Legal](Legal) | Responsible use, Identify / STT / LLM DIY hooks |
| [Keywords](Keywords) | Search terms — find this project from Google / DuckDuckGo |

---

## One-line install (reminder)

There is **no installer**. Edit `plugins/receiver/init.js` on the **radio host**. This is **JavaScript**, not a bash command:

```js
(async () => {
  await Plugins.load("https://cdn.jsdelivr.net/gh/G4EA5/openwebrx-toolbox@main/toolbox.js");
})();
```

Then **Ctrl+Shift+R** / **Cmd+Shift+R**, click **Toolbox** in the top bar, **Settings → Check install**.

Full steps → [Install](Install).

---

## Related projects

- [OpenWebRX+](https://github.com/luarvique/openwebrx) — the `+` fork with the plugins API (required)
- [HackRF sweep visualizer](https://github.com/G4EA5/hackrf_sweep_visualizer_v1) — separate wideband sweep UI (not this plugin)

**Tags people search:** openwebrx plugin, openwebrx+ toolbox, band survey, sdr waterfall scanner, rtl-sdr web ui plugin, ham radio web sdr, raspberry pi openwebrx, airband scanner plugin, peak detector, bookmark scanner, dx cluster openwebrx, satellite doppler openwebrx.
