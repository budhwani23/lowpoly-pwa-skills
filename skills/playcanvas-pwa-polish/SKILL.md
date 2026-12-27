---
name: playcanvas-pwa-polish
description: Enforce PlayCanvas mobile PWA budgets, AABB-based semantic placement, character-to-prop scale calibration, installable offline PWA packaging (manifest, icons, service worker), Freesound MCP audio sourcing/cleaning, localStorage autosave, orientation prompts, and Inspect Mode camera tweening.
---

# PlayCanvas PWA Polish

Apply these rules whenever assembling, lighting, adding audio to, or optimizing a PlayCanvas escape room PWA. Resolve bundled helper files (`scripts/clean-audio.mjs`, `references/mcp_config.windows.json`, and `references/mcp_config.unix.json`) relative to this skill directory. Pair with official PlayCanvas skills (`inspect-glb`, `calibrate-model`, `reduce-draw-calls`, `inspect-runtime`, `light-scene`).

## 1. AABB Spatial Placement

- Always compute bounding boxes (`BoundingBox` / `aabb`) from loaded `.glb` mesh instances after applying calibration scale and yaw.
- Resolve semantic anchors mathematically — **never hardcode guessed Y heights**:
  - `floor`: `y += floorY - childAabb.getMin().y`
  - `onTopOf`: `y += parentAabb.getMax().y - childAabb.getMin().y` (plus requested `offsetX` / `offsetZ` in parent space)
  - `wall`: position along the wall plane, then offset inward along the wall normal by `childHalfExtent` along that axis plus `inset`
- Recompute colliders from the final calibrated `aabb` bounds.

## 1b. CC0 Prop GLB Calibration, Material Cohesion & Surface Polish

