# Wildbound: where we left off

**Read this first, on any computer or in any chat.** It is the running record of what was just done, what is waiting on Derek, and what comes next. Update it at the end of every working session and push it with the work.

- Play the current build: https://integrity-cabinets.github.io/wildbound/dist/index.html
- This file, as plain text for a chat that cannot open the repo: https://raw.githubusercontent.com/Integrity-Cabinets/wildbound/main/STATUS.md
- How the project works: `CLAUDE.md` (rules and layout) and `docs/HANDOFF.md` (full handoff, story canon, decisions).
- Art requests for ChatGPT: `docs/ART_WISHLIST.md`. Every line of in-game text: `docs/DIALOG.md`.

Last updated: 6 December 2026, from a cloud session (Claude).

## State of `main`

Everything below is merged, pushed and live on the play link.

- Chapter One is playable start to finish: Hearthmoss Village, Route 1, Route 2, and a first pass of Cindervale City.
- Both full playthrough tests passed on desktop and on a 390×844 phone at commit `019683c` (25 November). The three art merges since then changed `assets/` and `art/` only, so the game is unchanged. (The harder-fights branch below has its own passing runs.)
- `python3 tools/check_assets.py` reports 295 files, 0 problems.

## Done in the last session (6 December, branch `claude/project-thread-psq748`, not merged)

**Chapter One fights now hold up.** Before this, the test bot cleared every trainer with one Foxfern that ended at level 11. Full numbers and the reasoning are in `docs/HANDOFF.md` ("Encounters and trainers").

1. **Trainer teams rebuilt** in `src/game.js`. Theo: Burrowbit 4, Peeplet 4. Mira: Silkling 7, Sparkit 7, Peeplet 8. Nell: Sparkit 9, Lumoth 10. Bram: Cobblit 10, Burrowbit 10, Cobblit 11. Odell: Cobblit 11 (Calder Fig), Threadwraith 11, Peeplark 13. Trainer Kith have potential 15 (was 12) and a team entry can name its moves.
2. **Wild levels raised** so grinding pays: Route 1 is 3–5 (was 2–4), Route 2 is 6–10 (was 5–8).
3. **The playthrough bot plays like a patient player:** it catches a team, trains the weakest Kith, rests with June or Farmer Dell, picks the Kith with the best matchup, and grinds more after a loss. It now fails if any trainer is left unbeaten. A `--solo` mode checks that the starter alone cannot clear Chapter One. Grinding battles run at six times speed through a test-only `Battle.setSpeed`.
4. **Results:** desktop passed (all five trainers with a team of four at levels 12 to 16; Odell won the first fight and lost the rematch; about 40 minutes). Phone (390×844) passed too: a team of three (Lumoth, Peeplet, Foxfern) took five tries at Odell, about 35 minutes. Solo checks: a lone Foxfern lost to Mira five times running, and a lone Kindlit lost to Bram 32 times running.

## Waiting on Derek

- **Play the new difficulty.** Is it the right amount of grinding? Mira and Odell are the walls. The trainers' teams are easy to tune in `npcsHearthmoss` and `npcsRoute2` in `src/game.js`.
- **Merge** the branch `claude/project-thread-psq748` when happy.

- **Title music:** only Derek can hear it. Is it too busy, too shrill, too loud, or right? Does the logo land on the beat?
- **Opening line:** "In the Calder Reach, nobody walks alone."
- **Item names:** Deep Balm, Pinebark Tea, Rousing Tonic, Bloom Bud.
- **Prices and trainer payouts** (in `ITEMS` in `src/battle_game.js`; trainers pay 16 × their top level, Cole pays 80).
- **New text:** the Provisioner's lines, Cole's payout line, and about 20 object descriptions on Route 2 and in the mine yard. All are in `docs/DIALOG.md`.

## Art merged but not yet in the game

New art does nothing until it is wired in (`tools/build_data.py`, then `python3 build.py --data`, then use it).

| Batch | What arrived | What it unlocks |
| --- | --- | --- |
| 3, interiors | `props_interior_home`, `props_interior_lab` | Backlog item 1: the player's house and Wren's lab as places to walk into. Needs an interior system first (rooms, doors, walls and floors drawn by the engine). |
| 4, item icons | Clearfruit, Mending Salve, Wildvein Sensor | Small job: show them in the bag and shop. Most items still have no icon. |
| 5, common outdoor | Flowers, plants, trees, rocks, cliffs, woodland, farm, roadside, water edge, large water pieces, a common mine entrance | Dressing for every area, and the material for enlarging Hearthmoss and Route 1. |
| Earlier | Dara Flint (walk, battle, portrait) | The Stone Gym battle. |

Left over from Batch 2, saved for inside the mine: support beams, hanging lantern, stalagmites, rail junction, support brace.

## Next up on the development side

In the order recommended to Derek on 25 November (the first item, harder fights, was done on 6 December). None of these is started.

1. **The Stone Gym battle with Dara Flint.** Stage it at the Gym door until interiors exist. Pitch her above Odell: the team now arrives at about level 12 to 16.
2. **Enlarge Hearthmoss and Route 1** using the Batch 5 art. This means splitting them into two areas and re-seating every Chapter One scene. The biggest job on the list.
3. **Interiors** for the house and lab, now that Batch 3 has arrived.
4. **Smaller items:** a player-facing battle speed option (the engine already supports it, see `Battle.setSpeed`), June's "Both of you" line when the team is bigger than two, wire the three item icons, selling to shops, a music theme each for Route 2 and Cindervale, more moves and traits, the remaining held items.

## Still needed from ChatGPT (art)

Asked for on 25 November and not yet delivered:

- **Mine interior set** (cave wall segments, pillars, rubble, ore seam, wall lamp with emissive mask, ladder, lift platform). This is the only thing blocking the mines.
- **The rest of the item icons:** Tether Orb, Deep Balm, Pinebark Tea, Rousing Tonic, Calder Fig, Trail Rations, Hunter's Lens, Coach's Belt, Growth Ring, Last Thread, Bloom Bud, the ember and water charms, a coin pouch.
- **Interior objects** for the Rest Lodge, the Provisioner and the Stone Gym.
- **People:** two miners, a foreman, a League official, a Hollow Order pamphleteer in ordinary clothes.

## Not tested, so treat with care

- Held items never seen triggering in a battle: Last Thread, Trail Rations, Hunter's Lens, Coach's Belt, the type charms, Growth Ring. Pinebark Tea and Rousing Tonic have not been used in a test.
- The new battle panel beside a trainer's portrait, and with the Resonance button showing (Resonance is locked).
- The opening in motion, and screens larger than 1920×1080 or a phone held sideways.

## Working on a different computer

1. Pull before starting: `git pull origin main`.
2. One-time setup: Git, Python 3, Node.js, then `pip install pillow playwright` and `playwright install chromium`.
3. Run both playthroughs after any change to gameplay, layout or input (commands are in `CLAUDE.md`).
4. Commit `dist/index.html` with every `src/` change. Update this file. Push when Derek says to.
5. In-game saves live in the browser on each device and do not travel.

## How to update this file

Keep it short and current; it is a snapshot, not a history. At the end of a session: change the date and where you worked, replace "Done in the last session", move anything Derek answered out of "Waiting on Derek" (and record the decision in `docs/HANDOFF.md` section 10), and re-order "Next up". Write for someone who was not there.
