# FAQ — OpenWebRX Toolbox

**Keywords:** openwebrx toolbox faq, band survey vs toolbox, does toolbox work with rtl-sdr, kiwi sdr alternative plugin, is openwebrx toolbox free

### Is Toolbox free?

Yes — **MIT** licensed. Source on [GitHub](https://github.com/G4EA5/openwebrx-toolbox).

### Does it work with vanilla OpenWebRX?

No. You need **OpenWebRX+** (plugins API). Vanilla OpenWebRX cannot `Plugins.load`.

### Does it work with RTL-SDR / HackRF / Airspy / Lime / SDRplay?

Yes, **if** OpenWebRX+ already runs that radio with profiles + waterfall. Toolbox does not drive USB itself. See [SDR-Hardware](SDR-Hardware).

### Is this a KiwiSDR extension?

No — it is an **OpenWebRX+** receiver plugin. Same hobby niche (browser SDR), different stack.

### Band Survey vs Toolbox?

**Toolbox** is the new name and plugin id (`toolbox`). It includes Band Survey and much more (Explore, Identify, Watch, More, …). Do not load both.

### Will S-meter calibration break OpenWebRX’s meter?

No. Calibration only affects **Toolbox** Explore/Identify displays. Stock meter and squelch math stay on the raw OpenWebRX reading. [Details](S-Meter-Calibration).

### Does Toolbox transmit?

**Never.** TX-capable SDRs used for calibration must be driven from their own host software into an attenuator.

### Can I run it on a Raspberry Pi?

As the **radio host**: yes. As the **browser on the Pi**: usable with the low-power preset and lean Extras. [Raspberry-Pi](Raspberry-Pi).

### Where is data stored?

Mostly in **this browser** (`localStorage`). Export/import where available. Not a server-side database inside OpenWebRX.

### How do I get help?

In-panel Help, [Troubleshooting](Troubleshooting), [GitHub issues](https://github.com/G4EA5/openwebrx-toolbox/issues), [OpenWebRX+ forum](https://groups.io/g/openwebrx).

### Is Identify / STT / LLM for surveillance?

No — optional DIY hooks for **your** lawful test services. You are responsible for local law. [Legal](Legal).
