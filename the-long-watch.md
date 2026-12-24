# The Long Watch (shown title: Watch Zero) — living entry

Repo `dragoonant/arctic-snap` (public since 2026-12-08), started 2026-12-06 in a cloud session. **Live:** https://dragoonant.github.io/arctic-snap/. As of `STATUS.md` and `PLAN.md` on 2026-12-24 it is a full five-band climb with six aces from three houses, a branching map with eight kinds of stop, layered animated figures on the board, an opening scene, and the Watch (the winner is the next climb's final boss). Sources for everything below: that repo's `PLAN.md` (decisions D1-D39), `STATUS.md`, `docs/design.md`, its git log, and the owner's words as quoted there.

## 1. Overview
- **An original roguelike deck-builder, not a port.** Mecha pilots climb a ruined orbital elevator in five bands (the Wastes, the Cloud Layer, the Dead Docks, Orbit, the Cradle). The pilot who wins holds the Watch and waits at the top as the next climb's final boss, with the two strongest wingmates of that squad (D2, D6; `src/core/watch.ts`).
- Genre source: a lane-and-countdown deck-builder (units on lanes act when their counter reaches zero). 3d-game-generation rule 29 applies: the genre is used, no names, characters, art or marks from it or from any mecha property.
- Owner verdict on the first playable (2026-12-07, D11): "Its ok for now. Too similar to [the inspiration], vary the card types to make them more unique to each house." That produced one card type per house (Rustwrights: Rigs and Scrap; Emberlance: Stances and heat; the Choir: Hymns; D14), pilots that add stats and a cooldown skill (D13), and animated figures on the board instead of cards (D12).
- Shown title: "Watch Zero", counting up one per climb won ("Watch One", "Watch Two"; D39, owner 2026-12-24, `src/ui/gametitle.ts`). The working name stays in file names, save keys and this entry. A web search on 2026-12-24 found a Steam tower-defence game already called "The Long Watch"; the owner first asked for a title that contained another publisher's registered game mark, and chose "Watch Zero" when told.

## 2. Stack and map
| Part | What | Notes |
|---|---|---|
| Rules | TypeScript, plain-JSON state, `legalActions`/`whyNot` | `src/core/{battle,run,watch,map,shop,events,upgrade}.ts`; no Phaser or DOM in `src/core/` |
| Screens | HTML and CSS built from the approved "duty board" mock-up (D10) | `src/ui/screens/`; Phaser 3 only as a lazy-loaded transparent effects canvas over the board |
| Figures | Layered kits cut from the approved flat pictures (D23-D30) | `tools/art/part-map.py`, `tools/art/layers.py`, `tools/art/kits.json`; rig in `src/ui/rig/`; all 44 on the `#frames` test page |
| Art | Flux Studio on the GPU PC (klein), one locked mech prompt base and seed | Pilot portraits in a manhwa look (owner: "Mecha are fine, pilots do them Manhwa Style."). On 2026-12-24 the PC could not be reached, so the ten band backdrops and 24 event pictures came from two hosted image services instead (`tools/art/scenes.mjs`, `tools/art/events-paint.mjs`) |
| Audio | Audio Studio on the GPU PC, levelled with `tools/audio/level.py` | Music, three takes per effect (rule 35), a narrated opening. As of 2026-12-24 `STATUS.md` still lists all of it as not verified by ear |
| Sim | `npm run sim`: whole climbs, a look-ahead bot (`tools/bot.ts`, D31), one test file per pilot | Checks every climb ends, no stuck state, no negative currency, a save round trip after every stop and fight |
| Gates | `npm run build`, `npm test`, `npm run sim`, `npm run e2e` (Playwright, five window sizes) | The deploy workflow runs test, sim and build on every push to `main` and publishes to `gh-pages` |

## 3. Milestone log
| Milestone | Date | Notes |
|---|---|---|
| First fight, run, the Watch, three houses, five bands | 2026-12-06 (`2ed3f5b` to `11f7567`) | One session, before the KB was linked |
| M1 engine contract, Pages workflow, look audition | 2026-12-07 | Three looks mocked up as title plus mid-fight; owner chose "A: Duty board" |
| Opening scene, first balance pass, Pages live | 2026-12-08 | Owner: "After each build, commit push merge to main and update our branch to playtest", now a standing rule in the repo's `CLAUDE.md` |
| M10 combat effects | 2026-12-08 (`3a61553`) | Ten cosmetic weapon types assigned from each mech's picture (D18) |
| M11 attrition rules | 2026-12-08 to 12-11 | Enemies act first, Hull carries between fights, Wrecked then lost, Withdraw, field repair (D19-D22) |
| M12-M13 layered figures | 2026-12-11 to 12-12 (`05147f1`, `9646445`) | Three attempts: a shared frame kit, then layers cut from the approved picture, then legs cut at the knee (D26-D30) |
| M14 look-ahead sim bot | 2026-12-12 (`2fa7ee9`) | 593 of 600 climbs won, against about 1 in 10 for the old rule-following bot (D31) |
| M15-M17 branching map, new stops, painted map and battle scenes, rig on the board | 2026-12-24 (`898f1e0`) | Owner: "it seems too vanilla right now" (the map) and "too boring right now" (the battle screen). D32-D38 |
| M18 balance retune, M19 cleanup, counting title | 2026-12-24 (`3efb61a`) | Every pilot at 48 to 55 of 100 for the look-ahead bot. Shown title is "Watch Zero" and counts the climbs won (D39) |

## 4. Balance record
- D16 (2026-12-08): a rule-following bot wins about 1 climb in 10 with every pilot. The owner on seeing 11-15%: "Less than 15% win rate is really low", then chose to keep it until played.
- D31 (2026-12-12): the bot was rebuilt to look ahead and won 593 of 600, so the old target stopped meaning anything.
- D36 (2026-12-24): the look-ahead bot should win about 1 climb in 2 with every pilot. After the branching map and before any retune it won, of 100 each: Pip and Pop 100, Mako 98, Old Bram 95, Kestrel 91, Falk 86, Ione 26 (all of Ione's losses at one boss). The retune is recorded in the repo's `docs/design.md`.
- M18 result (2026-12-24, `npm run sim`, 100 climbs a pilot): Mako 55, Pip and Pop 52, Kestrel 51, Falk 51, Old Bram 48, Ione 48. What moved it: raising Power on ordinary enemies did nothing to squads that hide the ace behind wingmates or drones; raising it on the units that reach past the front (Snipe, Barrage) did. One pilot's result turned on whether a single Hull mod was offered before one boss, so the fix was the stop mix, not her stats. Tuning runs of 30 to 60 climbs were mostly noise; only 100-climb tables were trusted.

## 5. What the owner has and has not checked
- Checked by the owner: the look, the mech and pilot styles, the first playable, the effects pass ("I don't see the attack effects. I see other effects though.").
- Not checked by the owner as of 2026-12-24: any audio or narration, the attrition rules in play, the layered kits one by one, the branching map and the battle makeover.
