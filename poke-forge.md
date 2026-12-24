# Poke Forge (Pokémon TCG Standard) — living entry

Repo `dragoonant/poke-forge` (public), live on Pages (`https://dragoonant.github.io/poke-forge/`, audio audition `sounds.html`), built M0 through M7 overnight on 2026-12-23 on EVILAEGIS (RTX 5080). Decisions: `PLAN.md` (D1–D10); specs: `docs/spec/00-architecture.md`, `ENGINE-API.md`, `10-rules-core.md`, `12-rules-test-checklist.md`; rights/takedown: `NOTICE.md`, `docs/rights.md`, `docs/takedown.md`.

## 1. Overview & Owner Kickoff Decisions (2026-12-23)
- **Format:** Current Standard (2026 Scarlet & Violet / Mega Evolution era): 60-card decks, 6 Prize cards, Mega Evolution Pokémon ex (3 Prizes), Pokémon ex (2 Prizes), Tera Bench immunity, ACE SPEC (max 1/deck), Pokémon Tools separate from Items, Abilities, Stadiums, Turn-1 no Supporter/Attack, Mulligans, Weakness ×2 / Resistance -30, Damage vs Damage Counters, Special Conditions & Checkup.
- **Deck Scope:** Top 10 live Standard tournament archetypes sourced from Limitless TCG + TCGdex (`Dragapult ex`, `Mega Lucario ex`, `N's Zoroark ex`, `Cynthia's Garchomp ex`, `Ethan's Typhlosion`, `Mega Venusaur ex`, `Mega Rayquaza ex`, `Mega Sharpedo ex`, `Hydrapple ex`, `Mega Excadrill ex` — 128 unique card IDs, 127 unique card names), plus a full **Deck Builder** and **3-round Championship Cup Bracket** wired into plain-JSON engine state from day one.
- **Presentation Concept (Rule 21):** **Modern Championship Stadium** — midnight navy arena playmat, electric cyan & championship gold HUD gauges, holographic sheen on ex/Mega ex/ACE SPEC cards, geometric sans typography with tabular numerals (`tools/check-look.mjs` enforces zero sibling skin tokens and zero native tooltips).
- **IP & Hosting:** Mallet posture + public GitHub Pages (`gh-pages` branch deploy, enabled via `gh api -X POST repos/dragoonant/poke-forge/pages`).

## 2. Engine, Verification & Independent Audit
- Pure deterministic TypeScript engine (`src/engine/`): plain-JSON `GameState`, `legalActions`, `apply`, hidden-info `view(state, seat)`, one-door damage/counter/energy/legality modules, deterministic replay traces (`makeTrace`/`replayTrace`), `localStorage` autosave + Continue (`pf-save`, `pf-cup`, `pf-decks`, `pf-prefs`).
- **Hidden-info leak test caught a real zone-change bug in M2:** a Pokémon played to play (logged with its `uid`) and later returned to hand kept its old `uid`, which matched the historical log in `view(oppSeat)`. Minting fresh UIDs via `refreshHiddenUids()` whenever cards return from public zones to hand/deck fixed it cleanly (20/20 sim games, 0 leaks, 60-card conservation verified every step).
- **Independent read-only rules/card reviewer (M3.5) caught 9 real bugs** missed by self-tests and the initial auditor:
  1. Limitless HTML packs multi-symbol attack costs into one `ptcg-symbol` span (`["RP"]`, `["GGGG"]`), collapsing 50 of 80 attacks to `["C"]` until split char-by-char and guarded by exact symbol comparison in `tools/audit-cards.ts`.
  2. Simultaneous KO win checks fired before the second player took Prizes.
  3. `Adrena-Brain` healed even when `Battle Cage` blocked the Bench counters.
  4. Multi-unit Energy (`Wild Growth` / `Neo Upper Energy`) on Retreat and `Metallic Hammer`.
  5. Pokémon Checkup KOs setting `koLastOpponentTurn`.
  6. `Forest of Vitality` bypassing `Rare Candy`'s played-this-turn restriction.
  7. `Sacred Ash` `min` count (5, not up-to-5).

## 3. AI Ladder (`src/ai/`, `tools/ai-bench.ts`)
- Easy / Normal / Hard running in a Web Worker (`src/ai/worker.ts`); Hard uses 2-ply combo lookahead + opponent counter-attack reply estimation.
- **Benchmark bug caught:** alternating seats on `(g % 10)` vs `((g + 3) % 10)` gave one bot even-indexed decks in both seats; switching to true mirrored pairs (`pairIdx = Math.floor(g / 2)` played in both seats) produced honest results: **Normal vs Random 19W–1L (95%)**, **Hard vs Easy 19W–1L (95%)**, 0 capped games.

## 4. Art & Audio (EVILAEGIS Local Studios)
- **M5 Card Art (`tools/art/`):** Local Flux Studio (`FLUX.2 klein`, 4:3, 1 MP, `freeAfter: false` during batch) on RTX 5080.
  - 10-style audition rendered on `Dragapult ex` (`art/audition/style-audition-1.png`, ~3 min). Sampled 3 cards in Style D, spotted distracting radial speed-lines on calm items, switched to **Style A (`Modern Championship Painted Cel`)**, and rendered all **127 unique cards in 15 min 11 s** (~6.2–7.4 s/card).
  - Visual QC across 8 labeled 4×4 contact sheets passed **124/127 first try**; 3 re-rolled (`Redeemable Ticket` stray lettering from "voucher", `Chikorita` literal pear, `Latias ex` literal jet plane). Total committed WebP (512×384, bottom 5% cropped): **5.85 MB** (128/128 card IDs wired with content-hash `?v=`).
- **M6 Audio (`tools/audio/gen-audio.mjs`):** Local Audio Studio (Stable Audio Open 1.0 + ACE-Step 1.5), **12 SFX families (30 takes, `-18 LUFS`) + 5 escalating music tracks (`-16 LUFS`)**, encoded to **3.26 MB** of MP3 wired to `sounds.html` (**not yet verified by ear**). Auto-re-rolled 1 quiet SFX take (`-46.9 LUFS`), added retry on transient Windows `EPERM` ComfyUI `.flac` write lock, and stopped all studios via `studios.ps1 stop`.
- **M8 Expansion (2026-12-24, owner request):** Made *Corkscrew Dive* prompt Yes/No and *Tuck Tail* mandatory even on empty Bench; added 4 live Standard archetypes (`Alakazam Dusknoir`, `Greninja ex`, `Slowking Toolbox`, `Basic Box`) bringing the pool to **14 Standard decks / 174 cards / 172 Style A WebP illustrations** (`Area Zero Underdepths` 8-slot Bench, `Grand Tree` & `Academy at Night` activated Stadiums, `Psyduck` *Damp* vs `Dusknoir` *Cursed Blast*, `Lillie's Clefairy ex` *Fairy Zone*, `Lillie's Pearl`, `Ignition`/`Bubbly Water`/`Telepathic Psychic`/`Boomerang` Energy). Also fixed an AI deck-out bug where draw engines (`Trade`) kept firing below 8 cards in deck.
