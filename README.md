# Dreamify Studio
A private browser-based photo and video dreamy effect editor. Requires Node.js 18+ (20+ recommended).

## Run locally
Open this folder in VS Code and run `npm install` then `npm run dev`. Open the localhost URL printed by Vite.

## Deploy
Run `npm run build`. Deploy the `dist` directory to Cloudflare Pages (build command: npm run build; output: dist). No backend or API key needed.

## Limitations
Video export records the processed canvas in real time at 30 fps; keep the tab active. MP4 or WebM depends on browser MediaRecorder support. Audio is included when the browser exposes an audio track through video captureStream; otherwise export may be silent. Chrome/Edge desktop recommended. Large files may be slow. Photo export supports PNG and JPEG. Effects are non-generative filters and do not alter facial geometry. Browser decoding determines supported input formats.
