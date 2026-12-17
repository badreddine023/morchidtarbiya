# Morchid Tarbiya

An Arabic educational web application for guided study, question practice, learning theory, and adaptive review.

## Project status
The application is a browser-first educational project with static content, study flows, classification data, and a local development server. Adaptive review and misconception-focused features are being developed incrementally.

## Local development
```bash
git clone https://github.com/badreddine023/morchidtarbiya.git
cd morchidtarbiya
npm install
npm run check
npm run build
npm run dev
```
`npm run check` validates content data. `npm run build` prepares distributable files.

## Repository structure
- `app.js` and `styles.css` — application behavior and presentation
- `data.js`, `deep-content.js`, and related files — learning content
- `check-content.mjs` — content validation
- `build.mjs` — build process
- `CONTENT-SOURCES.md` — content provenance
- `QCM-CLASSIFICATION.md` — question classification reference
- `server.mjs` — local development server

## Contributions
Keep educational content traceable to its source, preserve Arabic text accurately, validate new data structures, and explain learning-behavior changes in the pull request.
