# 🪜 Ladders & Slides — Real-Time Multiplayer & AI Board Game (PWA)

![HTML5 Canvas](https://img.shields.io/badge/HTML5-Canvas-E34F26?style=flat&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?style=flat&logo=javascript&logoColor=black)
![WebRTC](https://img.shields.io/badge/Multiplayer-WebRTC%20P2P-10B981?style=flat)
![PWA Ready](https://img.shields.io/badge/PWA-Installable-38BDF8?style=flat)
![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)

A responsive, zero-backend **Ladders & Slides** Progressive Web App (PWA) supporting **2–6 player real-time WebRTC P2P multiplayer**, **AI Bot practice mode**, and **dynamically generated square boards from 49 (7×7) up to 400 (20×20) squares**.

> **Live Demo:** `https://minsarapiyumal.github.io/ladders-and-slides/`  
> **1-Click Download:** Click the **Install App / Download** button in the top bar of the live app, or download the latest ZIP from **Releases**.

---

## ✨ Key Features

- **Dynamic Square Boards (49 – 400 Squares):** Choose across 4 categories — Quick (`49, 64, 81`), Classic (`100, 121, 144, 169`), Large (`196, 225, 256`), and Mega (`289, 324, 361, 400`).
- **Deterministic Procedural Board Generation:** Uses a seeded PRNG (`Mulberry32`) to generate balanced, non-overlapping ladders and slides with clear endpoint markers so all online players share the exact same board by syncing only the seed.
- **3 Game Modes:**
  - **Practice vs Bot:** Solo play against 1–5 AI bots with configurable turn speeds (Normal / Fast / Turbo).
  - **Online / Wi-Fi Multiplayer (2–6 Players):** Host creates a Room Code and friends join over Wi-Fi or mobile data via PeerJS WebRTC DataChannels.
  - **Local Pass & Play (2–6 Players):** Offline multiplayer on a single device.
- **3D Animated Dice & Smooth Canvas Rendering:** CSS 3D cube dice (1–6), HiDPI HTML5 `<canvas>` rendering, zoom/pan camera with Auto-Follow for large boards, and synthesized Web Audio API sound effects.
- **Installable PWA:** Includes `manifest.json`, `sw.js` Service Worker, and app icons for 1-click installation on Android, iOS, Windows, and macOS.

---

## 🛠️ Tech Stack & Engineering Highlights

| Area | Implementation |
| --- | --- |
| **Rendering** | High-DPI HTML5 `<canvas>` with boustrophedon (zig-zag) coordinate mapping, Bezier slides, and zoom/pan matrix transforms |
| **Networking** | PeerJS (WebRTC P2P DataChannels) with host-authoritative turn synchronization and double-roll protection |
| **Procedural Gen** | Seeded `Mulberry32` PRNG enforcing strict graph invariants (no cycles, no shared endpoints, row-span bounds) |
| **Audio & Animation** | Web Audio API procedural sound synthesis + `requestAnimationFrame` cubic-eased token movement with session-ID cancellation guards |
| **PWA** | Web App Manifest + Cache-First Service Worker (`sw.js`) + `beforeinstallprompt` 1-click install flow |

---

## 🚀 Run Locally

1. Download or clone this repository:
   ```bash
   git clone https://github.com/<YOUR_GITHUB_USERNAME>/ladders-and-slides.git
   ```
2. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari) — no build step or server required.

---

## 📄 License

Distributed under the MIT License. See `LICENSE` for details.
