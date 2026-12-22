<div align="center">

# ⌁ 313SHIA // SATEXPERT TACTICAL INTELLIGENCE

**SATCOM WORKFLOWS · AI-ASSISTED ANALYSIS · SECURITY RESEARCH**

[![Node.js 22+](https://img.shields.io/badge/Node.js-22%2B-339933.svg?style=for-the-badge&logo=nodedotjs)](https://nodejs.org/)
[![React 19](https://img.shields.io/badge/React-19-61dafb.svg?style=for-the-badge&logo=react)](https://react.dev/)
[![Vite 8](https://img.shields.io/badge/Vite-8-646cff.svg?style=for-the-badge&logo=vite)](https://vite.dev/)
[![TypeScript 5.7](https://img.shields.io/badge/TypeScript-5.7-3178c6.svg?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)

*A full-stack AI Studio workspace with a React/Vite client and server-side Gemini integration for SATCOM troubleshooting guidance and report synthesis.*

**Repository controls:** no root LICENSE file or standard CI workflow is present. The API key remains server-side; the current API route still requires authentication, rate limiting, and request-size hardening before public deployment.

</div>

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
