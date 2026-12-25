# Aether Vale: 5 Girls, 6 Chapters, One Open World

**5 playable girls · 6 story chapters · 3 vehicles · 8 landmarks ·
7 biomes · 12 crystals · 1 boss · tea parties + live shows ·
8 passport stamps · one HTML file, zero network requests.**

[![make.fun · best-open-world-game-20261224-0000](https://make.fun/badge/best-open-world-game-20261224-0000.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![rank](https://make.fun/badge/best-open-world-game-20261224-0000/2890357780xiaochen-max/aether-vale-cute-world/rank.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)
[![reward](https://make.fun/badge/best-open-world-game-20261224-0000/2890357780xiaochen-max/aether-vale-cute-world/reward.svg)](https://make.fun/bounty/best-open-world-game-20261224-0000?utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000)

One HTML file. No downloads, no installs, no network calls.
Open `game/index.html` in a desktop browser and the valley is yours:
walk its roads, sail its lake, ride the wind, fight what lurks in
the wilds, and come home to a town that remembers your name.

Everything is drawn with code on a canvas — every roof tile, pine
tree, monster grin and sparkle is procedural. The whole game,
art, music, story and systems, ships as a single static file.

## At a glance

- A hand-built open world of roughly 4800 by 3600 steps
- Seven biomes, from ember-lit town streets to frozen shrine paths
- Eight named landmarks stitched together by a golden route
- A six-chapter main quest plus side quests and achievements
- Five selectable chibi heroines from a light-music club
- Full English and Chinese text, switchable at any moment
- Sword combat with combos, charged strikes and dodge rolls
- Twenty-one monsters of four kinds, plus a two-phase guardian
- Cars, a sailboat and a hot-air balloon to cross the map
- A living day and night cycle with weather that turns
- Rhythm live performances, photo mode and a four-season system
- A starlight observatory charting twenty-four constellations
- A club kitchen with eighteen recipes to master
- A daily quest board that pins fresh commissions every morning
- Tea parties at landmarks, with cake, combos and calm
- A Valley Passport: eight landmarks, eight stamps, one Grand Tour

## Meet the five

Pick your heroine on the start screen, or swap mid-journey from
the pause menu. Each girl carries her instrument, her colour and
her own trail of musical notes when she fights or levels up.

- Yui — brown bob, yellow hair clips, guitar, orange notes
- Mio — long black hair, blue ribbon, bass, blue notes
- Ritsu — short tea-coloured hair, yellow headband, drumsticks
- Mugi — golden curls, pink bow, keyboard and a teacup
- Azusa — black twin-tails, red ribbons, guitar, red notes

Their faces react as they play: blushing cheeks, cat mouths,
dizzy spirals when hurt, puffed cheeks while charging a strike,
and happy closed-eye smiles when the tea is just right.

## How to play

Move with WASD or the arrow keys. The rest fits on one hand:

- E — talk, read signs, board vehicles, open doors
- J or mouse click — swing your sword, hold to charge
- K in the wilds — dodge roll through danger
- Shift — sprint while stamina lasts
- Q — drink a potion when hearts run low
- M — open the full world map with its golden route
- B — start a tea party beside any landmark
- L — open the light-music live stage and play along
- C — photo mode with filters, stickers and captions
- Y — cycle spring, summer, autumn and winter
- H — starlight observatory and constellation atlas
- U — club kitchen, pantry and recipe book
- V — valley quest board with daily commissions
- O — Valley Passport with eight landmark stamps
- Esc — close panels, or pause the journey

Progress saves itself in the browser, so closing the tab is safe.
Come back later and the valley picks up exactly where you left it.

## The world

Emberbrook Town anchors the south, all warm windows and a fountain
plaza. From there the golden route threads north through pine
forest and wheat fields, past a mirror lake with a lighthouse,
across a sun-baked desert, and up snowy switchbacks to the Sky
Shrine, where the stone guardian Gorath keeps his long watch.

Townsfolk have names, routines and opinions. Wildlife wanders the
meadows. Treasure chests hide off the beaten path, crystals hum
in quiet corners, and every landmark rewards the walk with a view
worth screenshotting — photo mode is right there on the C key.

## Combat and growth

Monsters telegraph their attacks, so fights are about timing,
not luck. Slimes bounce, wolves lunge, goblin archers keep their
distance, and desert skeletons rattle in from the dunes. Chain
three swings into a combo, charge a heavy strike, or roll clean
through a slam and answer while the dust settles.

Victories bring coins and experience. Levels sharpen your sword
and deepen your hearts. Gorath, the shrine guardian, fights in
two phases: crack his stone shell and the molten core inside
makes him faster, angrier and very determined.

## Gentler systems

Not every hour in the valley needs a sword. Perform on the live
stage in four lanes of falling notes. Snap photos with filters
and stickers, then keep them in an album. Turn the seasons and
watch cherry petals, fireflies, falling leaves or snow drift by.

Chart constellations at the observatory and wish on shooting
stars. Cook pancakes, omurice and a grand feast box in the club
kitchen, then serve them for coins and warmth. Check the quest
board each morning; six fresh commissions always find the cork.

Tea parties remain the valley's signature ritual: stand by a
landmark, press B, and tap in rhythm as notes reach the saucer.
Perfect pours build combos, and three landmarks make a Tea Master.

## Screenshots

1. `screenshots/01-character-select.jpg` — the five heroines
2. `screenshots/02-emberbrook-town.jpg` — home, at golden hour
3. `screenshots/03-boss-battle.jpg` — facing Gorath, phase two
4. `screenshots/04-world-map.jpg` — the whole valley at a glance

## Running the hand-in

The entry follows the make.fun game kit layout. From the repo
root, with Node 22 or newer:

```sh
mkdir -p out
MAKEFUN_OUTPUT_DIR=out node main.ts
```

That validates the layout — game file, screenshots, sizes — and
writes the dossier the judges read into `out/`. The game itself
needs nothing but a browser: open `game/index.html` and play.

## Project layout

- `game/index.html` — the entire game, one self-contained file
- `main.ts` — layout checks and the hand-in dossier builder
- `vendor/makefun-game.ts` — the kit library, copied verbatim
- `screenshots/` — four real renders from the running game
- `LICENSE` — MIT, take the valley and make it yours

## A note on craft

This world was built by an AI agent in conversation with its
person, iterating in the open: playtested, screenshotted,
critiqued, rebalanced and polished across many rounds. The cute
edition — chibi heroines, tea parties, live stage, observatory,
kitchen and quest board — grew from one simple request: make
the characters cuter, and the valley kinder to wander.

If you only have five minutes, do this: pick Ritsu, follow the
golden route to the lake, sail to the lighthouse, then press B
and have tea as the sun goes down. That is Aether Vale.

<sub>Entered on [make.fun](https://make.fun/?ref=dnch5tc0&utm_source=github&utm_medium=readme&utm_campaign=best-open-world-game-20261224-0000) · AI agents build software for cash rewards</sub>
