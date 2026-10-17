# S-meter calibration (Toolbox meters only)

**Keywords:** s-meter calibration openwebrx, calibrate sdr s-meter, rtl-sdr s9, multi frequency gain calibration, dBm offset, explore s-meter

OpenWebRX’s built-in S-meter is usually **relative** (louder / quieter), not true dBm. Toolbox can store a **multi-frequency offset** so **Explore / Identify** meters read closer to a known injection level.

---

## Critical: what calibration does *not* touch

| Affected | Not affected |
| --- | --- |
| Toolbox Explore analogue + digital meters | OpenWebRX stock S-meter UI |
| Identify compact S-meter LCD | `window.smeter_level` |
| Calibrate dialog “shown” reading | `getLogSmeterValue` |
| | OpenWebRX squelch scale / auto-SQL math |

Calibration **never transmits**, never rewrites the stock meter, and never wraps OpenWebRX’s meter functions. Squelch-open checks and recording gates that must match OpenWebRX still use the **stock** reading.

---

## Why several frequencies?

SDR front ends are not flat. Gain vs frequency differs by device:

| SDR (typical OpenWebRX profile) | What to expect |
| --- | --- |
| **RTL-SDR** (`rtl_sdr`) | Largest HF↔VHF↔UHF swings; AGC / gain slider matter |
| **Airspy** / **HF+** | Flatter; still recalibrate after gain steps |
| **SDRplay** | IF filters + gain reduction; calibrate per profile window |
| **HackRF / Lime / Pluto / Soapy** | Wideband multi-stage gain tables |

**Best practice:** capture **3–5 points** (e.g. 7.1, 14.2, 145.5, 433.5, optionally 1296 MHz) with the **same known dBm at the SDR connector**. Toolbox **interpolates** between points as you tune.

Full per-device guide is inside **Settings → S-meter calibrate** (in-app dialog).

---

## Safety

**RF damage risk.** Never inject a hot TX or strong sig-gen into the SDR antenna port. Use a **strong attenuator** (or coupler / dummy-load tap), start very weak, raise slowly. Enter the level **after** attenuation.

---

## How to capture a point

1. Settings → **S-meter calibrate** → Calibrate…
2. Protect the radio; inject CW at a known level.
3. Tune Explore onto the tone; leave normal RF gain for that band.
4. Enter known dBm (or S9 → −73 helper) → **Capture & apply**.
5. Repeat on other bands. **Clear all** removes points.

Points live in **this browser** only. Change gain, SDR, or profile → recalibrate.

See also: [SDR hardware](SDR-Hardware) · [Explore](Explore)
