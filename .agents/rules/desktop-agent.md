---
trigger: glob
globs:
  - agent-source/**
---

# Desktop Agent (Electron) Rules

1. **Server URL Resolution:** Keep `prebuild.js` -> `server-config.json` and `resolveServerUrl()` fallback intact (`process.env.API_URL` -> `server-config.json`).
2. **Auto-Start & Uninstaller Parity:** Keep `app.setLoginItemSettings({ openAtLogin, openAsHidden: true, args: ['--hidden'] })` in `main.js` aligned with registry cleanup in `build/installer.nsh` (`HKCU\...\Run` and `StartupApproved\Run`).
3. **Cross-Platform Window & Screen Scripts:** Keep `asarUnpack: ["scripts/**/*", "node_modules/screenshot-desktop/**/*"]` working across `win32` (`.ps1`), `darwin` (`.swift`/`.js`), and `linux` (`.sh`).
4. **WebRTC Signaling:** Preserve `live:request`, `live:offer`, `live:answer`, `live:candidate`, and `live:stop` event names across `main.js`, `preload.js`, and `index.html`.