- **Self-Contained Low-Poly Check:** Before committing any downloaded CC0 `.glb`, verify it is binary GLB v2 with `0` external `images[].uri` / `buffers[].uri`, no unsupported compression extensions, lean primitive count (`1–5` primitives per furniture prop), and mobile-friendly total bundle size (`< 2 MB` across all shared prop `.glb`s so PWA Service Worker precaching stays fast).
- **Exact Bounds & 3-Level Wrapper (`calibrate-model`):** Run an `inspect-glb` vertex bounds pass (accounting for node hierarchy transforms) to record exact `min`, `max`, `dims`, and `center`. Instantiate via a 3-level wrapper (`root -> Prop_Yaw -> Prop_Model` scaled and translated by `[-centerX * sx, -minY * sy, -centerZ * sz]`) so floor furniture lands strictly at `minY === 0` and tabletop surfaces hit their documented height.
- **Draw-Call & Shadow Discipline:** Keep total draw calls `< 120` across all 360° orbit quadrants by setting `castShadows: false` on small, flush, wall-mounted, or recessed CC0 prop details (books, plants, desk lamps, fireplaces, small chests) while keeping hero furniture shadow-casting.
- **Material & Palette Cohesion:** Remap generic GLB material slots (e.g., `wood`, `metal`, `carpet`, `Wood`, `Cushin`) onto the scene's cohesive material palette when differentiating themes or twin co-op rooms, avoiding unmanaged per-instance material leaks.
- **Check `TEXCOORD_0` Before Applying Textured Materials:** Record whether each `.glb` primitive has `TEXCOORD_0` UVs during `inspect-glb`. Many low-poly CC0 packs (e.g., Quaternius `House Interior` / `Modular Dungeon`) ship untextured flat-color meshes without UVs; remapping a `diffuseMap` material with `diffuse = [1, 1, 1]` onto a UV-less GLB renders it solid pure white. Always use untextured solid-color palette variants for UV-less GLBs.
- **Reuse Built-In GLB Sub-Meshes First (No Floating Sibling Primitives):** When replacing a procedural prop (desk lamp, door handle, screen, lantern, chest lid) with a CC0 `.glb`, inspect the GLB's named sub-meshes and material slots first (e.g., `White`, `Lamp`, `Bulb`, `Glass`, `Metal`). Bind dynamic material/emissive state directly to the existing GLB `meshInstance` instead of keeping an old hardcoded primitive sphere/box as a sibling. If an extra interactive part must be attached to a calibrated/rotated `.glb`, compute its position from the measured sub-mesh AABB and parent it inside the rotated `Prop_Yaw` / `Prop_Model` hierarchy — never attach a sibling primitive to the unrotated root with a guessed `(x, y, z)` offset.
- **Textured Room Shells (No Flat Plastic):** Generate lightweight procedural canvas textures (`256×256` hardwood planks, subtle mottled plaster walls, woven rug patterns, wood grain) with `ADDRESS_REPEAT`, mipmaps, and `anisotropy: 4` for room shell floors, walls, and rugs — zero external requests and zero extra draw calls.
- **Sculptural Custom Mechanisms & PBR Detail Maps:** For Tier-2 custom puzzle hardware with no CC0 equivalent, never ship raw razor-sharp `BoxGeometry` housings or single-segment straight cones. Build chamfered housings with `beveledBoxMesh`, curved glass cloches/horns/pedestals/bobs with `latheMesh`, and contoured silhouettes (anvils, arches) with `extrudedProfileMesh` — emitting clean normals and UVs so `256×256` procedural brushed-brass / riveted-iron / slate-panel canvas textures catch soft highlights at **1 draw call per mesh**, while keeping UV-less CC0 `.glb`s strictly on untextured solid palette materials.
- **Endpoint-Anchored Struts (`cylinderBetween(a, b)`):** Never hand-type Euler angles (`pos` + `rot: [rx, ry, rz]`) for angled structural legs, tripod struts, pipes, or support arms connecting two points; compute midpoint, exact length `|b - a|`, and quaternion from `+Y` to `normalize(b - a)` via `cylinderBetween(a, b, radius)` so inverted or detached legs are mathematically impossible.
- **Hollow Open-Top Containers (`hollowTrayMesh`) & Pickup Hygiene:** Build every openable sliding drawer, tray, or chest interior with a real open-top recessed cavity (`hollowTrayMesh`, 1 draw call) — never a solid closed box with items perched on top. When mounting an animated drawer onto a CC0 `.glb` desk/cabinet, hide any colliding baked static drawer/handle sub-node (`hiddenNodes`). Hide 3D world pickup meshes once collected into inventory (`open && !collected`), while keeping items inside locked display cases visible before unlocking.
- **Source Attribution & Automated Existence Gate:** Save pack, author, `CC0 1.0` license, and URL metadata in `public/models/props/CC0_SOURCES.json`. Add a unit test asserting every `"source": "cc0-glb"` entry in `assets/assets_manifest.json` resolves to an existing `.glb` file on disk.
- **Strict Semantic & Mechanical Fit (No Wrong-Category GLB Substitution):** Only bind a CC0 `.glb` when its silhouette and interior genuinely match the prop's function (e.g., desk → desk, bookcase → bookcase). **Never** reuse an open-shelf furniture GLB (`bookcase`, `rack`) as an enclosed mechanism housing (grandfather clock, dumbwaiter shaft, switchboard cabinet) or behind moving parts/flush shutters where rods or panels slice across open shelves. When no semantically matching CC0 `.glb` exists, build a purpose-built Tier-2 sculptural housing (`beveledBoxMesh`, `latheMesh`, `extrudedProfileMesh`).
- **Measure Interior Shelf Levels & Recess Depth (No Hardcoded Shelf Y or Overhanging Panels):** When placing books, drawers, pickups, bells, or sliding alcoves inside a multi-shelf CC0 `.glb` (bookcase, cabinet), extract upward-facing horizontal vertex levels (`normal.y > 0.9`, scaled by `sy`) during `inspect-glb` and seat every interior item flush on a measured shelf Y. Keep interior racks, plaques, and framed sliding doors recessed behind the furniture front plane (`< halfDepth`) with side jambs/tracks so panels never protrude or slide out into mid-air.
- **Realistic Glass, Optical Lenses, Archway Framing & No-IBL Metals:** Never fake glass with bright uniform `emissive` (`emissiveIntensity ~ 0.9`), which wipes out specular highlights into a flat pastel sticker. Use dark glossy bases (`gloss: 0.94–0.98`, `metalness: 0.22–0.35`, `emissiveIntensity <= 0.28`), procedural twilight gradient + diagonal glare textures on UV-mapped panes (keeping UV-less GLB glass slots untextured), curved convex `latheMesh` domes with anti-reflective glare for optical lenses, and projecting sills, mullions, and waist parapets on windows/arches so no baseboard cuts across an open arch. In lightweight mobile scenes without an IBL cubemap, keep dark metal `metalness <= 0.45` (e.g., `0.35–0.42`) so riveted-iron/gunmetal housings don't crush to pitch black; add spoked handwheels and trim/pipes to industrial valve panels.
- **4-Gate Prop & Visual Audit (Never Spot-Check Only):** Never rely solely on wide full-room diorama screenshots or a cherry-picked subset of edited props. Run all 4 gates across every room before shipping:
  1. **Connected-Component AABB Audit (`comps === 1`):** Over every `Prop_*` and `Decor_*` entity (in both closed and open/activated states), assert visible child `meshInstance` AABBs form 1 connected component (touching/overlapping within `0.025–0.03 m`, zero floating siblings).
  2. **Duplicate-GLB Sanity Check:** Flag or fail when an open-shelf/furniture GLB key (e.g., `bookcase` / `bookcaseClosedWide`) is reused across unrelated interactive `Prop_*` mechanisms in the same room.
  3. **Moving-Part Clearance Check:** Sample animated sub-parts (swinging pendulums/bells, sliding drawers/shutters, hinged doors) across `0% / 50% / 100%` of their motion arc and assert zero clipping into unrelated static interior shelves or walls.
  4. **Exhaustive Per-Prop Close-Up Contact Sheet:** Automatically frame the camera close-up onto 100% of `Prop_*` and `Decor_*` entities in every room (plus open states of drawers, chests, safes, and alcoves) into one labeled tiled contact sheet PNG per room, and visually inspect every tile before shipping. Include a steep oblique (`45–60°`) side-angle check for multi-shelf bookcases, recessed alcoves, and wall-mounted windows/arches, since head-on tiles hide forward depth protrusions and mid-air shelf gaps.

