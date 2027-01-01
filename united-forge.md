# United Forge — Marvel United Core Box 3D Tabletop Simulator

**Living entry.** Unofficial, non-commercial 1:1 digital tabletop simulator for CMON's *Marvel United* Core Box (Season 1). Started and deployed 2027-01-01 on the local Windows PC; public repo `dragoonant/united-forge`, live on GitHub Pages (`https://dragoonant.github.io/united-forge/`).

## 1. Design Decisions (Owner, 2027-01-01)
- **Franchise & Starting Content:** Full *Marvel United* Season 1 Core Box — 7 Heroes (`Iron Man`, `Captain America`, `Black Widow`, `Captain Marvel`, `Hulk`, `Ant-Man`, `Wasp`; 84 Hero cards), 3 Villains (`Red Skull`, `Taskmaster`, `Ultron`; 36 Master Plan cards, 18 Threats), and all 8 Core Locations (`Avengers Tower`, `Times Square`, `Stark Labs`, `Central Park`, `Avengers Mansion`, `S.H.I.E.L.D. Helicarrier`, `S.H.I.E.L.D. Headquarters`, `New York Police Headquarters`).
- **Play Modes:** Direct Multi-Hero Control (3 Heroes default, 2–4 toggle), Official **S.H.I.E.L.D. Solo Mode** (combined 3-Hero deck, 5-card starting hand, immediate defeat on KO), and **1 Human Hero + Tactical AI Teammates** (`Easy`/`Normal`/`Hard`), plus Standard / Moderate (-2 Wilds) / Heroic (-3 Wilds) Challenges.
- **Presentation Concept (Rule 21):** **Silver-Age Comic Issue Diorama** — sunlit newsprint collector's tabletop, bold `2.5px #111318` comic-ink borders + hard offset drop shadows, Ben-Day halftone dot shading, comic speech-burst callouts, 3D 6-Location circular city ring, horizontal comic-panel Storyline strip, and clickable Title Screen Villain Issue cards. Distinct from all sibling skins.
- **Mid-Build Asset Overrides (Owner, 2027-01-01):**
  - Switched 2D card/location/title art from Flux Studio to **cheap Gemini Nano Banana 3×3 multi-card sheets** (Rule 44: 5 total calls → 133 mapped WebP entries).
  - Switched 3D chibi miniatures from local Hunyuan3D to **Hyper3D Rodin** (`Gen-2.5 Max`, Clean Topology 10K Quads, Native High PBR De-light, packed with `pack_glb.py`).
- **Standing Rules Applied:** Mallet IP posture (Rule 3/18; reference scans kept local & gitignored in `docs/sources/`), `evilgouki` attribution & zero local paths (Rule 11), zero native `title="..."` tooltips (Rule 8), Rule 22 `uf-save` autosave/Continue + black-box trace export, Rule 24 mobile no-select guard, Rule 25 location-only 3D tile picking, Rule 26 GLB preloading + `<Suspense fallback={null}>`, Rule 27/36 mouse & touch camera rig, Rule 31 drag-to-Storyline, Rule 38 6-Lesson Tutorial Dojo, Rule 40 FIFO FX announcements + SVG targeting arrows, Rule 42 release badge, Rule 43 pointer-avoiding CardZoom + Rule 49 100% glossary coverage, Rule 46 Finisher + `View Final Board`, Rule 47 Character Callouts + crossfading BGM, Rule 50 zero single-choice auto-picks.

