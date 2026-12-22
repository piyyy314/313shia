<div align="center">

# ⌁ 313SHIA // SATEXPERT AI STUDIO

**SATCOM WORKFLOWS · POST-QUANTUM EXPERIMENTS · AI-ASSISTED ANALYSIS**

[![React 19](https://img.shields.io/badge/React-19-61dafb.svg?style=for-the-badge&logo=react)](https://react.dev/)
[![Vite 8](https://img.shields.io/badge/Vite-8-646cff.svg?style=for-the-badge&logo=vite)](https://vite.dev/)
[![TypeScript 5.7](https://img.shields.io/badge/TypeScript-5.7-3178c6.svg?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)

*A full-stack AI Studio workspace using a React/Vite client and a Node/Express server for SATCOM and cryptographic research workflows.*

**Repository controls:** no CI workflow or root license file is currently present. Do not interpret the stack badges as build validation or a license grant.

</div>

---

## Requirements

- Node.js 22 or later
- npm

## Local setup

```bash
git clone https://github.com/piyyy314/313shia.git
cd 313shia
npm install
```

Create a local environment file and keep it out of version control:

```bash
cp .env.example .env.local
# Set GEMINI_API_KEY in .env.local only when using the server-side AI route.
```

## Development

```bash
npm run dev
```

## Typecheck and build

```bash
npm run lint
npm run build
npm run start
```

## Security notes

- Never commit `.env.local`, API keys, tokens, or service credentials.
- Keep provider keys on the server; never expose them through Vite client variables.
- Treat simulated SATCOM, PQC, and telemetry output as research data, not certified operational evidence.
- Add a root license before redistributing this repository or its derivative code.
