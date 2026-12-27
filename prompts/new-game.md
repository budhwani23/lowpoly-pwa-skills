# New Escape Room Game Prompt

Copy the prompt below, replace every `[BRACKETED]` placeholder, and paste it into your coding agent inside your PlayCanvas project (with `playcanvas/skills` and this repository's skills installed).

---

Build a new 3rd-person low-poly Escape Room PWA in PlayCanvas using the installed skills, MCP server, and bundled helper scripts.

## Game Brief
- **Mode**: `[MODE]` (`Solo` | `2-Player Offline Co-op`)
- **Theme**: `[THEME]` (e.g., Abandoned Observatory, Clockwork Study, Subterranean Vault)
- **Setting**: `[SETTING]` (e.g., `7.0 × 7.0 m` 4-walled chamber with brass instruments)
- **Visual Style**: `[VISUAL_STYLE]` (e.g., Stylized low-poly, warm lamp light vs. cool moonlight)
- **Story Hook**: `[STORY_HOOK]` (e.g., You are locked in by the curator; recover the star key before dawn)
- **Target Playtime**: `[PLAYTIME_MINUTES]` minutes (e.g., 8–12)

## Required Execution Pipeline (Do Not Skip Stages)

1. **Spatial & Theme Design (`escape-room-architect` — Always Runs)**:
   - Follow `escape-room-architect` (`SKILL.md`).
   - Research mechanics from *Escape Simulator*, *The Room*, *We Were Here*, and *Zero Escape* matching the theme, then save an original premise, chosen mode, planned audio cues, and 3–4 remixed mechanics to `design/mechanics_brief.md`.
   - Copy `references/assets_manifest.example.json` (from `escape-room-architect`) to `assets/assets_manifest.json` as your starter manifest.
   - Author `design/room.json` for a spacious `6.5–8.0 m` **4-walled room with 360° dynamic auto-cutaway**, low permanent cutaway wall stubs, `castShadows: false` on cutaway outer walls, semantic anchors (`wall`, `floor`, `onTopOf`), **flush wall-facing furniture** (zero dead alleys behind desks), tucked chairs clear of drawers, inward-facing decor seating, and unobstructed clue sightlines.

2. **Puzzle Dependency Graph & Hard Gate (Pick by Mode)**:
   - **If `Solo` (`escape-room-solo`):**
     - Author `design/puzzle_graph.json` (backward PDC from `exit_door`, `>= 2` parallel branches, 3 progressive hints per node, mapped to `KeyLock`, `KeypadLock`, `InspectableClue`, `SlidingDrawer`, `LeverSwitch`, or `WeightPlate`).
     - Run `node .agents/skills/escape-room-solo/scripts/validate-pdc.mjs design/puzzle_graph.json` and fix errors until it exits `0`.
   - **If `2-Player Offline Co-op` (`escape-room-coop-offline`):**
     - Follow `escape-room-coop-offline` (`FNV-1a` + `mulberry32` shared seed, strict `RoleAView` vs. `RoleBView` isolation, non-repetitive asymmetric channels, Two-Device offline seed mode + Single-Device Pass-and-Play Curtain toggle).
     - Author `design/coop_puzzle_graph.json`, run `node .agents/skills/escape-room-coop-offline/scripts/validate-coop-graph.mjs design/coop_puzzle_graph.json`, and fix errors until it exits `0`.
   - **Do not write PlayCanvas gameplay code until the mode's validator exits `0`.**

3. **CC0 3D Asset & Audio Sourcing (Before Scene Code)**:
   - **3D Models (Tier 1 CC0-First Everything):** Pull matching, self-contained **CC0 1.0 `.glb`** models FIRST from **Quaternius**, **Kenney**, **KayKit** (`Dungeon Remastered` / `Furniture Bits` / `Adventurers` / `Space Base`), **Poly Pizza**, **Open Source 3D Assets**, **Poly Haven**, or **Devils Workshop** for the character **and** every replaceable furniture, architectural, and decor item (`desks`, `chairs`, `armchairs`, `stools`, `benches`, `bookcases`, `side tables`, `lamps`, `fireplaces`, `doors`, `windows`, `portholes`, `archways`, `banners/tapestries`, `bells`, `candles`, `plants`, `books`, `chests`). Record `TEXCOORD_0` UV presence during `inspect-glb`, keep total prop `.glb` size lean (`< 2 MB`), and credit all assets in `public/models/props/CC0_SOURCES.json`.
   - **Audio (Freesound MCP + `clean-audio.mjs`):** Configure `.agents/mcp_config.json` from `playcanvas-pwa-polish`'s `references/mcp_config.windows.json` or `references/mcp_config.unix.json` using `${FREESOUND_API_KEY}`.
   - Use the `freesound` MCP server following `playcanvas-pwa-polish`: `license: CC0` (or `CC-BY` with `writeFiles: true`), `minRating: 4`, SFX `0.2s–2.5s` (`singleEvent: true`), ambience `10s–30s` (`loop: true`).
   - Download preview `.mp3` clips to `assets/audio/raw/` (gitignored).
   - Run `node .agents/skills/playcanvas-pwa-polish/scripts/clean-audio.mjs` to generate normalized mono `96k` `.mp3` files in `assets/audio/`, and expose final clips under `public/audio/` for relative runtime loading (`./audio/<name>.mp3`).

4. **Implementation (`playcanvas/skills` + `playcanvas-tech-art-pipeline` + `playcanvas-pwa-polish` + `playcanvas-adaptive-controls`)**:
   - Use official PlayCanvas skills (`inspect-glb`, `calibrate-model`, `assemble-scene`, `configure-animation`, `light-scene`, `load-assets`, `reduce-draw-calls`, `reuse-scripts`, `apply-conventions`).
   - Follow **`playcanvas-tech-art-pipeline`** for Tier-2 sculptural custom meshes (`beveledBoxMesh`, `latheMesh`, `extrudedProfileMesh`, `cylinderBetween`, `hollowTrayMesh`), **distinct silhouettes per mechanism** (pulley = frame + grooved wheel + rope/weight, vault = door seam + handle + hinges, pendulum = recessed brass degree arc) and **shape-matched sub-parts** (circular icons/rings on round dials, brushed roughness maps, rivets/hinges), strict semantic GLB fit (never force an open-shelf `bookcase`/`rack` onto enclosed mechanical housings; prefer sculpted multi-material CC0 books over single-block props), measured interior GLB shelf Y heights (`normal.y > 0.9`) with recessed racks/alcoves, `TEXCOORD_0` checks, a tiny procedural `64×64` IBL `envAtlas` (or no-IBL dark metal `metalness <= 0.45`), dark glossy glass/convex lenses with sills/mullions/parapets on windows and arches, tight shadow-camera frustum & bias tuning, static batch `(material, castShadows)` consolidation, **60–30–10 room palette** (never monochrome-tint furniture to match walls; soft plank seams `alpha <= 0.25`), **in-world 2D art & mechanical faceplates** (no flat-sticker mechanisms — separate 3D child dials/buttons/tumblers on metal/slate faceplates matching the housing; icons over English text/redundant captions using bundled local Game-icons.net SVGs or clean parametric `Path2D` for simple geometric/astronomical glyphs only; no "slide-deck" plain-text answer summaries beneath visual diagrams; self-hosted OFL fonts + `await document.fonts.ready`; composite `references/paper-grain.png` via `soft-light` at `0.05–0.08` opacity + edge vignette strictly on paper/parchment props), box colliders only, character-to-prop scale calibration, and **depth-tested prompts/outlines + single-device HUD** (desktop `[E]` prompt OR mobile touch button, never both).
   - Follow **`playcanvas-pwa-polish`** for budgets (`<120` draw calls at every 360° orbit quadrant, DPR cap `1.5`, static + per-wall batch groups, no mobile bloom/SSAO), Freesound SFX polish (`60–120 ms` cooldown, `±6%` pitch jitter, ambience mixed `~0.18–0.25`, persisted mute), Web Audio unlock on first tap, `viewport-fit=cover` safe-area insets + `touch-action: none`, background-tab pause & `webglcontextlost` recovery, multi-level GPU resource disposal, installable offline PWA manifest/icons/`sw.js` + `"Update ready — Reload"` banner, `localStorage` autosave, mobile landscape prompt, compact auto-dismissing toasts, and Inspect Mode camera tween.
   - Follow **`playcanvas-adaptive-controls`** (unified `Idle`/`Walk`/`Run`/`Interact` controller, articulated stride-synced gait or calibrated `.glb` animations, PC `WASD`/Arrows + `Shift` + Left-Click floor walk / prop auto-walk interact + Right-Drag/`Q`·`R` 360° orbit + `E` interact + `1–9` inventory hotkeys + `Esc`/`Space`/Right-Click exit, mobile smart-tap vs. floating left joystick + DPR-normalized right touch-drag look + two-finger pinch zoom + proximity action button + Inspect tilt/reset + padded hitboxes + floating diegetic world prompts).
   - Register `SoundComponentSystem` and `AudioHandler` in `src/main.ts` if using PlayCanvas audio components.

5. **Verification (`inspect-runtime` + `verify-pixels` + 4-Gate Audit)**:
   - Run typecheck, unit tests, and production build until all pass.
   - Run the app and verify live state, entity grounding, character proportions, `TEXCOORD_0` UV compatibility before material remapping, the **4-gate prop audit** across every `Prop_*` and `Decor_*` entity (`comps === 1` connected-component AABB including open drawers/chests/safes, duplicate/misused-GLB check, moving-part clearance across `0%/50%/100%` of motion arc), 360° dynamic cutaway flips, real-time shadow mode, draw-call budget (`<120` at every angle), **offline PWA reload** (`context.setOffline(true)`), and **mobile viewport & portrait/landscape checks (`390×844` & `844×390`)** asserting zero overlapping HUD pills, unclipped inventory, and clean orientation-prompt resizing using `inspect-runtime` / headless Playwright.
   - Visually inspect screenshots across SE/SW/NW/NE orbit angles, Inspect Mode, **one labeled per-prop close-up contact sheet PNG per room (covering 100% of `Prop_*` and `Decor_*` entities plus open states, with steep oblique `45–60°` side-angle checks for shelved/recessed props and windows/arches)**, and mobile viewport using `verify-pixels` / screenshot review.
   - Update `.context/HANDOFF.md` with verified status and remaining work.
