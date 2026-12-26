# Bug Fixes and Known Issues

Each fix lists what we saw, what caused it and what changed. Unless an entry says otherwise, they were tested in the Vita3K emulator.

## Fixed

### Models and Textures

**Sniper rifles were completely black**
- **Cause:** weapon materials read one channel of the base texture as grayscale. The sniper materials read blue, which our converter leaves empty because blue controls the glow.
- **Fix:** switched all 33 affected materials to read the green channel.

**Elemental guns glowed all over**
- **Cause:** the glow was reading a texture whose blue channel was full.
- **Fix:** the converter now always writes zero to the blue channel of that texture.

**Hard lighting line across a psycho's chest**
- **Cause:** the normal map was converted with the wrong settings, including a compression format that lit the model wrongly.
- **Fix:** corrected the settings and used PVRTC 2BPP for the normal map instead of DXT1.

### Maps

**The first map was far too dark**
- **Cause:** the light position was written one byte out of place.
- **Fix:** corrected the offset.

**Continue crashed or mixed up textures**
- **Cause:** our map replaced models that the game was still using.
- **Fix:** left those 22 models alone.

**Visible brightness borders on the Skag Gully ground**
- **Cause:** each piece of converted ground has one texture instead of a blend, and the source textures differ in brightness by up to three times.
- **Fix:** the light at each ground corner now makes up the difference, calculated in linear light. Borders between different colors can still be seen.

**The game hung while loading a changed package**
- **Cause:** the package's real size did not match the size listed in the game's file table.
- **Fix:** the table entry is updated whenever a package changes size.

### Menu, Saves and Videos

**The menu showed the wrong view after quitting a game**
- **Fix:** the Borderlands 1 menu view now comes back after quitting.

**Continue hung on a saved game**
- **Cause:** the save stores the last travel station. Each station points to the one before it, and that chain led to a Borderlands 2 map that was no longer there.
- **Fix:** linked the stations only to maps that are in the build.

**Converted intro videos did not play**
- **Cause:** the tools we found did not make the version of the Bink format that the Vita game uses.
- **Fix:** wrote our own converter. All four videos play with picture, sound and subtitles.

## Known Issues

- [ ] Skag Gully: sand turns to gravel too soon, with harder edges than on PC
- [ ] A sight part floats in the air while a Jakobs shotgun reloads
- [ ] The intro videos cannot be skipped
- [ ] Heroes still have Borderlands 2 skills
- [ ] Some menus still have the Borderlands 2 layout and text style
- [ ] The menu scene has black gaps and wrong-looking floor on a real Vita. The cause is not known yet

Enemy AI is switched off on purpose for testing, so it is on the [checklist](README.md#checklist) rather than in this list.
