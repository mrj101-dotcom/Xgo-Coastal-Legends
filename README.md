# Coastal Legends

© 2026 Joel Garland / Xgo — All rights reserved. Do not copy, redistribute or use commercially without permission.

An original, single-file HTML5 coastal-city game. Open `game.html` in any modern browser — no install, no server, no account needed.

**You are Cole Mercer** — dark jacket, jeans, boots, short dark hair. The same look in every scene, unless the story requires a change. A courier job on the coast turns into a ten-mission run across Luxury Beach, Ocean Drive, Downtown, the Financial District, the Harbor, the Airport, the Industrial Zone, the Casinos, the Bridges and the Luxury Mansions.

## How to play

1. Open `game.html` (double-click, or serve the folder with any static server).
2. Tap **START GAME**.
3. Follow the gold mission marker and the objective line at the top-left. Finish a mission to unlock the next one, in order, 1–10.
4. The story ends after Mission 10, **Final Stand at the Mansions**.

## Controls

| Action | Touch | Keyboard |
|---|---|---|
| Walk / run | Left thumbstick (push further to run) | WASD / arrow keys |
| Shoot | Red SHOOT button (hold) | Space (hold) |
| Enter / exit vehicle | ENTER VEHICLE / GET OUT button | E |
| Reload | RELOAD button | R |
| Interact | ACT button | E near a car |

Drive by walking up to a car on the road and tapping ENTER VEHICLE. While driving, the thumbstick steers and accelerates, and your speed shows in km/h at the bottom-right. Tap GET OUT to leave the car.

## Missions (in order)

1. **Beachfront Pickup** — collect 3 parcels on Luxury Beach.
2. **Ocean Drive Getaway** — take a car on Ocean Drive and drive to the marker.
3. **Downtown Deal** — reach the Downtown deal spot.
4. **Financial District Heist** — defeat 4 vault guards, then reach the marker.
5. **Harbor Escape** — drive to the Harbor docks.
6. **Airport Runway** — cross the runway to the departure marker.
7. **Industrial Zone Sabotage** — smash 5 crates, then reach the marker.
8. **Casino Night** — collect 4 chip cases in the Casinos district.
9. **Bridge Chase** — drive across the Bridges district to the far marker.
10. **Final Stand at the Mansions** — defeat 6 rivals, then reach the final marker.

Each mission pays $200 on completion, plus money picked up along the way.

## HUD

- **Health bar** and **armor bar** (top-left)
- **Wanted stars, 1–5** — stars rise when you commit crimes (stealing a car, defeating rivals); they fall when you lay low for a while
- **Weapon icon, ammo counter** (e.g. `Pistol — 12/48`), **money counter**
- **Mission objective line** with progress (e.g. `2/3`)
- **Minimap** (top-right; 56 px on phones, larger on desktop) with the gold mission marker and your position
- **GPS route marker** — a dashed gold line from Cole to the mission target
- **Vehicle speed** in km/h while driving
- Interaction prompts via the ENTER VEHICLE / ACT buttons

## Pickups & combat

- **Health** (green `+`), **ammo** (gold `A`), **money** (gold `$`) pickups are scattered near mission targets.
- **Crates and barriers** are destructible — shoot them to break them.
- Police cars appear when your wanted level reaches 2 stars or more and will chase you.
- Traffic cars cruise the roads; pedestrians wander the districts and scatter from trouble.

## Phone-first layout

Designed for a 375 px-wide phone (Galaxy A17 5G size): thumbstick bottom-left, face buttons bottom-right with no overlap, slim HUD, small 56 px minimap, safe-area padding, no horizontal scrolling. Works with touch or keyboard, portrait or landscape.

## Honest limits

- **Original only.** All art is drawn in code on canvas; all names, characters, districts and story are original. There is no Rockstar Games / GTA affiliation, and no Rockstar / GTA logos, characters, text, assets or code are used. The feel and layout are inspired by open-world city games in general.
- **Demo game.** This is a single-file demo, not a commercial release. Difficulty, traffic and police AI are simple by design.
- **No real money.** Money in the game is in-game coins only. There is no real-money store, no gambling, and nothing can be bought or sold for real money.
- **No online features.** No accounts, no multiplayer, no data leaves your device.

## Files

- `game.html` — the complete playable game (single file)
- `README.md` — this file
- `GAME-DESIGN.md` — scene-by-scene design, image prompts, video prompts and voice-over lines for all 10 missions

## Testing

See `GAME-DESIGN.md` / the test report in the delivery notes: `node --check` on the extracted game script, plus jsdom checks that the game loads, all 10 missions are defined in order, HUD elements are present, the player is drawn third-person from behind, vehicles can be entered/exited, wanted stars update, pickups work, and the layout fits 375 px with no overlap.

## Contribute

Want to help add to this project? See [CONTRIBUTING.md](CONTRIBUTING.md). Contributions are welcome via pull request and are licensed to Joel Garland / Xgo — see CONTRIBUTING.md for details.
