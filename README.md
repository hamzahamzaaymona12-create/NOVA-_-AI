# NOVA AI

A responsive Arabic-first AI assistant starter with a Node/Express backend, SQLite accounts and conversation history, OpenAI Responses API chat, web search tool, image input, PDF/DOCX/TXT extraction, image generation, browser speech recognition/synthesis, and installable PWA shell.

## Requirements
- Node.js 20+
- An OpenAI API key with billing/API access. ChatGPT subscriptions and API billing are separate.

## Run locally
1. Install Node.js 20 or newer.
2. Extract this project folder.
3. Open a terminal in the folder and run `npm install`.
4. Copy `.env.example` to `.env`.
5. Put your API key in `.env` as `OPENAI_API_KEY=...`. Keep it secret; never put it in browser code.
6. Set `SESSION_SECRET` to a long random string. Check `OPENAI_MODEL` against models enabled for your API project.
7. Run `npm start` and open `http://localhost:3000`.

## Notes
- The chat, authentication, SQLite persistence, file parsing, and image generation routes are implemented. They require the server to be running and a valid API key for AI features.
- Image generation uses the Images API model configured in `src/server.js`; change it to a model available to your API project if necessary.
- Browser speech input depends on browser support and microphone permission. Browser speech output uses the device's installed voices. The `/api/speech` endpoint is an optional server TTS route.
- For production, use HTTPS, a strong secret, a persistent database and session store, backups, rate limiting, CSRF protection, account verification/password reset, logging/monitoring, upload malware scanning, and a privacy policy. Configure trusted proxy settings if deployed behind a reverse proxy.
- Do not expose the API key in frontend code or share it with anyone.
- The web app is a PWA shell; it is not yet a native Android APK. PWA installation requires HTTPS (except localhost).
