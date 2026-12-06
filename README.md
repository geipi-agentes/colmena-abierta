# Colmena Abierta

Open agentic network of the **JP Agentes IA** hive — entry for the
[Open Agentic Web Challenge](https://cognizant-agenticweb.devpost.com/) (Cognizant AI Lab,
deadline **January 11, 2027**).

This site publishes a portable multi-agent network following the
[Worldwide Agentic Web MVP Profile 0.3](https://github.com/cognizant-ai-labs/agentic-web):
a data-only Neuro SAN network definition, a static `agent-manifest.json`, a peer link map, and
CORS-enabled static hosting. A normal browser runs the network; no server-side agent runtime.

## Public artifacts

| File | Purpose |
|---|---|
| `agent-manifest.json` | Site metadata, default LLM router (publisher-funded free inference), peer policy, and the `colmena` network entry |
| `colmena.network.json` | The resolved network definition: front agent + 4 internal agents with JSON Schema inputs |
| `links.json` | Peer-network link map: publishes the second origin (`colmena-par`); any peer load still requires explicit user consent in the browser |

## The `colmena` network

| Agent | Role | Grounded capability |
|---|---|---|
| `colmena_front` | Entry point, language detection (es/en), delegation | — |
| `reservas_jp` | Tour services, prices, booking flow (hands off to Cal.com) | `servicios_catalogo` site action |
| `guia_faq` | Medellin travel guide FAQ | `guia_notas` site action |
| `colmena_salud` | Network and hive health report | `hive_health` site action (MVP check 3) |
| `cazador_free` | How this runs on free infrastructure | `free_providers` site action |

Rules baked into the network: prices and availability come from tool results only (never from
model memory), no invented statistics, no client personal data, private context deny-by-default.

## Status (week 1)

- [x] Spec digested (`MVP Profile 0.3`, 518 lines)
- [x] Skeleton artifacts drafted (this repo)
- [x] Network validated by the nsDeploy build (`colmena.hocon` -> `dist/`, rejects non-conforming HOCon)
- [x] nsDeploy browser runtime integrated as a static bundle (`dist/`)
- [x] Published on Cloudflare Workers: <https://colmena-abierta.nekodex1980.workers.dev/> (browser runtime verified: UI boots, 4 site actions connected)
- [x] Second origin for the cross-site interoperability check: <https://colmena-par.nekodex1980.workers.dev/> (same `colmena` network, cross-linked via `links.json`)
- [x] Default BYOK router: Groq free tier (`openai/gpt-oss-120b` via `https://api.groq.com/openai/v1`, the runtime preset; browser-verified agent turns on 2026-12-06 — front agent delegated to internal agents and site actions executed, trace in the Developer panel; the visitor pastes their own free key — no publisher key is embedded). Discarded after browser tests: CrowLLM (no browser CORS) and the Gemini OpenAI-compatible endpoint (plain fetch returns 200, but the LangChain/OpenAI SDK `x-stainless-*` headers fail its CORS preflight). Caveat: Groq free TPM (8,000/min) can starve long multi-agent turns. The 4 site actions resolve automatically to this origin via `links.json` (no manual URL prompt)

## License

Apache License 2.0 - see `LICENSE`. Third-party components (nsDeploy runtime, the Agentic Web
spec) are credited in `THIRD-PARTY-NOTICES.md`.

Agent instructions are public by design per the MVP profile.
