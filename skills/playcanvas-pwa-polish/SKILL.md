---
name: playcanvas-pwa-polish
description: Enforce PlayCanvas mobile PWA runtime budgets, Freesound MCP audio sourcing/cleaning and tactile audio polish, installable offline PWA packaging and update flow, safe-area/touch-lock/context-loss/GPU-disposal resilience, localStorage autosave, non-obstructive UX, and mobile viewport verification gates.
---

# PlayCanvas PWA Polish

Apply these rules whenever optimizing, adding audio to, packaging, or verifying a PlayCanvas escape room PWA. Resolve bundled helper files (`scripts/clean-audio.mjs`, `references/mcp_config.windows.json`, and `references/mcp_config.unix.json`) relative to this skill directory. Pair with **`playcanvas-tech-art-pipeline`** for GLB calibration, shelf measurement, PBR/IBL/glass shading, shadow-frustum tuning, static batch consolidation, colliders, character-to-prop scale, and the 4-gate prop audit.

## 1. Mobile PWA Performance Budgets

- **Lighting & Shadows:**
  - 1 directional key light with `shadowUpdateMode = SHADOWUPDATE_REALTIME` (`2`) and shadow resolution capped at `512–1024` (tight frustum & bias rules in `playcanvas-tech-art-pipeline`), plus 1 non-shadow opposite-azimuth bounce fill light (`castShadows: false`) and 1 warm ambient/hemisphere fill.
  - No bloom, no SSAO, and no expensive post-processing passes on mobile.
  - Keep `castShadows: false` on small/flush/recessed details and all 4 dynamic cutaway outer wall slabs, while keeping `castShadows: true` on hero furniture and the character's main silhouette so moving shadows never stay stranded at spawn.
  - Verify via `inspect-runtime` that `shadowUpdateMode === 2` and draw calls stay `< 120` while walking and orbiting.
- **Batching & Draw Calls:**
  - Place static room architecture and non-moving floor props in `room-static`, and each dynamic cutaway wall's non-interactive geometry in its own per-wall batch group (`wall-north`, `wall-south`, `wall-east`, `wall-west`), then call `app.batcher.generate()`.
  - Keep total draw calls **under 120** across every 360° orbit quadrant (consolidating `(material, castShadows)` pairs per `playcanvas-tech-art-pipeline`).
- **Resolution & Colliders:**
  - Cap DPR with `graphicsDevice.maxPixelRatio = Math.min(window.devicePixelRatio, 1.5)`.
  - Use **box colliders only** (`collision.type = 'box'`) — never mesh colliders on mobile.
- **Component Systems (`AppBase`):**
  - Explicitly register `SoundComponentSystem` and `AudioHandler` in `src/main.ts` before calling `addComponent('sound')` or loading `.mp3` assets.

## 2. Freesound MCP Audio Pipeline & Tactile Audio Polish

Configure the target game project's `.agents/mcp_config.json` using the bundled template for your OS:

- Windows: `references/mcp_config.windows.json` (wraps `npx` via `cmd /c npx`)
- macOS / Linux: `references/mcp_config.unix.json`

Both reference `${FREESOUND_API_KEY}` from the environment — never hardcode secrets. Add `.env` and `assets/audio/raw/` to the game project's `.gitignore`.

- **Sourcing & Cleaning:**
  - Filter with `license: CC0` (or `CC-BY` with `writeFiles: true`), `minRating: 4`.
  - **SFX** (clicks, locks, drawers, levers, footsteps): duration `0.2s–2.5s`, `singleEvent: true`.
  - **Ambience loops** (room tone, vent hum, clock tick): duration `10s–30s`, `loop: true`.
  - Download raw preview `.mp3` files into `assets/audio/raw/` (gitignored), then run (requires `ffmpeg` on `PATH`):
    ```bash
    node <skill-directory>/scripts/clean-audio.mjs
    ```
  - Expose final mono `96k` normalized `.mp3` files under `public/audio/` for relative runtime loading (`./audio/<name>.mp3`).
- **Autoplay & Tactile Polish:**
  - Unlock/resume the Web Audio `AudioContext` on the first user gesture (`pointerdown`, `touchstart`, `click`, or `keydown`).
  - **SFX Cooldown / Debounce:** Enforce a `60–120 ms` per-SFX cooldown so spamming clicks never stacks or clips distortion.
  - **Pitch Jitter:** Apply subtle `±6%` random playback-rate/pitch variation on footsteps, switches, and tile taps so repeated actions don't sound robotic.
  - **Gain Hierarchy & Mute Persistence:** Mix looping ambience well below interactive SFX (`~0.18–0.25` ambience gain vs. `~0.7–1.0` SFX) and persist mute state in `localStorage`.

