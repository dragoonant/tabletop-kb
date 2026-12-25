# Gundam Forge (Bandai Gundam Card Game 2026 Meta) — living entry

Repo `dragoonant/gundam-forge` (public), live on Pages (`https://dragoonant.github.io/gundam-forge/`, audio audition `sounds.html`), built M0 through M7 overnight on 2026-12-25 on EVILAEGIS. Decisions: `PLAN.md` (D1–D10); specs: `docs/spec/00-architecture.md`, `10-rules-core.md`, `ENGINE-API.md`; status & handoff: `STATUS.md`, `HANDOFF.md`; deviations: `DEVIATIONS.md`; rights/takedown: `NOTICE.md`, `docs/rights.md`, `docs/takedown.md`.

## 1. Overview & Owner Decisions (2026-12-25)
- **Format:** Official Bandai **Gundam Card Game (GCG)** 2026 competitive meta (50-card Main Deck + 10-card Resource Deck, up to 2 colors from Blue/Green/Red/White/Purple, max 4 copies per card number, 6 Shields, EX Base 0/3, Player 2 EX Resource, max 6 Units, Link Units attacking on deploy turn, Pilot pairing, Command-Pilot hybrids, 5-step Battle, `<Blocker>`, `<Breach>`, `<First Strike>`, `<High-Maneuver>`, `<Repair>`, `<Support>`, `<Suppression>`, `【Burst】`).
- **Deck Scope:** **12 competitive 2026 archetypes** across ST01–ST09 & GD01–GD06 covering all 5 colors including Purple (**174 unique card IDs, 153 unique names, 0 defects**), sourced from live official card data (`yzRobo/gcg-api` `cards.json` + 119 official FAQ Q&As in `rules-faq.json` + `rulings.json`), plus full **Deck Builder** and **3-Round Orbital Cup Bracket**.
- **Presentation Concept (Rule 21):** **Anime Mecha Cel Collector** — bold cel-shaded sunrise-era key-visual stage, diagonal chamfered cockpit frames, crisp cel ink outlines (`2px solid #050811`), signal-gold V-crest accents, 5-faction color strips, `Chakra Petch` + `Noto Sans`, orbital launch-deck playmat (`tools/check-look.mjs` enforces zero sibling skin tokens, zero pixel-look CSS, Rule 24 mobile no-select, and zero Rule 8 native tooltips).
- **Art Direction (PLAN D6 — Explicit Owner Override):** Owner directed **Gemini (`gemini-nano-banana-3`) cheaply via 4K 3×3 multi-card sheets (9 cards/call)** instead of local Flux Studio, with **Master Grade Super Deformed (MGSD)** mecha proportions for Units and matching **chibi** proportions for Pilots.

## 2. Engine, Independent Audit & AI (`src/engine/`, `src/ai/`)
- Pure plain-JSON TypeScript engine (`GameState`, `legalActions`, `apply`, hidden-info `view(state, seat)` with `refreshHiddenUid()`, deterministic `makeTrace`/`replayTrace`, `gf-save` Rule 22 autosave + Continue).
- **Independent Read-Only Rules & Card Audit caught 15 real bugs** (all fixed & locked with regression tests in `tests/rules.test.ts`):
  1. Post-damage Burst/Destroyed pending choice routed back through `battle_action` and triggered a second Damage Step -> fixed via `state.battle.damageResolved = true`.
  2. Q33 Battle End skip when an `【Action】` Command removes attacker or target Unit during `battle_action`.
  3. Removed fabricated Main Phase `GD06-050` Legend Gundam trash deploy and fixed `GD04-050` Destiny Gundam to pay effective trash cost (`cost -3`).
  4. `GD05-089` Master Asia Burst now deploys the real Lv.6 Red card with `unitModeOverride: { ap: 3, hp: 3 }` instead of a Lv.0 colorless token (Q389).
  5. Cleanup Step resets `usedAbilitiesThisTurn` for BOTH seats (fixing `GD05-055` Destiny Gundam opponent-turn damage reduction).
  6. Simultaneous battle damage computes both hits before splicing lethal units (`deferDestroy: true`), preserves `sourceUnitSnapshot` for mutual-KO `<Breach>` & `GD05-050` defender, and orders active-seat triggers ahead of standby `【Destroyed】` (Q56, Q108).
  7. `GD05-017` Nu Gundam damage-only battle now fires `onAttackerDestroyedEnemyUnit` (Q347) and `<First Strike>`.
  8. Separate `tempApEnemyDebuffTurn`/`tempApEnemyDebuffBattle` fields so `GD01-090` Duo Maxwell's enemy AP-drop immunity never reduces friendly AP buffs.
  9. Recompute defender AP after `<First Strike>` before counter-damage (fixes damage-scaling Barbatos units).
  10. `GD06-058` Blast Impulse deploy-turn rush strictly restricted to rested enemy Units (Q524).
  11. Deck-out check (Q17) on look-top-deck effects; Q473 mandatory look on `GD02-038`; Q371 active activation on `GD05-057`; Burst Base deploy front-of-queue priority; `allowedCounts` exact-count multi-card optional prompts.
