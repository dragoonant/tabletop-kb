# Weiss Forge (Weiß Schwarz TCG)

- **Repo:** `dragoonant/weiss-forge` (public), live on GitHub Pages at `https://dragoonant.github.io/weiss-forge/` and `sounds.html`.
- **Built:** 2026-12-25 overnight on EVILAEGIS (M0–M11 shipped in one pass).
- **Roster & Data:** 12 English Neo-Standard 50-card decks (8 Climaxes each, 168 unique cards, 0 defects) sourced live from `CCondeluci/WeissSchwarz-ENG-DB`:
  - **Weiß Side (6):** Hololive (*Stellar COMET*, 8-Gate), Bocchi the Rock! (*Kessoku Live*, Door/Choice), Lycoris Recoil (*Café LycoReco*, Door/Choice), Rascal Does Not Dream (*Mai & Memory*, Door/Treasure), Quintessential Quintuplets (*Fivefold Stage*, Standby/Treasure), KONOSUBA (*Crimson Legend*, Wind/Book).
  - **Schwarz Side (6):** Frieren (*Beyond Journey's End*, 8-Book), 【OSHI NO KO】 (*B-Komachi Center*, Choice/Door), Chainsaw Man (*Division 4*, Choice/Shot), Sword Art Online (*Night-Sky Blade*, Choice/Gate), Overlord (*Tomb of Nazarick*, Treasure/Standby), Fate/stay night (*Heaven's Feel*, Choice/Wind).
- **Presentation (Rule 21):** **Dual-Stage Theater — Ivory Weiß & Obsidian Schwarz** (`Cormorant Garamond`, `Plus Jakarta Sans`, `Space Grotesk`), distinct from Poke Forge, Gundam Forge, Magitek Wars, and Xross Forge; guarded by `tools/check-look.mjs`.

## Engine & M3.5 Independent Rules Audit
- Pure plain-JSON deterministic engine (`src/engine/`) with full Weiß Schwarz Comprehensive Rules: Clock->Draw 2, Level Up (7 Clock), Climax Cancel, Interrupt Deck Refresh & Refresh Point penalty (9.2), Rule Action 9.5 (`<= 0` power to WR), Front/Side/Direct attacks, Counter/Backup step, Standby, Character Encore, `view(state, seat)` hidden-info projection, and 3-round Grand Stage Cup bracket.
- **M3.5 Audit Lesson:** Running a dedicated read-only rules auditor caught **12 real edge-case bugs** that unit tests missed:
  1. Never overwrite an active `LEVEL_UP` pending prompt when `executeEffectSteps` needs a nested prompt — save a `RESUME_EFFECT_STEPS` continuation.
  2. `CLOCK_CARD` must resolve `LEVEL_UP` before drawing 2 cards (`CONTINUE_CLOCK_DRAW_2`).
  3. Trigger Step Refresh-induced `LEVEL_UP` must queue remaining trigger steps behind `LEVEL_UP`.
  4. Brainstorm/mill loops and `PLAY_EVENT` must buffer revealed/played cards in `p.resolution` so mid-resolution Refresh cannot reshuffle them back into the deck.
  5. Fire `onAttack` autos before queuing `CONTINUE_ATTACK_TRIGGER`; lock Side Attack `-oppLevel` penalty at declaration; snapshot Center Stage UIDs at `onOppAttackPhaseStart` so Runners cannot double-trigger.
  6. Always strip opponent `pending.continuation` inside `view(state, seat)`.
- **Verified Sim & AI Ladder:**
  - `sim-invariants`: 20/20 games completed (avg 15.5 turns, 156 actions), 0 conservation errors, 0 leaks, 0 stalls.
  - `ai-bench` (mirrored 24 games across all 12 decks): **Normal vs Random 24W–0L (100.0%)**, **Hard vs Easy 20W–4L (83.3%)**, 0 capped.

## Art, Audio & Video Pipeline Lessons
- **Cross-Series Prompt Collision Lesson:** In multi-franchise crossover games (Weiß Schwarz), never match character appearance regexes globally by card name alone — `OSK/S107-E035` (*Beyond the Darkness, Aqua*) collided with both KONOSUBA's `/Aqua/i` and `/Darkness/i`! Scoping every entry in `CHARACTER_LOOKS` by `[seriesCode, regex, desc]` eliminated all cross-series collisions permanently.
- **Hybrid Gemini + Local Flux Recovery:** Gemini Nano Banana generated 118/168 cards via crisp 3×3 anime sheets (exact auto-sliced dividers) before hitting its 5-hour rolling quota cap; local Flux Studio (`FLUX.2 klein`, idle RTX 5080, 3.7s/card warm) finished the remaining 50 cards in 4m19s in the exact same **Glossy 2D Anime Collector** style (`169/169` verified by `check-art.mjs` and visually inspected across 11 4×4 contact sheets).
- **Audio (Rule 9):** 33 ElevenLabs SFX (`eleven_text_to_sound_v3`, `-18 LUFS` mono) + 6 instrumental tracks (`music_v2_5`, `-16 LUFS` stereo), marked **not verified by ear** until owner checks `sounds.html`. Note: `ffmpeg` `ebur128` prints intermediate `-70.0 LUFS` readings before the Summary block; always take the **last** match (`[...text.matchAll(...)].at(-1)`).
- **Title Videos:** `.env`'s `GEMINI_API_KEY` hit its AI Studio monthly spending cap (`HTTP 429`); local Video Studio (`HunyuanVideo 1.5`, 4-step draft LoRA, ~90s/clip) produced all 3 720p 24fps H.264 Weiß vs Schwarz battle loops (`public/video/battle-1..3.mp4`, 0.96–1.36 MB each) cleanly as a zero-stall fallback, with local studio daemons cleanly stopped afterward (Rule 17).
- **E2E Verification:** `npx playwright test` passed 5/5 (5 viewports incl. 390×844 portrait & 844×390 landscape phone, Rule 24 mobile no-select, Rule 22 `wf-save` reload + corrupt-save banner, Rule 31/32 click/hover zoom, Rule 36 touch phone loop, live `?auto&fast` sweep across all 12 decks). Wait explicitly for the Mulligan modal (`expect(confirmBtn).toBeVisible()`) before dismissing it so E2E never races modal mount.
