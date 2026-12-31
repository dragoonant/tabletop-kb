# Union Forge — Bandai UNION ARENA Digital Simulator

- **Repo:** `dragoonant/union-forge` (public)
- **Live URL:** `https://dragoonant.github.io/union-forge/`
- **Audio Audition:** `https://dragoonant.github.io/union-forge/sounds.html`
- **Release:** `v0.1.0` — *Prism Crossover Launch* (2026-12-31, built by `evilgouki`)
- **Status:** Living entry. Full M0–M7 ship matching Gundam Forge v0.16.0 quality and standing rules 1–47.

## 1. Roster & Official Data
- Scraped **957 official English Bandai NA cards** from `https://www.unionarena-tcg.com/na/cardlist/` across 8 anime IPs (15 Starter & Booster sets) into gitignored `docs/sources/bandai-cards.json` (`tools/fetch-bandai-sources.py`).
- Compiled **215 unique official cards** across **16 mono-color single-IP 50-card rival decks** (2 rival decks per IP):
  - *Jujutsu Kaisen* (Blue Sukuna & Yuji vs Yellow Satoru Gojo)
  - *Bleach: Thousand-Year Blood War* (Purple Ichigo Kurosaki vs Green Byakuya Kuchiki)
  - *Hunter x Hunter* (Green Gon & Killua vs Purple Hisoka & Chrollo)
  - *Demon Slayer* (Red Tanjiro & Nezuko vs Yellow Zenitsu & Tengen)
  - *Code Geass* (Purple Lelouch & C.C. vs Red Suzaku & Kallen)
  - *Sword Art Online* (Blue Kirito & Asuna vs Green Sinon & Leafa)
  - *One Punch Man* (Yellow Saitama & Genos vs Red Garou & Tatsumaki)
  - *Attack on Titan* (Green Eren & Mikasa vs Red Levi & Erwin)
- All card summaries are paraphrased in plain English (PLAN D5), audited 1:1 offline against `docs/sources/bandai-cards.json` (`tools/audit-cards.ts`: 215/215 exact match, 0 defects, 0 missing Raid bases). In CI where `docs/sources/` is gitignored, `audit-cards.ts` automatically runs in structural mode.

## 2. Engine & AI (`src/engine/`, `src/ai/`)
- **Pure plain-JSON deterministic engine:** `GameState`, `legalActions`, `apply`, hidden-info `view(state, seat)` with fresh UIDs, `makeTrace`/`replayTrace`, `previewUnitCombat`, `ua-` localStorage autosave + Continue banner.
- **Official Bandai UNION ARENA mechanics:** 50-card single-IP mono-color decks, 4-copy Special/Final/Color Trigger caps, Rule 45 Pre-Mulligan Coin Flip hiding both hands, Mulligan, 7-card Life Area, 1→2→3 AP turn ramp + Extra Draw (allowed P1 T1), 4-slot Front Line + 4-slot Energy Line, Movement Phase + `[Step]`, Energy Generation vs Requirement, **Raid Evolution** (stacking onto matching named base character for immediate attack + Raid abilities), BP battle & Blockers (`Attacker >= Blocker` sidelines blocker; `Attacker < Blocker` stops attack without sidelining attacker), all Wave-1 keywords (`Impact`, `Damage 2`, `Snipe`, `Step`, `Double Block`, `Nullify Impact`, `Active Entry`), all 7 Life Triggers (`Color` exact 5-color rules, `Special`, `Final` 0-Life save, `Active` +3000 BP & stand, `Draw`, `Get`, `Raid`), and End Phase 8-card hand cap.
- **56-game invariant sim (`tools/sim.ts`):** 56/56 decisive, 0 capped, 0 hidden-info leaks, 0 conservation errors, 490 triggers exercised.
- **Web Worker AI Ladder (`Easy / Normal / Hard`):** Strict separation of permanent vs ephemeral BP; Hard uses end-of-turn rollout + worst-case defender blocker lookahead. Mirrored 16-game benchmarks (`tools/ai-bench.ts`):
  - Normal vs Random: **15W–1L (93.8%)**
  - Hard vs Easy: **16W–0L (100%)**
  - Hard vs Normal: **9W–7L (56.3%)**, 0 capped