- **AI Ladder (`src/ai/`):** Easy / Normal / Hard in Web Worker. Mirrored 16-game `ai-bench`: **Normal vs Random 16W–0L (100.0%)**, **Hard vs Easy 14W–2L (87.5%)**, 0 capped.

## 3. Gemini 4K Multi-Card Art, ElevenLabs Audio & Gemini Videos
- **Gemini 4K 3×3 Sheets (`tools/art/`):** Grouping sheets strictly by category (`11` MGSD Unit sheets, `4` Chibi Pilot sheets, `4` Warship/Command sheets = **19 API calls total**, ~5.5 min at concurrency 4) yielded **19/19 `4672×3504 dividers=EXACT`**, **162 unique WebP illustrations** (`182` card/token IDs wired) + 1 2K Gemini orbital launch-deck playmat (`183` manifest entries verified by `check-art.mjs`).
- **ElevenLabs Audio (`tools/audio/gen-elevenlabs.mjs`):** Direct native `fetch()` to ElevenLabs REST API (avoided Windows `UNKNOWN: open` error on `@elevenlabs/elevenlabs-js`'s giant barrel): **28 multi-take mecha SFX + 5 escalating mecha instrumental music tracks** generated in 94 s, FFmpeg loudness-levelled, wired to `sounds.html` (*not verified by ear*).
- **Gemini Omni 1.2 Flash Title Videos (`tools/video/gen-title-videos.mjs`):** 3 parallel 10s 720p 24fps MGSD mecha battle loops (`battle-1..3.mp4`) using sliced MGSD card WebPs as references.

## 4. Owner Playtest Polish (2026-12-25, M8)
- **Seamless Crossfade Looping Music (`src/audio/audio.ts`):** Trims leading/trailing silence & outro decay from decoded `AudioBuffer`s and bakes a 3.0 s equal-power crossfade overlap (`sin`/`cos`) into looping buffers (`title`, `battle`, `tense`), fixing audible track endings/restarts, plus Safari async `ctx.resume()` race guard & smooth cross-track fades.
- **Zero Stuck Overlays / Cards (`BattleFxLayer.tsx`, `BattleArena.tsx`, `CardZoom.tsx`, `CardFace.tsx`):** Replaced cancelled `useEffect([log])` timers with a timestamped `expiresAt` interval sweeper + click-to-dismiss banners; added Safari-proof drag `window.blur` / `Escape` / unmount cleanup and `log.length` transient-zoom clearing (`keepPinned: true`).
- **Clear Command/Ability Resolution & Dynamic Animations (`BattleFxLayer.tsx`, `src/engine/`):** Enriched engine log events with `sourceCardId`, `targetCardId`, `slotIndex`, `targetSlotIndex`, `targetSeat`, `targetZone`, and `detail` (`Indignation → Dra-C (Sleeves) gained AP+2 this turn (now 3/2)`). Resolution banners show source card, target card, exact outcome, and targeting laser; attacks animate coordinate-exact ranged beams, twin-beam salvos, or melee beam-saber X-slashes; deployments drop-slam with shockwave rings; unit destructions rotate across 4 distinct explosions (`supernova`, `bisect`, `chain`, `emp`) directly on the destroyed slot.
- **Board Card Sizing, Separated Hand, Enemy Card Backs & Interactive Log (`CardBack.tsx`, `LogMessage.tsx`, `styles.css`):** Board cards use `container-type: size` (`width: min(100cqw, calc(100cqh * 5 / 7)); aspect-ratio: 5 / 7`) to fill slots cleanly without distortion; bottom hand separates with `ResizeObserver` positive gap whenever space permits; enemy hand displays golden V-fin SVG mecha card backs + `FOE HAND` label; Battle Log underlines every played card & target for desktop hover and mobile tap-to-pin `CardZoom`.

## 5. Verification & Status
- `npm run gate`: 8/8 PASS (typecheck, 21 Vitest tests, validate-data, audit-cards 174/174, 20-game invariant sim 0 leaks, check-look, check-art 183 entries, Vite build).
- `npm run e2e`: 6/6 PASS (6 viewports zero overflow/clipping, Rule 22 autosave reload + corrupt save, Rule 24/31/32/36 touch tap/hold/no-select, Deck Builder + Cup, `?auto&fast` sweep across all 12 decks, plus live-play UX assertions on separated hand, enemy card backs, slot-filling board cards, interactive log zoom, and auto-dismissing FX).
- Owner ear-verified music positive ("Music sounds great so far"); SFX takes on `sounds.html` remain open for ear review.
