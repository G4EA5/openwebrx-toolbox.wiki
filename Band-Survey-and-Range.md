# Band survey & range scan

**Keywords:** openwebrx band survey, spectrum occupancy, waterfall peak detector, frequency sweep, airband grid scan, pmr446 scanner, hf band walker, bookmark auto, scan schedule

This is the heart of what used to be **Band Survey** — still here, expanded.

---

## Bands tab — survey by profile

1. Tick OpenWebRX profiles (or use presets: Air, FM, HF, …).
2. **Scan bands** / **Fresh scan**.
3. Toolbox hops profiles, samples the waterfall, and builds a **Peaks** list of busy frequencies.
4. Optional auto-bookmark when peaks meet **Min seen** / quality gates.

### Sub-areas

| Area | Purpose |
| --- | --- |
| Bands list | Presets + full tick list |
| Beacons / Solar / Today | Context for HF / propagation days |
| Bands edit | Alias, hide, or delete profiles (admin / Extras) |
| Bands schedule | Quiet hours + scheduled surveys |
| Bands packs | Shareable band packs |

**Scan skips** (block MHz / skip digital bookmarks) live on the **Skip** tab.

---

## Range tab — custom MHz window

Define **Start** and **End** MHz, then choose a scan mode:

| Mode | Idea |
| --- | --- |
| Full range | Step across the span |
| Ticked bands | Only profiles that intersect the span |
| Jump loudest | Dwell, log peaks, jump to next loudest in-span signal |
| Choose profile | Stay on a chosen profile while scanning |

**Channel grid** presets (airband spacing, PMR446, …) help land on real channels. Spectrum chart appears after a run.

Jump-loudest range mode is **not** aimed at wide FM broadcast.

---

## Tips for better surveys

- Profiles must **cover** the MHz you care about — Toolbox cannot invent hardware coverage.
- Prefer a **laptop browser** for long surveys; Pi-as-host is fine ([Raspberry Pi](Raspberry-Pi)).
- Cap stored peaks if the Peaks tab feels slow.
- Use **Always skip** / lockouts for birdies and pager spikes.
- One heavy job at a time (bands / range / bookmarks / nest).

---

## Related

- [Explore — Jump loudest & Nest](Explore)
- [Features](Features)
- [Troubleshooting](Troubleshooting)
