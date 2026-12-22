# SatExpert Tactical SatCom Intelligence (TSI) v6

An AI Studio–integrated SatCom research and operations interface using a server-side Google Gemini API connection for troubleshooting guidance, report synthesis, and technical analysis.

**AI Studio project:** https://ai.studio/apps/ce04c73f-5124-4574-becc-0956dce1ac78

## Clone the repository

```bash
git clone https://github.com/piyyy314/313shia.git
cd 313shia
```

## Requirements

- Node.js 22 or later
- npm
- A Google AI Studio / Gemini API key for AI-backed actions

## Local setup

```bash
npm install
cp .env.example .env.local
```

Set `GEMINI_API_KEY` in `.env.local`. Keep this file local; never commit it or put the key in a browser-visible Vite variable.

## Run and validate

```bash
npm run dev
npm run lint
npm run build
npm start
```

The development server uses port 3000.

## Gemini integration

The Express server imports `@google/genai` and calls Gemini server-side using `process.env.GEMINI_API_KEY`. The current code uses the `gemini-3.8-flash` model for AI-backed actions. The Vite configuration does not intentionally inject the API key into the browser bundle.

## Telemetry and hardware scope

The current `read_terminal_sensors` tool returns the `telemetry` object supplied by the caller. A physical VSAT terminal sensor adapter was not found in the reviewed server route. Treat SNR, packet-loss, BUC temperature, orbital overlays, and other values as caller-supplied or simulated unless a real, authenticated hardware source is connected and its provenance is shown.

## Security status

**Lab-only until the API is hardened.** The current server binds to `0.0.0.0` and exposes `POST /api/gemini/action` without caller authentication or rate limiting; it also accepts large JSON bodies. Do not expose this service to an untrusted network or public deployment until the controls in [issue #93](https://github.com/piyyy314/313shia/issues/93) are implemented and verified.

## Project status

This repository does not currently include a root LICENSE file or a standard CI workflow. Do not assume third-party reuse rights until a license is added.
