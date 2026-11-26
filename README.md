<p align="center">
  <img src="docs/logo.png" alt="ORBIT logo" width="128" />
</p>

<h1 align="center">ORBIT — Dynamic Island for Desktop</h1>

<p align="center">
  A Dynamic Island-style, always-on-top status bar for Windows &amp; macOS.<br />
  Live Spotify &amp; YouTube lyrics, real-time notifications, Bluetooth battery telemetry, system usage, and a drag-and-drop clipboard shelf in one compact pill.
</p>

<p align="center">
  <a href="https://sh3hann.github.io/ORBIT-dynamic-Island/"><img alt="Live Website" src="https://img.shields.io/badge/Website-Live_Demo-22c55e?style=flat-square&logo=googlechrome&logoColor=white" /></a>
  <a href="https://github.com/Sh3hann/ORBIT-dynamic-Island/releases/latest"><img alt="Latest Release" src="https://img.shields.io/badge/Release-v1.0.0-3b82f6?style=flat-square&logo=github&logoColor=white" /></a>
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-f59e0b?style=flat-square" /></a>
  <img alt="Platform: Windows & macOS" src="https://img.shields.io/badge/Platform-Windows_10%2F11_%7C_macOS-1f2937?style=flat-square" />
</p>

<p align="center">
  <strong>Live Website &amp; Interactive Web Demo:</strong> <a href="https://sh3hann.github.io/ORBIT-dynamic-Island/">sh3hann.github.io/ORBIT-dynamic-Island</a>
</p>

---

## Screenshots

<table width="100%">
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/screenshot-1-system-usage.png" alt="ORBIT System Telemetry" width="100%" /><br />
      <sub><strong>Real-Time Hardware Telemetry</strong> — CPU cores, RAM, disk, network &amp; battery</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/screenshot-2-bluetooth-anc.png" alt="ORBIT Bluetooth & Audio Controls" width="100%" /><br />
      <sub><strong>Bluetooth &amp; Audio Pop-Up</strong> — Per-bud battery, ANC modes &amp; spatial controls</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <img src="docs/screenshots/screenshot-3-whatsapp-notifications.png" alt="ORBIT Live Notifications" width="100%" /><br />
      <sub><strong>Smart Notifications</strong> — Native Windows &amp; WhatsApp alerts with accent glow</sub>
    </td>
    <td width="50%" align="center">
      <img src="docs/screenshots/screenshot-4-settings-autostart.png" alt="ORBIT Settings & Auto-Start" width="100%" /><br />
      <sub><strong>Customization &amp; Auto-Start</strong> — Pinned modules, idle styles &amp; startup toggle</sub>
    </td>
  </tr>
</table>

---

## Features

- **Now Playing & Live Lyrics** — Displays active playback from Spotify, YouTube, or YouTube Music with album-art accent tinting and time-synced lyrics.
- **Native Notifications** — Surfaces real Windows toast notifications (including WhatsApp messages and calls) with brand-colored visual cues.
- **Live System Telemetry** — Tracks per-core CPU load, RAM usage, disk capacity, battery status, and live network throughput.
- **Bluetooth Companion** — Shows connected audio device pop-ups with battery levels (including earbuds & charging case) and audio controls.
- **Clipboard Shelf** — Copy, paste, and drag-and-drop text, images, and files directly in and out of the island.
- **Smart Fullscreen & Privacy Behavior** — Expands on hover, auto-minimizes, switches to a slim bar during fullscreen apps/games, and hides itself from screenshots and screen recordings.
- **Configurable Settings** — Pin preferred tabs, customize idle/fullscreen styles, and toggle **Start ORBIT with Windows**.
- **Lightweight Tray Footprint** — Runs quietly from the system tray with zero taskbar clutter or console windows.

---

## Tech Stack

- **Desktop Shell:** Electron 39, Node.js, Windows PowerShell Win32 Bridge (`electron/win-bridge.ps1`)
- **Frontend UI:** React 18, Vite 6, Framer Motion, Lucide React
- **Packaging & CI:** Electron Builder (`nsis` for Windows x64, universal `dmg`/`zip` for macOS via `.github/workflows/build-mac.yml`), GitHub Pages

---

## Install

### Windows 10 & 11
1. Download **`ORBIT-Setup-1.0.0.exe`** from the [Latest Release](https://github.com/Sh3hann/ORBIT-dynamic-Island/releases/latest).
2. Run the installer — no Node.js or external runtime is required.
3. ORBIT launches at the top-center of your display. Use the system tray icon to expand, adjust settings, or quit.

> **Note:** Windows SmartScreen may show a warning because the installer is not code-signed. Click **More info -> Run anyway** to proceed.

### macOS (Apple Silicon & Intel)
Pre-built macOS packages are not attached to `v1.0.0` yet. You can run from source or build a universal `.dmg`/`.zip` package locally (or via the included [Build macOS workflow](.github/workflows/build-mac.yml)):

```bash
git clone https://github.com/Sh3hann/ORBIT-dynamic-Island.git
cd ORBIT-dynamic-Island
npm install
npm start          # run directly via Electron
npm run dist:mac   # build universal .dmg & .zip in release/
```

---

## Keyboard Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Alt + Space` or `Ctrl + Shift + I` | Expand / collapse the island |
| `Ctrl + Shift + V` | Open the clipboard shelf |

---

## Build from Source

Requires **Node.js 20+**.

```powershell
git clone https://github.com/Sh3hann/ORBIT-dynamic-Island.git
cd ORBIT-dynamic-Island
npm install
npm run build      # bundle frontend with Vite
npm start          # launch Electron app
npm run dist       # build Windows installer in release\ORBIT-Setup-<version>.exe
```

---

## Privacy

ORBIT runs locally with zero telemetry. When media playback is active, only the track title and artist are queried against public lyrics and album-art APIs (LRCLIB, iTunes Search, Deezer). See [LEGAL.md](LEGAL.md) for full details.

---

## Legal & License

- Released under the [MIT License](LICENSE) © 2026 Akil Shehan (`Sh3hann`).
- [LEGAL.md](LEGAL.md) — disclaimer, trademarks, and privacy details.
- [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) — third-party open-source attributions.

ORBIT is an independent project and is not affiliated with Apple, Microsoft, Spotify, Google, Meta, or any other company referenced in the interface.