## 2. Character-to-Prop Scale & Proportion Calibration

Never size a procedural or `.glb` player character in isolation. Calibrate the character's measured AABB against the room's hero furniture before locking camera framing or collision radii:

- **Width vs. Seating (`charBodyWidth / chairWidth`)**: `<= 0.90` (target `0.75–0.88`). Shoulders, arms, coat/skirt flare, and headwear brim must fit within chair width so the character never looks wider than room seating.
- **Height vs. Doorway (`charHeight / doorHeight`)**: `0.50–0.65` for stylized low-poly dioramas (`0.75–0.85` for realistic scale), preserving generous doorway headroom (`doorHeight >= 1.55 × charHeight` in dioramas; `>= 1.18 ×` realistic).
- **Height vs. Desk / Counter (`deskTopY / charHeight`)**: `0.55–0.72` for stylized dioramas (`0.42–0.50` realistic), while keeping character head/hat clearly above chair backrests (`charHeight >= 1.15 × chairBackTopY`).
- **Collision Radius & Ground Footprint**: Keep horizontal `playerRadius <= 0.50 × charBodyWidth` and size contact shadow discs / floor walk markers proportionally (`shadowRadius <= 0.55 × charBodyWidth`) so movement hugs furniture without invisible gaps.
- **Camera Follow Target Y**: Aim 3rd-person follow cameras at `~0.60–0.70 × charHeight` (chest/shoulder level) and re-tune whenever character scale changes.
- **Non-Sinking Animation Grounding**: Ensure idle breathing and walk bob offsets stay `>= 0` (for example `(Math.sin(phase) * 0.5 + 0.5) * amp`) so boots/feet never sink below `floorY`.
- **Runtime Verification Gate**: In headless Playwright/`inspect-runtime` verification, measure character local AABB dimensions (`localWidthX`, `localDepthZ`, `height`, `minY`) and hero prop dimensions (`doorHeight`, `deskTopY`, `chairWidth`), assert ratio bounds programmatically, and visually inspect a screenshot of the character beside seating and desk furniture.

## 3. Mobile PWA Performance Budgets

- **Lighting**:
  - 1 directional light with shadow resolution capped at `512`–`1024`.
  - 1 warm hemisphere/ambient light (`app.scene.ambientLight` or hemisphere fill).
  - No bloom, no SSAO, and no expensive post-processing passes on mobile.
  - **Dynamic Moving-Character Shadows**: never leave `SHADOWUPDATE_THISFRAME` frozen on a directional light when a 3rd-person character moves through the room, or the character's cast shadow stays stranded at spawn. Use `SHADOWUPDATE_REALTIME` on the single directional key light and keep total real-time draw calls **under 120** by setting `castShadows: false` on small/flush/recessed details (knobs, plaques, wall tiles, books inside shelves, belts/scarves/hands/hair) and all 4 dynamic cutaway outer wall slabs, while keeping `castShadows: true` on hero furniture and the character's main body silhouette. Add a subtle non-shadow directional bounce fill light from the opposite azimuth (`castShadows: false`, e.g., NW fill against a SE key) so exterior furniture backs stay softly lit across 360° orbit with zero extra shadow cost. Keep any foot contact-shadow disc subtle (`opacity ~0.25–0.30`) so it grounds boots without clashing with the live directional shadow. Verify via `inspect-runtime` that `shadowUpdateMode === SHADOWUPDATE_REALTIME` (`2`), draw calls stay `< 120` while walking and orbiting, and inspect post-walk screenshots confirming the shadow stays anchored to the character's boots.
