# TAPI — DESIGN.md

TAPI is ToumAI's API gateway: developers integrate speech, text and agent endpoints through keys, logs and docs. Every screen follows the Tessera design system (README and tokens: https://claude.ai/artifact/RNTQraMgJ5NaHJmJGBAnEt). Never write a hex value in a component: use the tokens named here.

## Context: Developer platform

| Setting | Choice |
|---|---|
| Ground | Dark by default (`data-theme="dark"`), Light available |
| Density | Compact: `row-compact`, `control-sm` |
| Display face | `sans` (`h1` for screen titles); `display` only on the marketing site |
| Data face | `mono`: keys, request IDs, endpoints, JSON, latencies (`data` style, tabular) |
| Voice layer | Marker: `voice` only on TTS/STT audio previews |
| Motion | State changes only |

## Brand

Brand colour: to confirm. Until then, Tessera's default skin (`brand` near-black in light, derived in dark). The brand fills the seven slots of the brand budget and nothing else.

## Rules for this product

- Everything a developer copies is in `mono` with a copy button. Secrets are masked by default (`tk_live_••••3f9a`) with a reveal control.
- Availability and latency are figures with their window: "99,93 % sur 30 jours", "p95 182 ms". Status adds a word to `positive`, `caution`, `critical`.
- Times are UTC in logs and incidents, with the local time on hover.
- Docs, API reference and the console share one navigation (`sidebar`) and one type scale, so a docs page looks like the screen it describes.
- Errors say what to do: "Clé révoquée : créez-en une nouvelle dans Clés API".

## Screens that define TAPI

1. Overview: first level shows requests today, error rate and p95 latency as `kpi` tiles, then the last incidents; details open in a side panel.
2. API keys: a compact table (name, prefix in `mono`, scope, last used); create and revoke behind a review step.
3. Logs: a dense `mono` table filterable by status and endpoint; a row opens the request and response JSON.
4. Usage and billing: characters and seconds per endpoint per day, one chart with `chart-1` for the current month.
5. Status: availability per region over 30 / 90 days, incidents with timestamps.
