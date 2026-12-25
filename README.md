# J.A.R.V.I.S. Holographic Neural Matrix (Standalone PWA)

Single-file, zero-backend Progressive Web App (`jarvis_ai.html`) built for ChromeOS.

## Direct Download
- Download `jarvis_ai.html` directly from the **v1.0.0 Release** assets or click `jarvis_ai.html` → **Download raw file**.

## Install on ChromeOS
1. Open the downloaded `jarvis_ai.html` in Chrome.
2. Click Chrome's **⋮ menu → Cast, save, and share → Create shortcut…** (or **More tools → Create shortcut…**).
3. Check **Open as window** and click **Create**.
4. Paste your Gemini API key into the top bar once — it saves persistently in `localStorage` (`jarvis_gemini_key`) for `gemini-3.5-flash-lite`.

## Features Included
- Exact original holographic amber-gold HUD & Three.js WebGL core
- Voice-reactive central core driven by `SpeechSynthesisUtterance.onboundary` + multi-harmonic formant modulation
- Live Screen Vision (`getDisplayMedia`, mini PiP preview thumbnail, automatic JPEG frame attachment)
- British J.A.R.V.I.S. voice (`en-GB`, `rate: 1.02`, `pitch: 0.90`), barge-in interruption, and Web Audio API telemetry chimes
- Claude-style `<thinking>` / `<response>` parsing with collapsible **Reasoning Trace**
- Interactive **Artifacts** workspace (`Copy`, `Download .md`, `Table Preview`, sandboxed `Run Live HTML/JS`)
- Persistent **Neural Vault** memory (`jarvis_memory` in `localStorage`)
- App Launcher & macros (`"Open YouTube and Docs"`, `"Engage Study Mode"`, `"Daily Briefing"`)
