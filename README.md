# Borderlands 1 for PlayStation Vita

An unofficial project to play Borderlands 1 content on a PlayStation Vita, using the Borderlands 2 Vita engine.

**Status:** work in progress. You cannot play the game from start to finish, there is no download, and there is no release date. The app has been tested on a real Vita, where it starts. The results below come from the Vita3K emulator. Map and speed results from the handheld have not been published yet.

- [Development log](DEVLOG.md)
- [Bug fixes and known issues](BUGFIXES.md)
- [Project page](https://vitaportlab.com/projects/borderlands-1-vita/) and [guides](https://vitaportlab.com/guides/) on VitaPort Lab

This repository holds the project's logs and notes. There is no source code here yet.

## How It Works

Borderlands 1 never came to the Vita, but Borderlands 2 did, and both games use Unreal Engine 3. This project keeps the Borderlands 2 Vita engine and converts Borderlands 1 content into the formats it can load.

Our own tools read models, textures and terrain from a personal PC copy of Borderlands 1 and convert them for a personal Vita copy of Borderlands 2. If anything is ever shared, it will be code only, never game files.

## What Works in the Emulator

| Area | State |
|---|---|
| Heroes | Roland, Lilith, Mordecai and Brick are in |
| Weapons | Pistols, SMGs, rifles, shotguns and sniper rifles are in the main build |
| Maps | Parts of Fyrestone and Skag Gully, with travel in both directions |
| Quests | "Fresh Off The Bus" and "The Doctor Is In", started by walking into an area rather than talking to someone |
| Menu and HUD | Borderlands 1 scene behind the main menu, plus converted HUD art |
| Videos | The intro videos are converted and play with subtitles, plus a new 3D Vita launch clip |

## Checklist

Ticked items work in the emulator, apart from the first start on a real Vita. The rest are in rough working order, with no dates, because testing on a real Vita may change the plan.

### Done

- [x] Load converted Borderlands 1 models, textures and maps in the Borderlands 2 Vita engine
- [x] Put Roland, Lilith, Mordecai and Brick in the game
- [x] Convert the Fyrestone area and start a new game there
- [x] Add Skag Gully, with travel to and from Fyrestone
- [x] Make "Fresh Off The Bus" and "The Doctor Is In" playable, with saving
- [x] Add pistols, SMGs, rifles, shotguns and sniper rifles
- [x] Add the first enemies: psychos and a marauder that take damage, drop loot and respawn
- [x] Convert the intro videos
- [x] Put a Borderlands 1 scene behind the main menu and convert the HUD art
- [x] Start it on a real Vita for the first time

### To Do

- [ ] **Next:** publish map and speed results from a real Vita
- [ ] **In progress:** finish Skag Gully, where gravel still spreads too far over the sand and the rest of the map needs a close look in the game
- [ ] Test the launchers in the game (already converted)
- [ ] Make every menu match Borderlands 1, including the layout and text style
- [ ] Replace the Borderlands 2 skill trees and action skills with the Borderlands 1 ones
- [ ] Add enemies to Skag Gully, including skags
- [ ] Turn on enemy AI, which is off for testing
- [ ] Let quests start by talking to characters instead of walking into an area
- [ ] Test alien, unique and legendary guns
- [ ] Test the converted guns as normal loot drops
- [ ] Test the remaining SMG and rifle reloads, and how the guns look in third person
- [ ] Fix small reload faults, such as a sight part left floating on Jakobs shotguns
- [ ] Make the intro videos skippable
- [ ] Compare every model and texture with the PC version
- [ ] Add more maps, quests and enemies

## Independence Notice

This is an unofficial project. This repository holds notes only. It does not contain, link to or distribute game files, converted assets or retail binaries. Borderlands is a trademark of Gearbox Software, LLC and 2K / Take-Two Interactive Software, Inc., who are not affiliated with or endorsing this project.
