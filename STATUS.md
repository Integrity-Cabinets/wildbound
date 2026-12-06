# Wildbound: where we left off

**Read this first, on any computer or in any chat.** It is the running record of what was just done, what is waiting on Derek, and what comes next. Update it at the end of every working session and push it with the work.

- Play the current build: https://integrity-cabinets.github.io/wildbound/dist/index.html
- This file, as plain text for a chat that cannot open the repo: https://raw.githubusercontent.com/Integrity-Cabinets/wildbound/main/STATUS.md
- How the project works: `CLAUDE.md` (rules and layout) and `docs/HANDOFF.md` (full handoff, story canon, decisions).
- Art requests for ChatGPT: `docs/ART_WISHLIST.md`. Every line of in-game text: `docs/DIALOG.md`.

Last updated: 6 December 2026, from a Claude cloud session (branch `claude/project-thread-jjgkzz`, not merged yet).

## State of `main`

Everything below is merged, pushed and live on the play link.

- Chapter One is playable start to finish: Hearthmoss Village, Route 1, Route 2, and a first pass of Cindervale City.
- Both full playthrough tests passed on desktop and on a 390×844 phone at commit `019683c` (25 November). The three art merges since then changed `assets/` and `art/` only, so the game is unchanged.
- `python3 tools/check_assets.py` reports 295 files, 0 problems.

## Done on 6 December (branch, waiting on Derek to merge)

- **Batch 4 item icons wired in.** Clearfruit and Mending Salve show in the bag (overworld and battle), the hold menu and the Provisioner's shop. Mending Salve's new icon replaces the old potion stand-in. The Wildvein Sensor shows with its icon in the bag while you carry it. Both playthroughs passed on desktop and phone; asset check 0 problems. Items without art (Deep Balm, Pinebark Tea and the rest) still show no icon, so their rows sit a little left of the ones with icons.

## Done in the session before (25 November)

1. **Money, shop, items.** Currency is "marks" (approved by Derek). Trainers pay on a win. The Provisioner in Cindervale sells items. Pick-ups are scattered through all three areas.
2. **Held items.** A Kith can carry one item that acts by itself in battle. Give, swap and take from the party or bag menu.
3. **Level-up stat card.** After a level-up the battle shows each stat's new value and its gain.
4. **Route 2 and mines art (Batch 2) wired in.** Route 2 turns upland toward Cindervale. Cindervale has a mine entrance and yard behind the rope fence. The mine cannot be entered yet.
5. **UI lift.** Larger, animated menus, Kith cards, level-up card, dialog and battle panels. Panels scale up on big monitors.
6. **Animated opening and title theme.** A tap-to-begin screen, a nine-second skippable opening, and a synthesized title tune. All three are placeholders Derek wants to revisit.
7. **Battle panel moved** to the bottom right as a low, wide strip on desktop, at Derek's request. Phones are unchanged.

## Waiting on Derek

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
| 5, common outdoor | Flowers, plants, trees, rocks, cliffs, woodland, farm, roadside, water edge, large water pieces, a common mine entrance | Dressing for every area, and the material for enlarging Hearthmoss and Route 1. |
| Earlier | Dara Flint (walk, battle, portrait) | The Stone Gym battle. |

Left over from Batch 2, saved for inside the mine: support beams, hanging lantern, stalagmites, rail junction, support brace.

## Next up on the development side

In the order recommended to Derek on 25 November. He said he would queue these up; none is started.

1. **Make the fights hold up.** The test bot still clears Chapter One with one Foxfern at level 11. Derek does not want the game beatable with one Kith. Rework trainer teams, levels and move choices on Routes 1 and 2. Do not make fights easier to suit the bot; players are expected to catch more Kith and to grind.
2. **The Stone Gym battle with Dara Flint.** Stage it at the Gym door until interiors exist.
3. **Enlarge Hearthmoss and Route 1** using the Batch 5 art. This means splitting them into two areas and re-seating every Chapter One scene. The biggest job on the list.
4. **Interiors** for the house and lab, now that Batch 3 has arrived.
5. **Smaller items:** selling to shops, a music theme each for Route 2 and Cindervale, more moves and traits, the remaining held items.

## Still needed from ChatGPT (art)

- **Kith art (approved by Derek on 6 December):** Wave 2 (#24–#35), Wave 3 (#36–#51) and a Calderon concept sheet. Briefs are in `docs/KITH_ROSTER.md` sections 5, 5b and 6, and listed in `docs/ART_WISHLIST.md` section 1b. The type plan for #52–#180 is `docs/KITH_ROSTER_PLAN.md`; each stretch leans toward a theme but stays mixed.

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
