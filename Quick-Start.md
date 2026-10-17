# Quick start — first band survey in minutes

**Keywords:** openwebrx toolbox quick start, first band survey, how to use openwebrx plugin, scan ham bands web sdr

1. **Install** ([Install](Install)) and hard-refresh (**Ctrl+Shift+R**).
2. Open the **receiver** page (waterfall + profile list), not a map-only hub.
3. Click **Toolbox** in the top bar (between Help and Status). Fallback: **TB** on the frequency bar.
4. **Settings → Check install** — aim for green.
5. Open the **Bands** tab. Tick a few profiles you care about (or a preset: Air, FM, HF, …).
6. Press **Scan bands** (or **Fresh scan** to clear old peaks first).
7. Watch **Peaks** fill; stop with **Stop**. Optionally auto-bookmark qualified peaks.
8. Open **Explore** to tune a peak, watch the **S-meter**, try **Jump loudest** on a narrow band.

### Useful first settings

- **Visible tabs** — hide Analyzer / Identify if you want a quieter UI (especially on a Pi).
- **Raspberry Pi / low power** — experimental lean preset; [feedback welcome](Raspberry-Pi).
- **Public / shared receiver** — if this radio is on the internet, configure the visitor allowlist ([Public receivers](Public-Receivers)).

### What Toolbox does *not* do

- It does **not** replace OpenWebRX+ or talk to USB SDR hardware directly.
- It does **not** transmit.
- **S-meter calibration** only affects **Toolbox** meters — not OpenWebRX’s built-in meter ([S-meter calibration](S-Meter-Calibration)).

Next: [Features](Features) · [Explore](Explore) · [FAQ](FAQ)
