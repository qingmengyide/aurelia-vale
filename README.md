# aurelia-vale

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/qingmengyide/aurelia-vale/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/qingmengyide/aurelia-vale/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

**Aurelia Vale** is a complete open-world RPG I wrote as one self-contained HTML file — open it and walk out of Emberfall Town, no install, no server, no network. The world is 5,200 × 3,800 pixels of hand-placed regions stitched together by roads: **Emberfall Town** with its 26 timber houses, the pine-dark **Whisperwood**, **Frostpeak Heights** where snow falls and something ancient sleeps, the **Sunspear Dunes**, **Gullhaven Coast** with its port and treasure-washing tide, and the **Aurelia Meadows** in between — plus Mirror Lake, a windmill, a bandit camp, a crystal cavern and a dragon roost, ten named landmarks in all, every one of them reachable on foot.

Pick a hero — **Knight** (Whirlwind), **Ranger** (Arrow Rain) or **Mage** (Starfall) — then take quests from the seven named NPCs: slimes at the gate, aether crystals for Sage Iona, wolves in the wood, bandits tolling the east road, sunken chests along the coast, and finally the Frostpeak Golem. Six enemy kinds roam their home regions with chase AI, health bars and crits; kills pay XP and gold, level-ups restore you, chests and crystals glow on the ground and on both maps. A full day/night cycle turns over the Vale with dawn and dusk light, and the weather rolls through clear skies, rain, mist and golden hour.

Everything stays on screen at once: region, clock, weather and temperature top-left; a live minimap top-right; the quest tracker with progress and rewards; portrait with HP/MP/XP bars; a six-slot hotbar with cooldowns; combo counter; gold, kills, chests, crystals and quest totals. Press **M** for the full world map — regions, roads, landmarks, quest givers, unopened chests and a dashed route to your tracked objective — or **I** for your backpack. All art is procedural canvas, all sound is WebAudio synth, zero external requests.

## Run it

Open `game/index.html` in any desktop browser. Or build the submission dossier:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## Controls

| Input | Action |
|---|---|
| WASD / arrows | Move |
| Shift | Sprint |
| J / mouse click | Attack |
| K | Class skill (28 MP) |
| E | Talk, accept quest, open chest, take crystal |
| R | Drink potion |
| B | Buy potion (near Mira the Smith, 30 gold) |
| M | World map |
| I | Backpack |
| Q | Track next active quest |

Screenshot presets: `?shot=world` (cover — meadow road ambush, full HUD), `?shot=boss` (Frostpeak Golem fight in the snow), `?shot=map` (full world map with roads and landmarks), `?shot=menu` (hero select).
