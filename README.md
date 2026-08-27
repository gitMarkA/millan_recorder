# Deck — a tiny screen recorder

A single-page, browser-based screen recorder with pause/resume, built with
plain HTML/CSS/JS — no frameworks, no build step, no backend.

**Live demo:** deploy it yourself in under a minute (steps below).

## Features

- 🎥 Record your screen, a window, or a browser tab
- ⏸️ Pause and ▶️ resume mid-recording
- 🔊 Optional system/tab audio and microphone audio
- ⏱️ Live timer while recording
- 📼 Instant preview + download as `.webm` when you stop
- 🪶 Very low memory footprint — no video is buffered in JavaScript;
  the browser's native `MediaRecorder` does the encoding, and recorded
  chunks are streamed straight into a `Blob` rather than held in memory
  as raw frames
- 🔒 100% client-side — nothing is uploaded or stored anywhere; the video
  never leaves your machine until you choose to download it

## Why it's lightweight

Most "screen recorder" web apps either use a heavy JS video-processing
library or send your screen to a server. This one doesn't do either:

- Capture uses the browser's native [`getDisplayMedia`](https://developer.mozilla.org/en-US/docs/Web/API/MediaDevices/getDisplayMedia) API
- Encoding uses the native [`MediaRecorder`](https://developer.mozilla.org/en-US/docs/Web/API/MediaRecorder) API (hardware-accelerated where available)
- Data is collected in 1-second chunks and only assembled into a final
  file when you stop — so memory use grows with recording *length*
  gracefully, rather than holding a huge buffer of raw uncompressed video
- There are zero external dependencies: one HTML file, inline CSS, inline JS

## Run it locally

Just open `index.html` in a browser (Chrome, Edge, or Firefox recommended —
screen capture support varies by browser). No server required, though some
browsers require serving over `http://localhost` or `https://` rather than
`file://` for permissions to work — if that happens, run:

```bash
python3 -m http.server 8000
```

and open `http://localhost:8000`.

## Deploy to GitHub Pages

1. Create a new GitHub repository (e.g. `screen-recorder`).
2. Add `index.html` (and this `README.md`) to the repo and push:
   ```bash
   git init
   git add .
   git commit -m "Initial commit: screen recorder"
   git branch -M main
   git remote add origin https://github.com/<your-username>/<your-repo>.git
   git push -u origin main
   ```
3. In your repo on GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`,
   pick the `main` branch and `/ (root)` folder, then **Save**.
5. Wait a minute, then visit:
   `https://<your-username>.github.io/<your-repo>/`

That's it — no build step, no CI needed.

## Browser support & permissions

- Requires a Chromium-based browser (Chrome, Edge, Brave) or Firefox with
  screen-capture support. Safari's support is limited/inconsistent.
- The page must be served over `https://` (GitHub Pages does this
  automatically) or `http://localhost` — screen/mic capture is blocked on
  plain `http://`.
- The browser will always show its own native "share your screen" and
  "you are sharing your screen" indicators — this app cannot and does not
  bypass that, by design (it's a browser security feature).

## File output

Recordings are saved as `.webm` (VP9/VP8 + Opus), which is natively
supported by all major browsers and easily converted with tools like
`ffmpeg` if you need `.mp4`:

```bash
ffmpeg -i recording.webm recording.mp4
```

## License

MIT — do whatever you'd like with it.
