# Idyll Lives

A home-building game with a living town, in the browser: you build and furnish a home, and its residents live in it on their own while you watch. Desktop only.

**▶ Play it in your browser: https://krecks.github.io/idyll-lives-demo/** (desktop Chrome, Edge, Brave or Firefox: the game needs WebGPU, and there is no WebGL fallback; Safari and iOS are not supported). The voices and the language model for residents' lines use WebGPU when they can and otherwise run on the processor (Settings, Voices, Runs on), where the language model writes too slowly for most lines.

## Screenshots

![A household at home in Live mode on a Saturday morning: the Wolfs talking by the dining table, with the household strip below](screenshots/live.jpg)

<table>
<tr>
<td width="50%"><img src="screenshots/night.jpg" alt="The same home at night, its lamps lit"><br><em>Night: the lamps light their rooms, switched on by residents as they come in or by a click.</em></td>
<td width="50%"><img src="screenshots/build.jpg" alt="Build mode with the catalog open"><br><em>Build › Furnish: 608 objects, every one generated in code.</em></td>
</tr>
<tr>
<td><img src="screenshots/neighbourhood.jpg" alt="Step 4 of a new game: the town's households as cards and as tags on the generated town, among its places, with fields round it"><br><em>A new game: a generated town and the households who live there.</em></td>
<td><img src="screenshots/creation.jpg" alt="Creating a resident: the Look tab, with face sliders and hair"><br><em>Creation: make your own household, from babies to elders.</em></td>
</tr>
<tr>
<td><img src="screenshots/town.jpg" alt="The town view over a main town: the square with its market and the church, shops with flats over them, terraces, a car park, and fields and the motorway beyond"><br><em>The town view: every building a home, flats or a place to go, and the whole town keeps living while you look at one home.</em></td>
<td><img src="screenshots/menu.jpg" alt="The main menu over the last world made, at golden hour, the motorway and a farm in front"><br><em>The main menu.</em></td>
</tr>
</table>

## Playing

Build a home and watch the people who live in it.

- **Start:** New game goes in five steps: the land (a countryside, a river valley, an island, …, shaped with brushes if you like), its streets (lanes, streets, avenues and one-way streets, and a motorway past the town where one fits) and zones, the town built from them, a household (one of the town's own or your own from **Creation**) and the home they move into: a house, or a flat over a shop or in a building of flats.
- **Live (L):** everyone in town works, makes friends, falls in love and grows older on their own, your household included, and gets about on foot, by bike or e-scooter, in the household's car or on a neighbour's lift, to work and to the town's places (the school, the café, the church and dozens more), each open in its own hours. Click a resident to see their needs and plans and to step in, or a building for its card (whose home it is or what the place is, and who is inside); leave the game alone and the camera follows what happens at home.
- **Build (B):** time stands still while you furnish (V), build walls, rooms, doors, windows and stairs (C), see how each room is doing (O) and shape the land (G).
- **A life:** 1000 jobs, 13 skills, a weekly planner (P), rent and bills, a garden to grow, and residents who can speak lines of their own (a voice model and a small language model, both run in the browser).

| Input | Action |
|---|---|
| Left-click | A resident: their panel · an object: what to do with it · a building: its card · the floor: walk there |
| Left- or middle-drag / right-drag / wheel | Rotate / pan / zoom (arrow keys and + / − too, once the view has the focus) |
| Space, 0–4 | Pause, game speed (4: super speed, 30×, 60× in quiet hours) |
| L / B | Live / Build |
| F · H · J · P · M | Follow · whole house · journal · planner · town map |
| Tab, double-click a card | Look at the next resident, follow one |
| Walk (resident panel) | Walk as them, seen from their eyes: W/S walk, Shift run, A/D turn, Q/E step aside (up and down stairs, sliding along walls), drag to look, F to use what's under the crosshair or talk to whoever is there (their socials, or Talk… to type to them; the language model answers), Esc to stop |
| E · Page Up/Down · Ctrl+Z/Y | Eyedropper · storeys · undo/redo (Build) |
| W | Walls up → cutaway → down |
| Esc | Step back, then the pause menu (save, load, settings) |

## Releases and problems

- **What's new:** the [releases](https://github.com/krecks/idyll-lives-demo/releases) carry each version's notes; the menu and Credits show the version you are playing.
- **Found a problem?** [Open an issue](https://github.com/krecks/idyll-lives-demo/issues). Press F8 in the game to save a debug report (a screenshot, the game's state, the build and recent errors) and attach it.

## Licence

This repository holds only the published game; its source is private. © 2026 krecks, all rights reserved ([LICENSE](LICENSE)). The game's third-party parts keep their own licences: `THIRD-PARTY-LICENSES.txt` and `assets/CREDITS.md` on the site list them.
