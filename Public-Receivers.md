# Public & shared OpenWebRX receivers

**Keywords:** public openwebrx, shared websdr, visitor allowlist, openwebrx guest mode, internet sdr plugin safety

If your OpenWebRX+ site is on the **internet**, Toolbox can limit what **guests** see and do while you keep full control as admin.

---

## Modes (summary)

| Mode | Idea |
| --- | --- |
| **Own / home radio** | Full Toolbox; you trust the browsers that open it |
| **Soft public** | Settings tick: guests get safe defaults; admin browser may edit allowlist |
| **Hard public** | Host `toolbox.js`: `TOOLBOX_ALLOW_OWNER_OVERRIDE = false` (+ optional `TOOLBOX_PUBLIC_POLICY`) so every visitor is locked to the allowlist |

Configure **Public visitor allowlist** under Settings: tabs, Explore bands / MHz limits, scans, extras. Use **Allow all** / **Safe defaults** carefully on live sites.

---

## What guests typically should not get

Examples (your choice via allowlist): range scans that hop the whole spectrum, recording, import/export that rewrites shared state, changing Extras / layout, unrestricted Explore MHz.

Exact policy is yours — Toolbox only enforces what you configure.

---

## Tips for public Kiwi/OpenWebRX-style sites

- Prefer hard public on truly shared hosts.
- Document your rules for listeners.
- Keep Identify LLM / STT Extras **off** unless you operate a lawful DIY backend ([Legal](Legal)).
- Watch CPU: public + Analyzer + Identify live can be heavy — see [Raspberry Pi](Raspberry-Pi).

Repo README has the full public-policy reference. In-panel Help mirrors the same ideas.

Next: [Features](Features) · [Legal](Legal) · [Install](Install)
