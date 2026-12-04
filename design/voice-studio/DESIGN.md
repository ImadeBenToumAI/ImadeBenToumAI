# Voice studio — DESIGN.md

The voice studio is where teams build, test and monitor ToumAI voices and voice agents (AgentiCX, TTS, ASR) in Darija, Arabic, French, Tamazight and Tashelhit. Every screen follows the Tessera design system (https://claude.ai/artifact/RNTQraMgJ5NaHJmJGBAnEt). Never write a hex value in a component.

## Context: Voice AI

| Setting | Choice |
|---|---|
| Ground | Light for the studio and analytics; Dark allowed for the live-call wallboard |
| Density | Comfortable in the studio, Compact on the wallboard |
| Display face | `display` for screen titles and KPI values |
| Data face | `mono` for timecodes (`timecode` style), voice IDs and model aliases (`TTS_TOUM1`) |
| Voice layer | Lead: waveforms, speaking state, live transcripts and AI-written text use `voice`, `voice-soft`, `voice-strong` |
| Motion | One: the live waveform or the pulsing `voice` dot, off under `prefers-reduced-motion` |

## Brand

Brand colour: Tessera's default skin unless the studio gets its own colour (to confirm). `voice` stays the HolistiCX blue: users must always see what the AI said or did, and nothing else may use that colour.

## Rules for this product

- Scripts on one line: Latin in `body`, Arabic and Darija in `body-ar` / `heading-ar` with `dir="rtl"` on the element. Tifinagh needs Noto Sans Tifinagh as a fallback (Readex Pro has none).
- Audio controls are 44px targets with visible play, pause and position. A transcript line links to its timecode.
- Comparisons between voices are blind by default (A / B), and the verdict is shown only after the listener answers.
- Model and vendor names never appear: only ToumAI aliases.
- Sentiment uses `sentiment-positive`, `sentiment-neutral`, `sentiment-negative` (blue / grey / orange), never green and red.

## Screens that define the studio

1. Voices: each voice as a card with a play button, language tags and its quality score; a card opens its versions.
2. Text to speech: text box with script detection, voice picker, a generated waveform and download.
3. A/B listening test: two clips, a choice, then the result and the running score.
4. Live calls: the wallboard with active calls, the speaking state per call and escalations.
5. Transcripts: the call's waveform above, speaker turns below, AI summary on `voice-soft`.
