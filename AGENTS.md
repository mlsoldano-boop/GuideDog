# AGENTS.md

## Cursor Cloud specific instructions

### Project overview

GuideDog is an accessibility web app ("Hear where people are.") that uses a device camera to detect people via the EyePop.ai cloud API and announces their positions via Speech Synthesis. It consists of:

- **Backend**: Node.js + Express server at `server/index.js` (serves static frontend + exposes `POST /api/infer`)
- **Frontend**: Vanilla HTML/CSS/JS in `public/` (no build step)

### Running the application

1. Install dependencies: `npm install` in both `/workspace` and `/workspace/server`
2. Copy `.env.example` to `server/.env` and fill in valid `EYEPOP_SECRET_KEY` and `EYEPOP_POP_ID`
3. Start dev server: `cd server && npm run dev` — runs on port 5173 by default

### Key caveats

- The server **will not start** without valid EyePop.ai credentials. It calls `await connectDetect()` at the top level during module load, so if the API key is missing or invalid, the process exits with code 1 before Express begins listening.
- There is **no build step** — the frontend is plain JS/HTML/CSS served statically by Express.
- There are **no automated tests** in this repository (no test framework, no test scripts).
- There is **no linter configuration** in this repository (no ESLint, Prettier, etc.).
- The `EYEPOP_SECRET_KEY` and `EYEPOP_POP_ID` environment secrets must be added to the Cursor Cloud secrets before the server can start successfully.
