# DeepGuard AI — Deepfake Detection System

A modern web application built with **Astro** and **Tailwind CSS v4** for analyzing images, videos, audio, and media URLs for deepfake manipulation.

## Features

- **Multi-Modal Analysis (`/detect`)**:
  - **Image**: Upload JPG/PNG files with detection for face swaps, GAN artifacts, and frequency-domain anomalies.
  - **Video**: Upload MP4/MOV clips with temporal drift and lip-sync/frequency signal breakdown.
  - **Audio**: Upload MP3/WAV files with voice-cloning, spectral anomaly, and pitch/prosody signal breakdown.
  - **URL**: Analyze remote media URLs with trusted-domain awareness and HTTPS/host checks.
- **Model Selection**: Switch between `FaceForensics++`, `DeepFake Detection Challenge`, `AudioDeepGuard v2`, and `Universal Ensemble`.
- **Report Export & AI Assistant**: Download text authenticity reports and ask follow-up questions in the built-in assistant widget.
- **One-Click Windows Launcher**: Start and stop the local dev server via `Start-Stop/Start-Website.bat` and `Start-Stop/Stop-Website.bat`.

## Tech Stack

- [Astro](https://astro.build/) (`^7.4.13`)
- [Tailwind CSS](https://tailwindcss.com/) (`^4.3.5` via `@tailwindcss/vite`)

## Project Structure

```text
├── Start-Stop/          # Windows .bat / .ps1 scripts to start and stop the dev server
├── docs/                # Design specification (DESIGN.md) and notes
├── sample/              # Sample images, audio, video, and URLs for testing /detect
├── scripts/             # Client-side helper scripts
├── src/
│   ├── assets/          # Static SVG assets
│   ├── components/      # Nav, Footer, ChatWidget, Welcome components
│   ├── layouts/         # Shared page layout
│   ├── pages/           # Astro routes (index, detect, features, how-it-works, pricing, about, auth)
│   └── styles/          # Global CSS & design tokens
├── astro.config.mjs
└── package.json
```

## Getting Started

### Prerequisites

- **Node.js** `>= 22.23.4`
- **Windows**: [Microsoft Visual C++ 2015–2022 Redistributable (x64)](https://aka.ms/vs/17/release/vc_redist.x64.exe) (required by Astro's native `satteri` dependency)

### Run Locally

```bash
npm install
npm run dev
```

Or on Windows, double-click `Start-Stop/Start-Website.bat` to launch the server at `http://localhost:4321/` and open it in your browser.

### Build for Production

```bash
npm run build
npm run preview
```

## Testing Samples

See [`sample/README.md`](sample/README.md) for ready-to-use test files covering the **Image**, **Video**, **Audio**, and **URL** tabs on `/detect`.
