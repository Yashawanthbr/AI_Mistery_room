# AI Mystery Room

A fictional detective game built with React, TypeScript, Express, MongoDB and Gemini. The server owns the answer and returns it only after a player solves the case or uses all three attempts. A deterministic demo case is used when `GEMINI_API_KEY` is blank, so the gameplay can be explored without an AI call.

## Prerequisites

- Node.js LTS and npm
- MongoDB running locally, or an Atlas connection string for persistent case storage (optional for trying the local demo)
- A Gemini API key for AI-generated case text (optional for the demo case)

## Setup

1. From the repository root, install dependencies: `npm install`.
2. Copy `server/.env.example` to `server/.env`. Set `MONGODB_URI`, and set `GEMINI_API_KEY` to enable generated cases. The configured model IDs must be available to your Gemini account and support structured output.
3. Copy `client/.env.example` to `client/.env` if the API is not at `http://localhost:4000/api`.
4. Start MongoDB using your local service or Atlas URI if you want cases to survive server restarts. Without MongoDB, the API uses temporary in-memory storage.
5. Start both apps from the repository root with `npm run dev` (or run `npm run dev -w server` and `npm run dev -w client` in separate terminals). In development, if MongoDB is unavailable the API starts with temporary in-memory storage so the demo case can still be played; cases will be lost when the API restarts. Connect MongoDB for persistent cases.
6. Open http://localhost:5173. The API health endpoint is http://localhost:4000/api/health.

## Checks

Run `npm run typecheck`, `npm run lint`, `npm test`, and `npm run build` from the root. Standard tests use local fixtures; no live Gemini request is needed. Live AI generation requires a valid server key and supported model. Without MongoDB, cases remain available only while the API process is running.

## Configuration and behavior

See `server/.env.example` for server settings and `client/.env.example` for the public API URL. Gemini credentials remain in the server environment. Prompt text is not returned from the public case API. When Gemini image generation is available, an image is stored on the server under a random asset ID and served through a validated media route. Image failure falls back to a labeled text description.

Cases and guest progress are stored in MongoDB. The MVP has no cleanup worker yet; local development data requires manual cleanup. Use only fictional scenarios. Inputs are sent to Gemini when AI generation is enabled and cases may remain stored for gameplay.

## Known limitations

- Gemini structured text and image generation are integrated; provider model availability and live generation have not been verified against an account.
- Automated tests currently cover core request and generated-case validation only; full API isolation, attempt concurrency, media traversal, and browser interaction coverage still need implementation.
- Generated CCTV is a labeled visual reconstruction, not a video recording.
- The interface currently filters evidence between all items and documents only.
- Automatic retention cleanup, case restart, share controls, focus trapping in dialogs, and end-to-end test coverage remain to be completed.
