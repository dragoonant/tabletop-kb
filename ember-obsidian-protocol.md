# Ember: Obsidian Protocol — Digital Tactical Trainer

**Living entry.** Unofficial, non-commercial 3D browser practice simulator for the tabletop miniature wargame *Ember: Obsidian Protocol* (Beijing Queti Technology Co., Ltd.). Started 2026-12-29 on the local Windows PC; public repo `dragoonant/Ember-Obsidian-Protocol`, deployed to GitHub Pages (`https://dragoonant.github.io/Ember-Obsidian-Protocol/`).

## 1. Design Decisions (Owner, 2026-12-29)
- **Practice modes (all 5, phased onto one headless TS engine):** Solo vs. AI, Solo hotseat with undo/rewind, Modular MAP Squad Builder, Combat & Dice Sandbox, and local/online 2P skirmish.
- **Rules fidelity:** Rules-enforced pure-TS core + GM Manual Override / infinite Undo escape hatch.
- **Starting content:** RDL Core (Box 1, 31 cards) & UN Core (Box 4, 35 cards) on 1–2 official scenarios (`alley`, `crossroads`), then expand.
- **3D Aesthetic locked (2026-12-29, after visual proofs):** **Gritty Tabletop Diorama** (Three.js + React Three Fiber) — cratered lunar basalt 12×12 / 36×36 board with etched grid lines, harsh low-angle lunar rim shadows, weathered modular RDL/UN miniatures, obsidian monolith shards, and grounded glowing base stance arcs, with crisp toggleable tactical overlays.
- **Standing rules applied:** Mallet IP posture (Rule 3; official PDF kept local & gitignored in `docs/reference/`), privacy/evilgouki credit (Rule 11), no native tooltips (Rule 8), mobile long-press text-selection lock (Rule 24), release version badge `src/release.ts` (Rule 42), offline procedural `<Environment>` PMREM lighting for metallic PBR armor (`gotchas.md`), and deploy-to-Pages workflow (`gh-pages` branch, `build_type: legacy`).

## 2. Sources & Ruleset Findings (Phase 0, 2026-12-29)
- **Official Rulebook v1.0 (`2025.04.10`):** 102 pages, image-only after the 3-page cover/TOC (`p005`–`p101` rendered via PyMuPDF and transcribed visually into `docs/rules/ch1_2_concepts_dice.md`, `ch3_game_sequence.md`, `ch4a_combat_core.md`, `ch4b_combat_advanced.md`, `ch5_6_missions_appendix.md`).
- **Rulebook v1.0 print errata verified during transcription:**
  - `p017` vs `p042`: Red d8 Face 6 icon is a Hollow Light Hit (confirmed by `p042` Offensive Stance conversion diagram); the English text label underneath on `p017` mistakenly printed "Hollow Heavy Hit".
  - `p095`: Common Action #5 (Blue Movement, 2 pips, `R 1`, cannot Break Away) is misprinted with `|Punch/Kick|` as its title.
  - `p098`: `Multi-target X` heading is misprinted as a duplicate `Missile Group X:` (confirmed on `p099`).
  - `p100`: `Damaged Token` description is copy-pasted from `Highlight Token` (true Armor → Structure switch rule is in Section 4.4.3 `p058`).
- **Starter card catalog (`data/starter_catalog.json`):** Compiled from the non-commercial community dataset (`OTTOREIKU/EMBER-Testing-Grounds`, merging `watermelon02/builder-web` + v1.04 championship-legal overrides; credited in `docs/ATTRIBUTION.md`). Note: `projectile` is an integer Initiative value on Pilot cards but a string ID array on launcher Part cards — check `Array.isArray` when traversing references.
- **Two balanced 600-pt Skirmish starter squads (`data/starter_squads.json`):**
  - *RDL Core Strike Team* (`598/600 pts`): Dune Command (Misty), Mire Vanguard (Shock Troop-09), Mire Rail-Striker (Spike) + Hyena MG-1 & Hyena Radar-1.
  - *UN Core Task Force* (`600/600 pts`): Caracal Marksman (Rifleman-27), Gray Wolf Breacher (Panzer), Gray Wolf Gunner (Charger-31) + Raven Scout-1 & Tarantula Fire-1.

## 3. Milestone Log
- **Phase 0 (2026-12-29):** Full rulebook v1.0 transcription (`docs/rules/`), verified `data/dice.json`, `data/common_actions.json`, `data/starter_catalog.json`, `data/starter_squads.json`, `data/starter_scenarios.json`, `docs/PHASE0_SPEC.md`.
- **Phase 1 — `v0.1.0 · Combat & Dice Sandbox` (2026-12-29):**
  - Pure-TS engine (`src/engine/types.ts`, `dice.ts`, `catalog.ts`, `combat.ts`): d8/d6 rolls, Stance hollow activations, Exchanges, Focus (`Link >= 2` self-spend floor), Binary Penetration, Damaged → Structure switch, Surplus Damage carry-over (`Scatter-shot`, `Mutilation`, `Cleaving`), Suppression pre-roll timing, Contested Parry, White Dice floor = 1, Electronic Warfare Counter-rolls, and 1,500-trial Monte Carlo stance odds.
  - 12/12 Vitest tests (`tests/combat.test.ts`) reproducing Rulebook `p056`, `p057`, `p070`, and `p074` worked examples plus edge cases.
  - 3D Gritty Tabletop Diorama dual-mech turntable (`src/scene/MechMiniature.tsx`, `DioramaPreview.tsx`) with procedural 5-part modular RDL/UN miniatures (live weapon/shield swaps, damaged glow, destroyed sockets), cratered lunar basalt plinth, obsidian shards, and laser sightline.
  - Interactive Combat & Dice Lab + Electronic Warfare Lab (`src/ui/CombatSandbox.tsx`, `MechSheetCard.tsx`, `DiceTray.tsx`) verified visually in Chrome with 0 JS/WebGL errors; deployed to GitHub Pages.
