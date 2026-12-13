> **Credits:** **Fahham Bin Fayyaz**, developer at **BinFayyaz Devs**

# Water and Ice Transition

A full-screen elemental scene transition built with HTML5 Canvas, CSS `clip-path`, and vanilla JavaScript. A rising wave of water with bubbles and splash droplets reveals the next scene, then freezes into a procedural cracked ice sheet that shatters and falls away.

## Features

- **Animated Water Wave**: Dual-layer sinusoidal water surface with foam highlight, rising bubbles, and splash droplets synchronized with a dynamic `clip-path` wipe.
- **Procedural Shattering Ice**: Generates a jittered triangle mesh that freezes outward from a randomized crack origin, then fractures and tumbles downward with gravity and screen shake.
- **Multi-Input Controls**: Trigger transitions via click/tap, mouse wheel scroll, touch swipe, or keyboard (`Space`, `Enter`, `ArrowDown`, `ArrowRight`, `PageDown`), plus an initial auto-play preview.
- **Adaptive HUD**: Updates HUD text contrast dynamically per scene and includes progress indicator dots.
- **Accessibility**: Falls back to a smooth opacity fade when `prefers-reduced-motion` is enabled.

## Project Structure

```text
.
├── index.html
└── README.md
```

## Run Locally

Open `index.html` directly in any modern browser, or serve the folder with any static server:

```bash
npx serve .
```

## Deploy to Vercel

This project is ready for zero-config static deployment on Vercel (`index.html` at the repository root):

1. Import this repository in [Vercel](https://vercel.com/new).
2. Keep the default settings (**Framework Preset:** `Other`, **Output Directory:** `.`).
3. Click **Deploy**.
