# Development Log

## Timeline

Oldest first. The development log below covers the December conversion work in detail.

### July 2026 — Is It Possible?

Planning started with one question: are Borderlands 1 and Borderlands 2 close enough for one engine to run both? That meant looking at whether they share the same engine calls, mesh formats and texture processing.

### August to October 2026 — Working Through the Possibilities

We kept chipping away at different ways it could work. Alongside the planning, apps were used to test the Vita's capabilities.

### November 2026 — Testing the Vita

Testing with apps picked up. It covered memory limits, textures, shaders, sound and controls, which are all things a big game depends on.

### 1 to 22 December 2026 — More Testing

App testing continued, and we looked at how the Vita manages its processor and graphics speeds.

### 23 to 26 December 2026 — Converting Borderlands 1

The first Borderlands 1 map loaded in the Borderlands 2 Vita engine, in the emulator. The heroes, first enemies, two quests, five gun types and a second map followed.

### Now — A Real Vita

The app has been tested on a real Vita, where it started for the first time. Map and speed results from the handheld have not been published yet.

## Development Log

Newest first. The results below come from the emulator unless an entry says otherwise.

### 26 December 2026 — Snipers and a Better Skag Gully

- Sniper rifles from all five manufacturers are now in the main build.
- Skag Gully has been rebuilt. Its ground brightness now matches the PC version in side-by-side renders, and the missing far rocks, crystals and cactus are in place.
- The new map loads in the game with no scrambled textures around the start area. We have not checked the rest of it up close in the game yet.
- One difference is still visible: sand turns to gravel too soon, with harder edges than on PC.
- A new launch clip with a 3D model of a Vita plays after the Gearbox logo, then hands over to the main menu.
- It then started on a real Vita for the first time. Map and speed results from the handheld have not been published yet.

### 25 December 2026 — Five Gun Types

- SMGs and rifles from every manufacturer went into the main build. They can be held, aimed and fired, and the rifle scopes work.
- Shotguns from all five manufacturers followed. One fault remains: a sight part floats in the air while a Jakobs shotgun reloads.
- Sniper rifles first came out completely black. Their materials read a colour channel that was empty after conversion. Reading the green channel instead fixed all 33 materials.
- Launchers are converted and pass our file checks, but we have not fired one in the game.
- The sniper fix and the ground fix are explained in [BUGFIXES.md](BUGFIXES.md).

### 25 December 2026 — Heroes, Menu and a Second Map

- Roland, Lilith, Mordecai and Brick replaced the Borderlands 2 heroes. Their skills are still from Borderlands 2.
- The main menu gained its Borderlands 1 scene, with the moon, billboard, shacks and rocks. The HUD and menu art were converted too.
- Skag Gully became the second map. You reach it through the Fyrestone exit and can travel back.
- "The Doctor Is In" became the second working quest, and its progress survives saving and quitting.
- A marauder and a psycho now stand at the Fyrestone entrance. They take hits, drop loot and respawn, with their AI switched off for testing.
- Two bugs fixed: the menu showed the wrong view after quitting a game, and Continue hung because of the travel station name stored in the save.

### 24 December 2026 — First Enemy, First Quest

- The first Borderlands 1 enemy, a psycho, spawned in the test map. It takes normal and critical hits, dies, drops loot and respawns.
- A hard lighting line across its chest came from the wrong normal map settings.
- Fyrestone was converted, and a new game now starts there. Salvador stood in as the hero until the real four were ready.
- The first Borderlands 1 pistol, a Basic Repeater, can be held, aimed, fired and reloaded.
- "Fresh Off The Bus" worked from a new game through to its reward of $10 and 71 XP, and the save loaded correctly afterwards.
- We wrote our own video converter, because the tools we found did not make the version of the Bink format that the Vita game uses. All four intro and logo videos play with picture, sound and subtitles.

### 23 December 2026 — The First Borderlands 1 Map

- After months of planning, the hands-on work started: loading Borderlands 1 content in the Borderlands 2 Vita engine.
- We first checked that the unmodified game ran in the emulator, then placed six Borderlands 1 props in a test map.
- Next came a whole sewer arena made of 108 models, with solid floors, walkable stairs and the original textures.
- The map was far too dark at first, because the light position was written one byte out of place.
- Continue also crashed or mixed up textures, because our map replaced models the game was still using. Leaving those 22 models alone fixed it.
- By the end of the day you could travel in, save, quit, continue and travel out again.
