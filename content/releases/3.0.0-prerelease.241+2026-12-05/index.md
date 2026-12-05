---
title: "3.0 Prerelease 241 2026-12-05"
description: ""
date: 2026-12-05T21:05:24Z
assets: 
  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.241%2B2026-12-05/3.0.0-prerelease.241%2B2026-12-05-linux-aarch64.tar.gz"
    name: "3.0.0-prerelease.241+2026-12-05-linux-aarch64.tar.gz"
    platform: linux-aarch64
    size: 34180244

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.241%2B2026-12-05/3.0.0-prerelease.241%2B2026-12-05-linux-x64.tar.gz"
    name: "3.0.0-prerelease.241+2026-12-05-linux-x64.tar.gz"
    platform: linux
    size: 34977930

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.241%2B2026-12-05/3.0.0-prerelease.241%2B2026-12-05-mac-universal.dmg"
    name: "3.0.0-prerelease.241+2026-12-05-mac-universal.dmg"
    platform: mac
    size: 40926683

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.241%2B2026-12-05/3.0.0-prerelease.241%2B2026-12-05-windows-arm64.zip"
    name: "3.0.0-prerelease.241+2026-12-05-windows-arm64.zip"
    platform: windows-arm64
    size: 37002034

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.241%2B2026-12-05/3.0.0-prerelease.241%2B2026-12-05-windows-x64.zip"
    name: "3.0.0-prerelease.241+2026-12-05-windows-x64.zip"
    platform: windows-x64
    size: 36533143

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.241%2B2026-12-05/3.0.0-prerelease.241%2B2026-12-05-windows-x86.zip"
    name: "3.0.0-prerelease.241+2026-12-05-windows-x86.zip"
    platform: windows-win32
    size: 34589884
prerelease: true
id: 470752088
tag_name: "3.0.0-prerelease.241+2026-12-05"
channel: '3'
tags:
  - releases
---

# Bug Fixes

