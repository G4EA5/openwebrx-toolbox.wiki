# Features overview — OpenWebRX Toolbox

**Keywords:** openwebrx band survey, range scanner, explore vfo, signal identify, dx cluster plugin, satellite doppler, audio clips openwebrx, bookmark scanner, peak detector waterfall

Toolbox is a **panel of tabs** on top of OpenWebRX+. Below is a map of what each area is for.

---

## Toolbar (always handy)

| Control | Use |
| --- | --- |
| **Scan bands** / **Fresh scan** | Walk ticked bands; Fresh clears peaks first |
| **Stop** | Halt band / range / bookmark scan |
| **Scan bookmarks** | Loop local / loaded bookmarks |
| **Jump loudest** | Strongest peak on **this** waterfall tile (narrow bands; FM broadcast off by default) |
| **Hold** / **Skip** / **Always skip** / **Lockout** | Bookmark-scan dwell controls |

---

## Tabs at a glance

### Bands — profile survey

Presets + full tick list, beacons / solar / today, edit / schedule / packs. Walks OpenWebRX **profiles**, counts real **waterfall peaks**, ranks the busiest. Ideal for **HF band survey**, **VHF/UHF occupancy**, and finding what is actually active.

### Range — custom MHz sweep

Start/End MHz, modes (full range, ticked bands, jump loudest, choose profile), **channel grids** (airband, PMR446, …), spectrum chart, scan skips. Great for **airband scanner**, **marine**, **PMR**, and custom slices.

### Explore — listen & tune

Free-layout boxes: Tune (VFO + audio scope + **S-meter**), Receiver, Hop / Jump loudest, Nest scan, memories, find, hardware gain. See [Explore](Explore).

### Analyzer — live spectrum helper

Draws from the live OpenWebRX waterfall (relative dB). Not a standalone HackRF sweep console. Hide under **Visible tabs** if unused.

### Identify — signal *type* guesses

Heuristics from FFT shape near the VFO (CW / SSB / digi / NFM / WFM / airband-like / noise). Optional DIY **LLM URL** Extra. Not a callsign decoder. See [Legal](Legal).

### Log / Watch

Decoder feed, QSO pad, callsign lookup; Watch alerts, groups, snooze.

### More — DX, space, prop, community

DX, **Sats** (Doppler), Passes, RBN, Time, Prop, Greyline, Contest, Nets, Links — on by default between Skip and Settings.

### Peaks / Bookmarks / Audio / Skip

Peak list persistence, browser bookmarks, audio clips / record-busy, always-skip and lockouts, scan skips (digital bookmarks + block MHz).

### Settings

Visible tabs, More panes, Explore boxes, Extras, appearance, **S-meter calibrate**, **Raspberry Pi / low power**, public allowlist, panel layout, Check install / Update Toolbox.

---

## Persistence

Most lists and settings live in **this browser** (`localStorage`). Export/import where offered. Factory reset can clear chosen categories without deleting stock OpenWebRX bands.

---

## Related wiki pages

- [Band survey & range](Band-Survey-and-Range)
- [Explore](Explore)
- [S-meter calibration](S-Meter-Calibration)
- [Public receivers](Public-Receivers)
