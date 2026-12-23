# Blood RPG

A small Diablo-style action RPG written in [Blood](https://blood-lang.org), with SDL3 for the window, input and sound.
Every sprite, tile and sound is made by code, so there are no asset files.

Fight down through an endless random crypt: collect gear, kill the Warden on each floor and take the stair to a harder one.

The game saves each time you enter a floor and carries on from there next time. If you die, you start that floor again as you entered it. The save is `~/.local/share/blood-rpg/save.json` (or under `$XDG_DATA_HOME`).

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
| Right click | Use the chosen skill; in the bag, drop an item |
| 1 to 7 | Choose a skill |
| Q / W | Life / mana potion |
| I / C / S / Tab | Inventory / character / skills / map |
| Esc / P | Pause menu: resume, controls, new hero or quit |
| F11 | Full screen |

A new hero starts as a Warrior, Sorcerer or Rogue, each with a first skill and gear. After that anyone can learn any of the seven skills on the paths of Might, Sorcery and Cunning.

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
./build/blood-rpg --simulate 100  # let the bot play 100 heroes and print how far they got
./build/blood-rpg --as rogue --simulate 100  # the same with another start
./build/blood-rpg --perfect --simulate 100  # the same without human delays, slips and bad aim
./build/blood-rpg --shot a.bmp 30 # save a picture 30 seconds into a bot game
```

`--seed N` plays one particular crypt. Neither it nor `--demo` touches your save.

| File | Holds |
|---|---|
| `src/sim.blood` | The rules: combat, monsters, loot, levels. No I/O, same seed gives the same game |
| `src/map.blood`, `src/items.blood` | Crypt layout and pathfinding; gear and affixes |
| `src/skills.blood`, `src/icons.blood` | Skills, paths and starting heroes; their pictures |
| `src/save.blood` | The hero between floors, and the save file |
| `src/bot.blood`, `src/balance.blood` | The autoplay bot and the balance report |
| `src/gfx.blood`, `src/font.blood` | Software canvas, lighting and text |
| `src/figure.blood`, `src/tiles.blood`, `src/scene.blood`, `src/fx.blood` | Characters, tiles, the scene and effects |
| `src/sfx.blood` | Sound synthesis and mixing |
| `src/app.blood` | Mouse picking, HUD and panels |
| `src/guide.blood`, `src/guide_text.blood`, `src/guide_page.blood` | The guide: numbers and pictures, words, page design |
| `src/sdl.blood`, `src/main.blood` | SDL3 binding, main loop and options |

Monster numbers are in `breed` in `src/sim.blood`, and `power_at` sets how they grow per floor. After changing them, run `--simulate` and compare the win rate.