- **Batching and Draw Calls**:
  - Mark static room architecture and non-moving floor props for Static Batching (`room-static`) and place each dynamic cutaway wall's non-interactive geometry in its own **per-wall static batch group** (`wall-north`, `wall-south`, `wall-east`, `wall-west`, never shared with interactive/outlineable props), then call `app.batcher.generate()`.
  - Keep total draw calls **under 120** across every 360° orbit quadrant (verify with `inspect-runtime` or the PlayCanvas Inspector).
- **Resolution Scaling**:
  - Cap device pixel ratio with `Math.min(window.devicePixelRatio, 1.5)` (via `graphicsDevice.maxPixelRatio = Math.min(window.devicePixelRatio, 1.5)`).
- **Colliders**:
  - Use **box colliders only** (`collision.type = 'box'`) for room walls, furniture, and props. Never use mesh colliders on mobile.
- **Component Systems**:
  - Remember `src/main.ts` uses `AppBase`; explicitly register `SoundComponentSystem` and `AudioHandler` before calling `addComponent('sound')` or loading `.mp3` assets.

## 4. Freesound MCP Audio Pipeline

Configure the target game project's `.agents/mcp_config.json` using the bundled template for your OS:

- Windows: `references/mcp_config.windows.json` (wraps `npx` via `cmd /c npx`)
- macOS / Linux: `references/mcp_config.unix.json`

Both reference `${FREESOUND_API_KEY}` from the environment — never hardcode secrets. Add `.env` and `assets/audio/raw/` to the game project's `.gitignore`.

When sourcing sound effects and room ambience through the `freesound` MCP server:

- Filter with `license: CC0` (or `CC-BY` with `writeFiles: true` so attribution is saved).
- Require `minRating: 4`.
- **SFX** (clicks, locks, drawers, levers, footsteps): duration `0.2s–2.5s`, `singleEvent: true`.
- **Ambience loops** (room tone, vent hum, clock tick): duration `10s–30s`, `loop: true`.
- Save downloaded preview `.mp3` files into `assets/audio/raw/` (gitignored).
- Process all raw clips into production audio (requires `ffmpeg` on `PATH`):

```bash
node <skill-directory>/scripts/clean-audio.mjs
```

- Output goes to `assets/audio/` as mono `96k` `.mp3` files with leading silence trimmed and loudness normalized.
- Copy or reference final `.mp3` files in `public/audio/` (or configure Vite) so relative runtime paths (`./audio/<name>.mp3`) resolve in production builds.
- **Autoplay compliance**: unlock/resume the Web Audio `AudioContext` on the first user gesture (`pointerdown`, `touchstart`, `click`, or `keydown`).

## 5. PWA Survival and UX Polish

- **Autosave**: persist solved PDC node IDs, collected inventory items, and toggled prop states to `localStorage` under a versioned key (for example `escape_room_save_v1`). Provide a clean reset action for New Game / Replay.
- **Orientation Prompt**: on touch/mobile viewports where `window.innerHeight > window.innerWidth`, show a lightweight landscape orientation prompt overlay without crashing or resetting game state.
- **Inspect Mode Camera Tween**: when inspecting a lock, note, drawer, or keypad, smoothly tween the camera position and rotation (eased position lerp + quaternion slerp, ~0.35s–0.5s) to the prop's close-up inspect anchor. Tween cleanly back to the 3rd-person follow camera on exit.
- **Installable Offline PWA Packaging**:
  - Ship `public/manifest.webmanifest` with `display: "standalone"`, relative `start_url` / `scope: "./"`, `theme_color`, `background_color`, and separate `"any"` (`192×192`, `512×512`) and `"maskable"` (`512×512`, emblem inside central `~68%` safe circle) PNG icons. Include iOS Home Screen tags (`apple-touch-icon` `180×180`, `apple-mobile-web-app-capable`, `apple-mobile-web-app-status-bar-style`, `apple-mobile-web-app-title`).
  - Generate an offline precaching `sw.js` at build time with content-hashed cache invalidation (deleting old caches on `activate` + calling `clients.claim()`) that handles `> 2 MB` WebGL engine bundles (note Workbox's default `2 MiB` cap if using `vite-plugin-pwa`). Register the service worker only in production (`import.meta.env.PROD`).
  - Surface a subtle Start-screen `beforeinstallprompt` **Install App** button where supported, plus an iOS *Share → Add to Home Screen* hint.
  - **Runtime Verification Gate**: verify `./manifest.webmanifest` and all declared icons return HTTP `200`, an active service worker controls the page (`navigator.serviceWorker.controller !== null`), and a full offline reload (`context.setOffline(true)`) boots the PlayCanvas app with `0` console, page, or failed-request errors.
