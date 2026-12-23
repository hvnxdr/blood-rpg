# Blood RPG

A small Diablo-style action RPG written in [Blood](https://blood-lang.org), with SDL3 for the window, input and sound.
Every sprite, tile and sound is made by code, so there are no asset files.

You get one hero and one random crypt. Fight through it, collect gear, kill the Warden and leave by the stair.

## Run

Needs Blood 0.0.19, Clang 16+ and SDL3.

```sh
blood build -o build/blood-rpg
./build/blood-rpg
```

| Input | Action |
|---|---|
| Left click | Move, attack, pick up (hold to repeat) |
| Shift + left click | Attack without moving |
| Third swing in a row | A heavy blow that hits everyone in front |
| Space | Dodge towards the mouse; nothing can hurt you during it |
| Right click | Blood Bolt; in the bag, drop an item |
| Q / W | Life / mana potion |
| I / C / Tab | Inventory / character / map |
| Esc / P | Pause menu: resume, controls, new crypt or quit |
| F11 | Full screen |

Swords swing faster and crit more. Axes are slower, but every swing hits everyone in front and stuns heavy enemies sooner.

## Guide

```sh
./build/blood-rpg --guide           # open a clickable guide to every rule in your browser
./build/blood-rpg --guide out.html  # or save it somewhere
```

Its numbers and pictures come from the game itself, so they always match the build. The words are in `src/guide_text.blood`: update them when a rule changes.

## Develop

```sh
blood test --release              # rules, input and drawing
./build/blood-rpg --demo          # watch the bot play
./build/blood-rpg --simulate 100  # let the bot play 100 floors and print the results
./build/blood-rpg --shot a.bmp 30 # save a picture 30 seconds into a bot game
```

`--seed N` replays the same crypt.

| File | Holds |
|---|---|
| `src/sim.blood` | The rules: combat, monsters, loot, levels. No I/O, same seed gives the same game |
| `src/map.blood`, `src/items.blood` | Crypt layout and pathfinding; gear and affixes |
| `src/bot.blood`, `src/balance.blood` | The autoplay bot and the balance report |
| `src/gfx.blood`, `src/font.blood` | Software canvas, lighting and text |
| `src/figure.blood`, `src/tiles.blood`, `src/scene.blood`, `src/fx.blood` | Characters, tiles, the scene and effects |
| `src/sfx.blood` | Sound synthesis and mixing |
| `src/app.blood` | Mouse picking, HUD and panels |
| `src/guide.blood`, `src/guide_text.blood`, `src/guide_page.blood` | The guide: numbers and pictures, words, page design |
| `src/sdl.blood`, `src/main.blood` | SDL3 binding, main loop and options |

Monster numbers are in `breed` in `src/sim.blood`. After changing them, run `--simulate` and compare the win rate.
