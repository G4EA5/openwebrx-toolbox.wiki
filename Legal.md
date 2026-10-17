# Legal & responsible use

**Keywords:** ham radio ethics, lawful sdr listening, openwebrx identify llm, audio stt webhook responsibility

**Intended audience:** amateur (ham) radio operators and lawful hobby use on **your own** OpenWebRX+ receiver — surveys, bookmarks, station operation.

Toolbox is **not** intended for surveillance, unauthorised interception, or other nefarious use.

---

## Identify, LLM URL, and audio STT

Optional DIY hooks exist so you can test **your own** HTTP services (Whisper, Ollama, n8n, homelab scripts, …). **Extras are off by default** until you enable them and set a URL.

Built-in Identify heuristics guess signal **type** from the waterfall — not callsigns or message content by themselves.

---

## Your responsibility

Laws on **monitoring**, **recording**, and **decoding** vary by country. Cellular, encrypted, private, or some government / safety / aviation / maritime services may be restricted unless you are authorised.

**You** must know and follow the rules for your licence and receiver. This project does **not** provide legal advice.

Authors and distributors are **not responsible** for how you use Identify, decoders, STT, LLM URLs, or recorded audio. Use them only on equipment and frequencies you own or have **explicit permission** to test.

---

## S-meter calibration RF safety

Injecting RF into an SDR without attenuation can destroy the front end. Always attenuate; never hot-TX into the RX port. [S-Meter-Calibration](S-Meter-Calibration).

Repo README and in-panel Help repeat this notice next to LLM / STT boxes.
