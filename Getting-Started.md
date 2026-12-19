# Getting Started

## Requirements

- Node.js 24, matching `.node-version`
- npm
- A Gemini API key for live pattern parsing
- A browser

A Gemini key and database are not needed for unit tests.

## Install and run

At the repository root, create `.env`:

```text
GEMINI_API_KEY=your-key-here
```

Start the backend:

```bash
npm install
npm run build
npm start
```

In another terminal, start the frontend:

```bash
cd frontend
npm install
npm run dev
```

Open `http://localhost:5173`. The frontend normally calls the backend at
`http://localhost:3001`.

Keep API keys, database URLs, and private configuration out of Git. A key
already exported in the shell takes priority over `.env`.

## Before your first pull request

Read [Contributing to gaugeCalc](https://github.com/ARayneStovall/gauge-calc/blob/main/CONTRIBUTING.md),
comment on the issue, and use the CI checks in [Testing](Testing).

## Pattern PDFs

Use a pattern PDF you downloaded yourself. Never commit it to the repository:
designers hold the copyright, and pattern PDFs may contain personal or
commercially sensitive material.

For the full local setup, sample-pattern folders, scripts, and database setup,
see [docs/development.md](https://github.com/ARayneStovall/gauge-calc/blob/main/docs/development.md).