- **Phase 2 — `v0.2.0 · 3D 12×12 Tabletop` (2026-12-29):**
  - Pure-TS 12×12 / 36×36 grid engine (`src/engine/grid.ts`): Manhattan Range, Chebyshev Adjacency, ±45° Forward/Rear Arcs, 36×36 sub-cell LoS/Cover & Attacker-in-Contact negation, Melee Lock Break Away (`+N` exit cost), Flying Movement, and Large Unit Crush.
  - Plain-JSON 6-phase Round State Machine (`src/engine/game.ts`): Command Phase → Planning Phase Timing Dials → Action Phase (Timing/Initiative/First-Player sort, Stances/Reboot, `1 Maneuver + 2 Action` Ticks, Starting Action gating, Firing/Melee combat) → Automatic Phase (Rule 3.5.2 Drone Target Logic) → End Phase (Integrity Loss `≤ 2` parts, Token decay, Control Zone VP, First Player flip). 17/17 Vitest tests (`tests/combat.test.ts`, `tests/game.test.ts`).
  - Full 3D 12×12 Gritty Diorama board (`src/scene/TabletopBoard.tsx`, `DroneMiniature.tsx`) rendering official `alley` & `crossroads` terrain layouts, 10 RDL/UN units, Control Zones, Rule 25 tile-only picking, Rules 27 & 36 mouse/touch controls (`eop-has-middle-btn`), Rule 22 `eop-save` autosave/Continue, Rule 30 slide-over Battle Log, Rule 40 FIFO action announcement overlay, Undo stack, and GM Manual Override drawer. Deployed to GitHub Pages.
- **Phase 3 — `v0.3.0 · Tactical AI, Squad Builder & Dojo` (2026-12-29):**
  - Expanded engine (`src/engine/game.ts`): Mech Movement actions + `Basic Move`, Projectile Launching/Deploying (`MC-3 Razor`, `M7/M9 Grenades`, `SGM2 Pholcus Mines`), `AMS-190` Interception (Rule 4.9), Delay Phase Explosion Damage, and on-board EW Fire Control Jamming.
  - Tactical Heuristic AI (`src/ai/decider.ts`) with mirrored 12-game `ai-bench` (`tests/ai.test.ts`: Normal beats Random `>= 10/12` across `alley`/`crossroads` with 0 stalls; 19/19 Vitest passing). Playable as RDL vs AI, UN vs AI, or Hotseat/2P with Easy/Normal/Hard tiers.
  - Modular Squad Builder (`src/ui/SquadBuilder.tsx`) with live 3D rotating mech bay, Rule 5.1 validation (600/900 pts, unique Pilots), `eop-squads` persistence, and direct deploy.
  - Rule 38 Guided Tutorial Dojo (`src/engine/dojo.ts`, `src/ui/TutorialDojo.tsx`): Lesson 1 Visual Anatomy & Board Tour + 5 deterministic hands-on 3D drills (`eop-dojo-progress`). Plus Rule 34 log-driven 3D combat beams & explosion shockwave rings. Deployed to GitHub Pages.
- **Stages 2–4 — `v1.0.0 · Complete 3D Tabletop, Art & Audio` (2026-12-29):**
  - **Flux Studio Art (`tools/art/gen-art.mjs`, `public/art/`):** 9 bespoke FLUX.2 klein WebP graphics (`title-key-art`, seamless `lunar-basalt-board`, `concrete-bunker-tex`, `rdl-emblem`, `un-emblem`, and 4 distinct hero pilot portraits `misty`/`spike`/`quartz`/`panzer`). Visual QC caught letterbox text on title art (cropped cleanly), a central boulder on basalt (re-rolled flat regolith), and twin pilots on Spike (re-rolled tight solo close-up).
  - **Audio Studio Music & Multi-Take SFX (`tools/audio/gen-audio.mjs`, `check-audio.mjs`, `public/audio/`):** 3 ACE-Music V1 Flash instrumental tracks (`briefing`, `battle`, `victory`) + 22 Stable Audio 3 multi-take SFX clips (11 families × 2 takes, Rule 35). `ffmpeg volumedetect` caught 7 short SFX families over-boosted to `-2.0 dB` by single-pass `loudnorm`; re-leveled linearly to `-17.4 dB` mean (`25/25` healthy; not verified by ear yet per Rule 9). Wired to `src/audio/audio.ts` (equal-power crossfade loops + Safari unlock) and dedicated `sounds.html` audition page.
  - **Title Screen & Final Audit (`src/ui/TitleScreen.tsx`):** Real `<img>` backdrop (Rule 39), Continue Match card (Rule 22), release badge (Rule 42), `Sound Room` link. Live Chrome audit caught R3F async `TextureLoader` `null -> Texture` missing `USE_MAP` shader recompile (`key={tex ? 'tex' : 'flat'}` fixed it; logged in `gotchas.md`). 21/21 Vitest passing, local studios stopped (Rule 17), deployed live to GitHub Pages.

## 4. Next Planned Milestones
- Owner ear-verification of `sounds.html` (Rule 9) and optional future catalog expansion (GoF / PD / online 2P room sync).