## 3. Presentation & Full UX Parity (Rules 21, 24, 28–47)
- **Original skin (Rule 21):** *Prism Crossover Stadium* — obsidian & pearl-glass multiverse arena, prismatic 5-color Energy/Front Line conduits, `Orbitron` + `Plus Jakarta Sans`, holographic prism card backs, `uf-` CSS prefix, real `<img>` playmat (`prism-stadium.webp`).
- **Full UX suite:** Title screen with `v0.1.0` badge + `Quick Duel vs AI` largest primary CTA; Dual-Pane Carousel Deck Picker with animated Ace cut-in video showcases, 5-axis matchup radar & Peek 50 grid; Deck Builder; 3-round Prism Championship Cup Bracket; 6-lesson Tutorial Dojo (Rule 38: Lesson 1 Visual Card Anatomy & 2-Line Board Tour + 5 deterministic engine lessons); desktop + mobile touch drag-to-play / Raid / attack; Option A on-board target & blocker picking; Combat Forecast Modal; strictly-away-from-pointer `CardZoom` + automatic Keyword & Trigger Glossary (Rule 43); sequential Rule 40 `battleBeats.ts` spotlights with click-anywhere skip + `CombatArrows.tsx`; Rule 47 Character Commlink Callouts & 2-beat diagonal Rival Clash Banter; Rule 46 Anime Finisher Climax + MVP telemetry + `View Final Board`.

## 4. Art, Attack Videos & Arranged Audio
- **Card Art (`tools/art/`):** 215/215 unique `512×384` WebP (q88) card arts + 16:9 `prism-stadium.webp` playmat sliced cleanly from 25 Nano Banana 3×3 multi-card sheets (24/25 exact divider grid auto-detection; 0 repeated Rule 41 settings, 0 banned terms verified by `lint-prompts.mjs`).
- **Attack Cut-In Videos (`tools/video/gen-attack-videos.py`):** 61 silent 3s `640×360` H.264 24fps `+faststart` anime kinetic cut-in MP4s (`12.80 MB` total) for all Raid/SR/4000+ BP Aces, visually sampled at 2 FPS.
- **Audio (`tools/audio/gen-audio.mjs`):** 21 multi-take SFX MP3s (linear gain leveled) + 6 arranged ~54s stereo instrumental anime battle BGM MP3s (`prism-overture`, `cursed-domain`, `soul-blade`, `crimson-breath`, `geass-gambit`, `titan-impact`; mastered `-14.5..-16.4 LUFS`, 4.0s equal-power `Auto-Blend` crossfading, 3.5s `Loop Current`, compact Soundtrack Jukebox UI). Ear-audited by agent; **not verified by ear by owner**.

## 5. Gates & E2E
- `node tools/gate.mjs`: **9/9 PASS** (`typecheck`, `unit+card-tests` [8 Vitest suites], `validate-data`, `audit-cards`, `sim-invariants`, `check-look`, `check-art`, `lint-prompts`, `build`).
- `npx.cmd playwright test`: **13/13 PASS** across 7 viewports (`3440×1440`, `1920×1080`, `1280×720`, `1024×768`, `768×880`, `390×844`, `844×390`) + phone touch `tap()`, Tutorial Dojo, Battle Show click-to-skip, and full AI-vs-AI match to Finisher.
- **Visual QC fix caught by eye:** Hiding `.uf-ap-pill` on board-placed cards (`!unit && ...`) eliminated badge crowding on compact Energy Line cards while preserving AP cost pills on Hand/Picker/Builder/Zoom cards.
