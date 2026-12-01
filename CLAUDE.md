# THE 15 PROJECT — notes for Claude

Static PWA + Vercel serverless functions. No build step: deploy the folder as-is.

- Live: https://the-15-project.vercel.app (Vercel project linked to the GitHub repo; every push to the default branch redeploys).
- Owner: Royi Berkovitz / The Design Guy LLC.

## Structure
- `index.html` — the whole app (UI + logic). `support.js` is its runtime; do not edit.
- `sw.js`, `manifest.webmanifest` — PWA (caches static assets only, never user data).
- `api/` — Vercel functions: `voice.js`, `transcribe.js`, `onboard.js`, `playlists.js`, `recipe.js`.
- `callback/index.html` + `vercel.json` rewrite — Spotify OAuth redirect (`/callback`).
- `exercises/` (man) and `exercises/woman/` — 1:1 exercise photos, `<exercise-id>.png`. `rest-*.png` = rest screens.
- `hero/` — hero videos (`hero-man-1..4.mp4`, `hero-woman-1..4.mp4`, `onboarding.mp4`) and `hero/done/` (session-complete images).
- `brand/` — logos, favicon, PWA icons, muscle-map SVGs, camera guide SVGs.
- `recipes/` — `recipes.json` + 1:1 and 9:16 images.
- `about.md`, `terms.md` — page copy loaded at runtime.
- `home.html`, `privacy.html`, `terms.html` + `legal.css` — public pages at /home, /privacy, /terms for Google OAuth verification (Branding: home page = /home). `terms.html` is generated from `terms.md`; regenerate it when the terms change. Keep the app name on /home exactly "THE 15 PROJECT" (must match the consent screen).

## Environment variables (Vercel → Settings → Environment Variables)
- `OPENAI_API_KEY` (required for voice, onboarding chat, playlists AI)
- `APP_TOKEN` (optional), `VOICE_MODEL` (optional)
Redeploy after changing them.

## Client IDs (public, in index.html)
- Spotify `SP_ID` — redirect URIs `https://the-15-project.vercel.app/callback` and `https://www.the15project.app/callback` (register both in the Spotify dashboard).
- Google Drive `G_ID` — OAuth client in its own Google Cloud project `the15project` (Drive API + Picker API enabled). Authorized JS origins `https://www.the15project.app` and `https://the15project.app`, scope `drive.file`, popup token flow (no redirect URIs).

## Known temporary setting
- The opening splash currently plays on every load (set for screen recording). Normal rule: once per 30 minutes per device, mobile only.

## Workflow
- Keep file names stable; image paths are built from exercise ids.
- Commit, push, Vercel deploys. Test camera/mic/Spotify/Drive on the live HTTPS domain only.