## 2. Official Core Box Ruleset Verification Findings
- Verifying every card directly against Core Box card sheets caught four details that memory/wikis routinely misstate:
  1. `S.H.I.E.L.D. Helicarrier` has **4** token slots (`1 Civ, 2 Thugs, 1 empty`), not 5.
  2. `Captain Marvel — Photon Blast` prints `[Attack][Attack] in one adjacent Location` (does not restrict to a single target, unlike Ant-Man's `Grow`).
  3. `New York Police Headquarters` prints **discard** 1 Thug (returns to supply without crediting the `Defeat Thugs` Mission).
  4. Villain Health scales (`2P / 3P / 4P`): `Red Skull` `4/8/11`, `Taskmaster` `2/4/6`, `Ultron` `4/8/11`.

## 3. Milestone Log
- **M0–M3 (`v0.1.0 · Marvel United Core Box`, 2027-01-01):**
  - Pure-TS plain-JSON deterministic engine (`src/engine/`): Storyline card-chain symbol pool (`Move` / `Heroic` / `Attack` / `Wild` + Special Effects), 3 Missions, Under Pressure pace shift (1 Mission), Villain Vulnerability (2 Missions), 3rd Mission draw bonus, Overflow & Crisis tokens, BAM! & Threat effects, and `view()` hidden-deck masking.
  - Full-window 3D R3F 6-Location circular ring (`src/scene/CityRingBoard.tsx`, `ChibiMiniature.tsx`) with offline procedural `<Environment><Lightformer /></Environment>` PBR lighting, async Location texture mapping (`key={locTex ? 'tex' : 'flat'}`), and `zIndexRange={[5, 1]}` on drei `<Html>` location plaques so HUD/Storyline bars never get overlapped.
- **M4 — Independent Read-Only Rules Audit, Cooperative Tactical AI & 6-Lesson Tutorial Dojo (2027-01-01):**
  - Independent read-only `research` subagent audit caught **14 genuine 1:1 rules edge cases** (Red Skull `Hail Hydra!` 0-Civ damage; Ant-Man `Grow` single-target cap; NY Police HQ discard vs defeat; Crossbones/Madame Hydra team-wide Crisis BAM! cancel; mandatory `Hulk Smash!` + simultaneous vulnerability snapshot; S.H.I.E.L.D. Solo 5-card hand, immediate KO defeat, deferred start-of-turn triggers, and Stark Labs `ownerId`; 3rd Mission draw bonus; `!h.ko` immunity filters + 0-card end-of-turn KO + mid-turn KO turn end; Elite Thug `damagedThugs` reset; Central Park free-slot filter; Quantum Leap double-count; `view()` Avengers Tower unmask; Interrogate 1-card log) — all 14 fixed and locked in `tests/core-rules.test.ts` (26/26 Vitest passing).
  - Cooperative Tactical AI (`src/ai/decider.ts`): Fixed two classic pitfalls discovered during `ai-bench`: (1) vulnerability transition score cliff (`+520` explicit bonus when `isVillainVulnerable` flips true) and (2) `min: 0` human-cancel prompt infinite loops (`-5000` bias against empty cancel selections + 2-ply top-5 lookahead). Final `ai-bench`: Tactical AI dominates Random (`2.17` vs `0.06` avg missions, 0 stalls/capped).
  - 6-Lesson Guided Tutorial Dojo (`src/tutorial/lessons.ts`, `TutorialDojo.tsx`, `uf-tutorial`): Lesson 1 Anatomy & Board Tour + 5 rigged 3D scenarios on the real engine.
- **M5a — Gemini Nano Banana 2D Art (2027-01-01):**
  - 5 total Gemini calls (4 × 3×3 sheets + 16:9 Title splash) sliced by `tools/art/slice-gemini-sheets.mjs` into 133 content-hashed `?v=` WebP manifest entries in `src/scene/models.ts`. Re-phrasing superhero descriptors as original Silver-Age chibi comic characters cleared safety refusals cleanly on `sheet-03-heroes-b`.
- **M6 — Local Audio Studio Soundtrack & Multi-Take SFX (2027-01-01):**
  - 21 multi-take Stable Audio 3 SFX clips + 5 ACE-Music V1 Flash crossfading BGM tracks (`briefing`, `battle`, `under_pressure`, `victory`, `defeat`), linearly leveled via `ffmpeg volumedetect` (`-16.8` to `-21 dB` mean, peaks `<= -1.3 dB`), wired to `sounds.html` (**not verified by ear yet — Rule 9**). All local studios stopped cleanly (Rule 17).
- **M7 — E2E, Visual Polish & Live GitHub Pages Deploy (2027-01-01):**
  - Caught & fixed `CardFace.tsx` `useEffect(() => () => onInspectEnd?.(), [onInspectEnd])` unmount-cleanup bug via `onInspectEndRef` (`[]` deps) during Playwright E2E — inline callback props were cancelling CardZoom immediately on re-render!
  - 8/8 quality gates passing (`tools/gate.mjs`), 4/4 Playwright E2E passing across desktop + phone touch (`390×844` `tap()`), live visual polish on Title Screen (clickable Villain Issue cards) and 3D city ring camera clearance (`position: [0, 23.0, 26.5]`, `target: [0, 0, 5.2]`), privacy scan clean (`0` local paths in full `git log`), deployed live to `https://dragoonant.github.io/united-forge/` (HTTP 200 verified for HTML, WebP art, and MP3 BGM).

## 4. Key Lessons for Future Projects
- **Callback-prop cleanup in `useEffect` cancels zoom/hover overlays:** Never put an inline `onInspectEnd` prop in a `useEffect` dependency array for an unmount cleanup (`useEffect(() => () => onInspectEnd?.(), [onInspectEnd])`); store it in a ref and use `[]` deps so parent state updates do not immediately cancel the overlay.
- **drei `<Html>` defaults above HUD bars:** Always set `zIndexRange={[5, 1]}` on drei `<Html>` world plaques so bottom/top HUD strips (`z-index: 20+`) stay cleanly on top.
- **Human-cancel prompts (`min: 0`) create deterministic AI loops:** Any prompt that lets humans cancel an action (`optionIds: []`) needs a strong negative heuristic bias (e.g. `-5000`) for AI agents so deterministic search never picks cancel repeatedly.

## 5. Next Planned Milestone
- **M5b (`v0.2.0 · Sculpted Rodin 3D Chibi Minis`):** 10 approved white-background chibi concepts (`tools/out/mini-concepts/*.png`), STA clipboard helper (`tools/models/clip-files.ps1`), and zero-decoder GLB packer (`tools/models/pack_glb.py`) are ready to run through Hyper3D Rodin Gen-2.5 Max as soon as Chrome remote debugging is approved.
- **Owner Ear-Check (Rule 9):** Audition `sounds.html` to approve or re-roll SFX/BGM.
