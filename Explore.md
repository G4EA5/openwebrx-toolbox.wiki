# Explore tab — VFO, S-meter, nest scan, jump loudest

**Keywords:** openwebrx explore, web sdr vfo, analogue s-meter, digital s-meter, nest scan squelch hopper, jump loudest peak, hardware gain rtl-sdr, airband channel hop

Explore is the **listening** surface: free-layout boxes you can drag and resize. **Tune** stays pinned with frequency entry, audio scope, and S-meter.

---

## Tune & S-meter

- Type MHz → **Go**, or nudge with − / +.
- Analogue gauge + digital S-meter (and Identify’s compact LCD when that tab is open).
- Optional **multi-frequency calibration** so *Toolbox* meters track a known injection level — [S-meter calibration](S-Meter-Calibration).  
  **Does not change** OpenWebRX’s built-in meter.

---

## Jump loudest

Retune to the strongest *other* peak on the **current** waterfall tile.

- Best on **narrow** bands: airband, marine, NFM, SSB/CW.
- **FM broadcast (WFM)** is **off by default** — enable under Settings → Jump tuning · experimental if you want to experiment.
- Jump dB / Cluster kHz / Center screen sit under the Hop controls.

---

## Nest scan (channel hopper)

A light hopper for channelized bands (PMR, airband, marine, …). **Not** the same as **SQL auto**.

| State | Behaviour |
| --- | --- |
| **Nest on** | While squelch is **closed**, step forward one channel on a timer |
| Signal | When squelch **opens**, hopping pauses until quiet |
| Stop | Click Nest again |

Set **Channel step** in the VFO box first. Only one heavy radio job runs at a time (Nest may stop an active band/range/bookmark scan after confirm).

**SQL auto** sets OpenWebRX squelch from the stock S-meter and runs OpenWebRX’s built-in squelch scanner.

---

## Hardware gain

Explore → Receiver can expose RF / IF / tuner controls when Toolbox detects your SDR (RTL-SDR tuner, Airspy / HackRF / Lime stages, SDRplay LNA/IF, …).

- Writes into the active OpenWebRX **profile**.
- Needs **OpenWebRX Settings admin login** in the same browser (receiver Basic auth alone is not enough).
- Guests see a locked preview. Tested most on RTL-SDR; other types welcome feedback.

---

## Layout tips

- Drag box titles; resize edges.
- **Settings → Reset Explore layout** restores defaults.
- Untick unused Explore boxes under Settings to save CPU on a Pi.

Next: [Features](Features) · [Band survey & range](Band-Survey-and-Range) · [Raspberry Pi](Raspberry-Pi)
