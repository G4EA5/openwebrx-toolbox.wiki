# SDR hardware with OpenWebRX Toolbox

**Keywords:** rtl-sdr openwebrx plugin, hackrf openwebrx+, airspy openwebrx, sdrplay rsp openwebrx, limesdr soapy, plutosdr web sdr, soapy connector, rtl2832u waterfall survey

Toolbox is an **OpenWebRX+ browser plugin**. It does **not** open `/dev/hackrf0`, run `hackrf_sweep`, or talk to Soapy/USB itself.

| Layer | Role |
| --- | --- |
| Your SDR | Owned by OpenWebRX+ / SoapySDR / connectors |
| OpenWebRX+ receiver page | Profiles, waterfall FFT, tune / profile hop |
| Toolbox | Reads waterfall, switches profiles, bookmarks in **this browser** |

If OpenWebRX already shows a normal **waterfall** and **SDR profile list** for that radio, Toolbox can survey it — same path for HackRF, RTL-SDR, Airspy, Lime, SDRplay, and friends.

---

## Devices people use (OpenWebRX profile kinds)

| Family | Typical profile ids | Notes for Toolbox users |
| --- | --- | --- |
| **RTL-SDR** / RTL2832U | `rtl_sdr`, `rtl_sdr_soapy`, `rtl_tcp` | Most common Pi stick; large gain vs frequency swings; HF often needs upconverter or direct sampling |
| **Airspy** R2 / Mini | `airspy` | Wide VHF/UHF; discrete gain stages — recalibrate S-meter after gain changes |
| **Airspy HF+** | `airspyhf` | HF / lower VHF specialist |
| **SDRplay** RSP1A / RSPdx | `sdrplay` | Broad coverage; IF / GR tables; calibrate per profile |
| **HackRF One** | `hackrf` | Wideband RX (and TX elsewhere); good cal *source* into an attenuator, never unprotected into RX |
| **LimeSDR** / Mini | `lime_soapy` | Soapy wideband; multi-gain |
| **Other Soapy** | `soapy_connector`, Pluto, bladeRF, USRP, … | Treat as non-flat; multi-point S-meter cal recommended |

Vanilla OpenWebRX (no `+`) **cannot** load this plugin.

---

## Practical rules

1. **Profiles must cover the MHz you scan** — Range / Explore / Analyzer only hop where profiles allow.
2. **Bandwidth comes from OpenWebRX** (`window.bandwidth`).
3. **Presets** (Air, FM, …) match common profile name patterns; custom names still work if you tick bands manually.
4. **Hardware gain** from Explore → Receiver writes the active profile (needs Settings admin login). Tested most on RTL-SDR.
5. **Analyzer** is relative waterfall power — not a dedicated HackRF sweep product ([separate visualizer](https://github.com/G4EA5/hackrf_sweep_visualizer_v1)).
6. **S-meter calibration** is Toolbox-display-only — [S-Meter-Calibration](S-Meter-Calibration).

---

## Suggested calibration frequencies

Quiet spots you actually use, same known dBm at the connector:

| Band | Example MHz |
| --- | --- |
| HF 40 m | 7.100 |
| HF 20 m | 14.200 |
| 6 m | 51.000 |
| 2 m | 145.500 |
| 70 cm | 433.500 |
| 23 cm | 1296.000 |

Minimal VHF/UHF set: **145.5 + 433.5**. All-band public RX: **HF + 2 m + 70 cm**.

Next: [Install](Install) · [Raspberry Pi](Raspberry-Pi) · [Explore](Explore)