## 3. Real-Device Mobile PWA Resilience

- **Safe-Area Insets & Touch-Gesture Lock:**
  - Include `viewport-fit=cover` in `<meta name="viewport">`.
  - Pad corner HUD bars, action buttons, and inventory trays with `env(safe-area-inset-top/right/bottom/left)` so iPhone notches and home indicators never clip UI.
  - Apply `touch-action: none`, `user-select: none`, and `-webkit-touch-callout: none` on the canvas and interactive touch controls so iOS Safari never rubber-bands, zooms, or triggers text selection while dragging.
- **Background Tab & WebGL Context-Loss Recovery:**
  - Listen to `document.visibilitychange`: pause `app.timeScale = 0` and suspend `AudioContext` when `hidden`; resume cleanly when visible (only if not paused behind a menu or handoff curtain).
  - Listen to `webglcontextlost` on the canvas (`e.preventDefault()`) and display a clean recovery/reload overlay instead of a silent black screen on mobile Safari/Chrome.
- **Multi-Level GPU Resource Disposal Gate:**
  - On level switches, New Game, or seed rejoins, explicitly dispose dynamic `Texture`s, custom `Mesh`es (respecting ref-counts), per-room `StandardMaterial`s, and `batchGroup`s so repeated level loads never trip mobile Safari's strict WebGL RAM cap.
- **Installable Offline PWA Packaging & Update Flow:**
  - Ship `public/manifest.webmanifest` with `display: "standalone"`, relative `start_url` / `scope: "./"`, `theme_color`, `background_color`, and separate `"any"` (`192×192`, `512×512`) and `"maskable"` (`512×512`, emblem inside central `~68%` safe circle) PNG icons. Include iOS Home Screen tags (`apple-touch-icon` `180×180`, `apple-mobile-web-app-capable`, `apple-mobile-web-app-status-bar-style`, `apple-mobile-web-app-title`).
  - Generate an offline precaching `sw.js` at build time with content-hashed cache invalidation (deleting old caches on `activate` + `clients.claim()`) that handles `> 2 MB` WebGL engine bundles (watch Workbox's default `2 MiB` cap). Register the service worker only in production (`import.meta.env.PROD`).
  - Surface a subtle Start-screen `beforeinstallprompt` **Install App** button where supported, plus an iOS *Share → Add to Home Screen* hint.
  - **Installed PWA Update Flow:** Listen for `updatefound` / `controllerchange` on the service worker registration and surface a non-intrusive `"Update ready — Reload"` banner so installed phones don't stay stuck on stale cached bundles.

## 4. UX Polish & Verification Gates

- **Autosave:** Persist solved node IDs, collected inventory items, and toggled prop states to `localStorage` under a versioned key (e.g., `escape_room_save_v1`), with a clean reset action for New Game / Replay.
- **Orientation Prompt:** On touch/mobile viewports where `window.innerHeight > window.innerWidth`, show a lightweight landscape orientation prompt overlay without crashing or resetting game state.
- **Inspect Mode Camera Tween:** Smoothly tween camera position and rotation (eased lerp + quaternion slerp, `~0.35s–0.5s`) to the prop's close-up inspect anchor and back on exit.
- **Non-Obstructive Toast Hygiene:** Auto-dismiss status toasts cleanly (`~3.5–4 s`) and keep them compact near the top edge so they never obscure wall clues, close-up inspect targets, or center-screen puzzles.
- **Runtime Verification Gates (Playwright / `inspect-runtime`):**
  - **Offline PWA Gate:** Verify `./manifest.webmanifest`, declared icons, and `./audio/*` return HTTP `200`, an active service worker controls the page (`navigator.serviceWorker.controller !== null`), and a full offline reload (`context.setOffline(true)`) boots PlayCanvas with `0` console, page, or failed-request errors.
  - **Mobile Viewport & Orientation Gate (`390×844` & `844×390`):** Test portrait (`390×844`) and landscape (`844×390`) viewports in Playwright — assert corner HUD pills do not overlap, the inventory bar fits without horizontal clipping, and rotating portrait ↔ landscape shows/hides the orientation prompt cleanly without breaking canvas resize.