- Screens in older quests set to no music played the DMap's music [`355f74d55`](https://github.com/ZQuestClassic/ZQuestClassic/commit/355f74d55ef67779e8adb00d373a4c121ae5683c)
   &nbsp;
   >Screens in quests made before the new music system that were set to play no music instead played their DMap's music. For example, the title music kept playing through the intro screens of "Panoply of Calatia".  
   >
   >Regressed in 3.0.0-prerelease.157+2026-01-20 ([25814a1e7f](https://github.com/ZQuestClassic/ZQuestClassic/commit/25814a1e7f)). 
   >
- Enemies in quests from 2.50 betas lost half of their flags [`2dbe68584`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2dbe685842eb9dc949ef64f8acb81fb4dd2530bd)
   &nbsp;
   >Quests last saved in a 2.50 beta (from before 2010) lost the flags that make an enemy flash, blink or be transparent, and the ones that pick which enemies a screen uses for its zoras, falling rocks, traps, statue fire and Ganon. So those screens had none of them, and bubbles did not flash. For example, the lake in "Language. Sex. Violence. Other? (Exate Edition)" had no zoras.  
   >
   >Regressed in 3.0.0-prerelease.62+2024-08-15 ([4124b2982c](https://github.com/ZQuestClassic/ZQuestClassic/commit/4124b2982c)). 
   >
- Two quest rules were forced on for quests saved in 2.55.15+ [`c3fc4c0ce`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c3fc4c0ce00f7be08ae262adc451535ceefd6177)
   &nbsp;
   >Quests saved in 2.55.15 or later with `Chests, Signposts, Lockblocks Work Above Layer 2` or `Broken Large Armos Anim` turned off had them turned back on when loaded.  
   >
   >Regressed in 3.0.0-prerelease.193+2026-06-06 ([a677f29140](https://github.com/ZQuestClassic/ZQuestClassic/commit/a677f29140)). 
   >
- Prevent freeze when another program cut short a file being read [`943dae7a5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/943dae7a5ebc90125c20e294024eca2877e83371)
   &nbsp;
   >Reading a file that another program emptied or shortened at the same moment never finished, and the program sat at full CPU forever. This mostly hit the config file, which every copy of the player rewrites as it closes: with several copies running at once (as the replay tests do), one could freeze on exit.  
   >
   >Bug present since at least 2.53-Beta-11 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1)). 
   >
- Settings could be wiped when two copies of the program ran at once [`86a3e1867`](https://github.com/ZQuestClassic/ZQuestClassic/commit/86a3e186786879d10720fd6b7410d02a328fe5d1)
   &nbsp;
   >A settings file was saved by emptying it and writing it out again. A second copy of the program (or the launcher, or another replay in a parallel test run) that loaded the file at that moment got no settings, or only the first few, and saved that back later - losing the rest.  
   >
   >Bug present since at least 2.53-Beta-11 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1)). 
   >

### Player

- Blasts from exploding enemies flew away instead of blowing up [`462b08918`](https://github.com/ZQuestClassic/ZQuestClassic/commit/462b08918a3500ec145bbfae279241a0eaeb375a)
   &nbsp;
   >An enemy with one of the 'Explode' defense outcomes leaves a bomb blast behind when hit. If the enemy also fires a weapon that moves (rocks, magic, fireballs...), the blast moved at that weapon's speed, so it left the enemy's position, never went off and hurt nothing. The same went for the blasts of the 'Transform Effect' enemy attribute.  
   >
   >Regressed in 3.0.0-prerelease.67+2024-09-07 ([36f92c7bfc](https://github.com/ZQuestClassic/ZQuestClassic/commit/36f92c7bfc)). 
   >
- `Audio->MIDI` was stale after level music changed when headless [`ff8990811`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ff89908110a3d361dc1b7a85b7ba338926dd15bf)
   &nbsp;
   >Without a window (as replays run in CI), the level music did not update which MIDI is current. So Audio->MIDI, and the checks for whether a music is already playing, saw something else than in a window, and a script could act differently in a replay than when it was recorded.  
   >
   >Bug introduced when headless mode was added in 2.55-alpha-116 ([4d17ccf7f7](https://github.com/ZQuestClassic/ZQuestClassic/commit/4d17ccf7f7)). 
   >
- Exploding enemies made the wrong sound, or none [`5b96cb2ad`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5b96cb2ad17708f1c98bb9b19e6a42ca7ae491e4)
   &nbsp;
   >The blast left by an enemy with one of the 'Explode' defense outcomes played the special sound of that enemy's weapon instead of the bomb blast sound: the boomerang sound for a goriya, and nothing at all for most other enemies.  
   >
   >Regressed in 3.0.0-prerelease.69+2024-09-16 ([9fd9f4a3df](https://github.com/ZQuestClassic/ZQuestClassic/commit/9fd9f4a3df)). 
   >
- Control schemes could be lost when two copies ran at once [`754db1d01`](https://github.com/ZQuestClassic/ZQuestClassic/commit/754db1d01ce76a0af2b51f8fa3bdba27506f9f0e)
   &nbsp;
   >The control schemes file was saved by emptying it and writing it out again, and the player saves it every time it closes. A second copy of the player starting at that moment found no schemes, made a new one from the old settings, and saved that - losing the custom schemes.  
   >
   >Bug introduced when multiple control schemes were added in 3.0.0-prerelease.152+2025-12-24 ([157e0bbff4](https://github.com/ZQuestClassic/ZQuestClassic/commit/157e0bbff4)). 
   >

### ZScript

- `Screen->MIDI` and `mapdata->MIDI` read 0 for a silent screen [`4c67ecd73`](https://github.com/ZQuestClassic/ZQuestClassic/commit/4c67ecd73ad81632f603400a6ec9e1319270f574)
   &nbsp;
   >The deprecated Screen->MIDI and mapdata->MIDI read 0 (the level 9 music) for a screen set to play no music, instead of -3. A script that saved the value and wrote it back later made a silent screen play the level 9 music.  
   >
   >Regressed in 3.0.0-prerelease.157+2026-01-20 ([25814a1e7f](https://github.com/ZQuestClassic/ZQuestClassic/commit/25814a1e7f)). 
   >
- save_menu::MIDI read 0 for a menu with no music [`b0e5e24b3`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b0e5e24b3a86486b8068e30731c81f43c76ce351)
   &nbsp;
   >The deprecated save_menu::MIDI read 0 (the level 9 music) for a menu set to play no music, instead of -3. A script that saved the value and wrote it back later made the menu play the level 9 music. Also, the docs for save_menu::Music said that no music means silence, but the menu keeps whatever music is playing.  
   >
   >Regressed in 3.0.0-prerelease.157+2026-01-20 ([25814a1e7f](https://github.com/ZQuestClassic/ZQuestClassic/commit/25814a1e7f)). 
   >

# Documentation

- List the replay cleanups waiting for a bulk update [`b4b6eb4fb`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b4b6eb4fbfa1a85051e2fd0c5602e9752f9144b7)

# Refactors

- Don't rewrite a settings file when nothing in it changed [`10abd242c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/10abd242c63bd5988307faa031512882507d45a8)
   &nbsp;
   >Setting a value to what it already is, or deleting one that isn't there, marked the whole config as changed, and it was written out again. The player did that every time it closed (for the last quest folder), which is how parallel replay runs kept rewriting zc.cfg under each other. Now such a set does nothing, and a headless replay doesn't write zc.cfg at all.  
   >
   >set_config_string compares against the entry stored in the config that would be written, byte for byte, so a value in another form ("0x1F" vs "31") or one that only exists in the base config still gets written. Nothing else marks a config as changed. A config file that doesn't exist yet is no longer created just by deleting a key from it; nothing checks for the file, and a missing one reads the same as an empty one. 
   >

# Tests

- Let replays check what music the engine and scripts ask for [`32201ad03`](https://github.com/ZQuestClassic/ZQuestClassic/commit/32201ad03392e0d706e69da90d4bfdba749a9f66)

# CI

- Run the docs and VS Code extension tests on fewer platforms [`cb2c1fd47`](https://github.com/ZQuestClassic/ZQuestClassic/commit/cb2c1fd478ad89790a56dd93d4b06a1f0a9dd971)
   &nbsp;
   >The docs come out the same everywhere, and nearly all of the VS Code extension test is the extension's own TypeScript. They are the slowest unit tests, and ran on all seven platforms (six for the docs). Now both run on Linux x64 and Windows x64 only. 
   >
- Only save the compiler cache when a build added to it [`d2e952863`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d2e952863a2050df5856cd1ec9f1ced647e06ee3)
   &nbsp;
   >Every push saved a new cache for each platform next to the one it was restored from, about 4 GB in all, though nearly every compile was a cache hit. That kept the repo over its cache storage cap, which evicted the caches the test jobs use. Now a build that missed the cache fewer than 30 times does not save it. 
   >
- Fetch only the tip of releases/2.55 for the unit tests [`b271f4a4a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b271f4a4a307b7513ea89ea9de69476f2081f8c0)
   &nbsp;
   >The version lint reads files at the tip of the branch and nothing else, and fetching its whole history took 25-55 seconds in each job. 
   >
- Install the Python packages with uv [`c191516f1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c191516f1d7d3dcbcb383bef7a02a8716ad5e414)
   &nbsp;
   >pip took 30-60 seconds in each Windows job, and about 20 minutes of runner time over a whole run. 
   >
- Run less of each replay on win32, in two shards [`41ae2d9c2`](https://github.com/ZQuestClassic/ZQuestClassic/commit/41ae2d9c29d30db5c669213c6beb0205ead464db)
   &nbsp;
   >win32 ran every replay for up to about 60 seconds each, which was two thirds of all the frames Windows x64 runs and 37 minutes of runner time. Now it stops each after about 20 seconds, in two shards instead of four. 
   >
