---
title: "3.0 Prerelease 240 2026-12-03"
description: ""
date: 2026-12-04T03:14:31Z
assets: 
  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.240%2B2026-12-03/3.0.0-prerelease.240%2B2026-12-03-linux-aarch64.tar.gz"
    name: "3.0.0-prerelease.240+2026-12-03-linux-aarch64.tar.gz"
    platform: linux-aarch64
    size: 34171276

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.240%2B2026-12-03/3.0.0-prerelease.240%2B2026-12-03-linux-x64.tar.gz"
    name: "3.0.0-prerelease.240+2026-12-03-linux-x64.tar.gz"
    platform: linux
    size: 34967293

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.240%2B2026-12-03/3.0.0-prerelease.240%2B2026-12-03-mac-universal.dmg"
    name: "3.0.0-prerelease.240+2026-12-03-mac-universal.dmg"
    platform: mac
    size: 40907239

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.240%2B2026-12-03/3.0.0-prerelease.240%2B2026-12-03-windows-arm64.zip"
    name: "3.0.0-prerelease.240+2026-12-03-windows-arm64.zip"
    platform: windows-arm64
    size: 36992460

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.240%2B2026-12-03/3.0.0-prerelease.240%2B2026-12-03-windows-x64.zip"
    name: "3.0.0-prerelease.240+2026-12-03-windows-x64.zip"
    platform: windows-x64
    size: 36522756

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.240%2B2026-12-03/3.0.0-prerelease.240%2B2026-12-03-windows-x86.zip"
    name: "3.0.0-prerelease.240+2026-12-03-windows-x86.zip"
    platform: windows-win32
    size: 34580961
prerelease: true
id: 468772112
tag_name: "3.0.0-prerelease.240+2026-12-03"
channel: '3'
tags:
  - releases
---

# Features

### Player

- Include warps in -dump-screen output [`efefbf1cd`](https://github.com/ZQuestClassic/ZQuestClassic/commit/efefbf1cd841c2bd3f95cad8491d628497f6a4f8)
   &nbsp;
   >Adds tile and side warps, warp return squares, the arrival point, the timed warp duration and the screen string, so a warp that drops the hero in the wrong place can be diagnosed from the dump alone. 
   >

# Bug Fixes

- [win] prevent crash when the MIDI device can't be opened [`2c20c09fb`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2c20c09fb2f1766c7fd68985762393ed4a5b2515)
   &nbsp;
   >If Windows refused to open the MIDI output device (for example, when another program holds it or there is none), the first MIDI to play crashed the program. MIDIs are now silent instead.  
   >
   >Bug introduced when the program moved to Allegro 5 in 2.55-alpha-108 ([a7fccd1f21](https://github.com/ZQuestClassic/ZQuestClassic/commit/a7fccd1f21)). 
   >

### Player

- Headless assert replays showed a dialog when they finished [`d679968d6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d679968d6251662b156199d41b309b3526422ac5)
   &nbsp;
   >An assert replay run headless without -replay-exit-when-done opened a dialog at the end. Since the passing message was added this happened on every such run, not just failing ones.  
   >
   >Regressed in 3.0.0-prerelease.237+2026-11-13 ([a6cce371ef](https://github.com/ZQuestClassic/ZQuestClassic/commit/a6cce371ef)). 
   >
- Replays dropping a button press made as a door walk-in ended [`149b34475`](https://github.com/ZQuestClassic/ZQuestClassic/commit/149b3447564ad367cfaa4c74902b90304fec5af5)
   &nbsp;
   >A button pressed on the last frame of the automatic walk through a dungeon door (or into a dungeon at the start of the game) was ignored when the replay was played back, though the game had acted on it while recording. From then on the replay could go out of sync - ex: a sword swing that never happens.  
   >
   >Regressed in 2.55-alpha-115 ([656bb76282](https://github.com/ZQuestClassic/ZQuestClassic/commit/656bb76282)). 
   >
- Reflecting an enemy weapon with the hero's weapon limit reached could crash [`f5034d527`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f5034d5278c2718d52bc02cc90453afac9ed10ba)
   &nbsp;
   >When a shield reflected an enemy weapon while as many of the hero's weapons as are allowed were already on screen, the weapon was deleted but the game kept using it. Now the shield just blocks it.  
   >
   >Bug present since at least 2.53-Beta-11 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1)). 
   >
- Ending text could end with random characters [`0f21a2d09`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0f21a2d096f511c5525fbd09aa15392c51fb3ab4)
   &nbsp;
   >A quest's custom ending text is two strings, each shown as three lines of 24 characters. When a string was shorter than two full lines (48 characters), its third line (and its second, if it was shorter than one line) showed whatever happened to be in memory after it, which could be random characters and differed from one playthrough to the next.  
   >
   >Regressed in 2.55-alpha-104 ([e77ec8fdc7](https://github.com/ZQuestClassic/ZQuestClassic/commit/e77ec8fdc7)). 
   >
- 'Transform' defense effect sprite sometimes not showing [`e8ffee53a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e8ffee53a8ec5c017253d746568898b266bedfc6)
   &nbsp;
   >When an enemy changed into another through the 'Transform' defense with a sprite as its 'Transform Effect' (such as a puff of smoke), the sprite could disappear early, often before it was drawn at all. Whether it did varied from one playthrough to the next.  
   >
   >Regressed in 2.55-alpha-113 ([67feca5384](https://github.com/ZQuestClassic/ZQuestClassic/commit/67feca5384)). 
   >
- 'Transform' defense effect was tied to the wrong screen of a region [`e7d8d0e93`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e7d8d0e93ecb3bc2f700f12274c43747d9013d41)
   &nbsp;
   >The effect sprite shown when an enemy changes into another through the 'Transform' defense always counted as spawned on the region's top-left screen, whichever screen the enemy was on.  
   >
   >Regressed in 3.0.0-prerelease.89+2025-02-18 ([6b5e98dd70](https://github.com/ZQuestClassic/ZQuestClassic/commit/6b5e98dd70)). 
   >
- Bomb blast 'Transform Effect' took its settings from an unrelated item [`594382d59`](https://github.com/ZQuestClassic/ZQuestClassic/commit/594382d59c3d99106327364670359b72e9687598)
   &nbsp;
   >An enemy's 'Transform Effect' can be a harmless bomb or super bomb blast. The blast was set up with the wrong values: it took its settings from whichever item has the same number as the hero's internal id, and could count an unrelated enemy as its owner. It is now a plain blast with no item or power.  
   >
   >Bug introduced when the 'Transform' defense was reworked in 2.55-alpha-26 ([93a8ad8f5a](https://github.com/ZQuestClassic/ZQuestClassic/commit/93a8ad8f5a)). 
   >
- Play the quest given on the command line in standalone mode [`fa4dc81c9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/fa4dc81c979f0e008a971b6cc128f207d2fb64fe)
   &nbsp;
   >When a standalone save file already existed, the player kept loading the quest path recorded in it when it was created, ignoring the quest given on the command line. A moved quest kept loading its old copy if that still existed, and under Flatpak a quest opened from outside the sandbox's folders stayed tied to its temporary document portal path, so enhanced music never loaded even after access to the quest's folder was granted.  
   >
   >Bug introduced when standalone save files were added in 3.0.0-prerelease.1+2023-11-11 ([b6b15114](https://github.com/ZQuestClassic/ZQuestClassic/commit/b6b15114)). 
   >
- Portals not working properly in regions / with DMap offsets [`05c4e1fed`](https://github.com/ZQuestClassic/ZQuestClassic/commit/05c4e1fed7d74f19b5fd933a39eebbfb18e7e41b) [Discord](https://discord.com/channels/876899628556091432/1576425900264661054)
   &nbsp;
   >The Magic Mirror did nothing when the mirror DMap had a map offset, or warped to the wrong screen if that offset was a whole number of rows. Its return portal did not appear on DMaps with an offset, led to the wrong screen if the original DMap had one, and in a scrolling region was drawn on the region's top-left screen. A warp that was undone because of a blocked landing could also return to the wrong screen.  
   >
   >Bug introduced when the Magic Mirror was added in 2.55-alpha-100 ([fa8db52d6d](https://github.com/ZQuestClassic/ZQuestClassic/commit/fa8db52d6d)). 
   >
- Secrets triggered by a cave guy's string used an invalid position [`36ac4d7a5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/36ac4d7a5d1806c2ef91d23674998766f5713cf7)
   &nbsp;
   >A string that a guy in a cave or item cellar starts belongs to the screen the player came from. When such a string triggered secrets, that screen was treated as being on screen, though only the cave is, and every secret combo on it was handed to the statue, spinning tile and slope code with a position that does not exist in the cave. Those secrets are now applied the way they are for any screen that is not being shown.  
   >
   >Regressed in 3.0.0-prerelease.89+2025-02-18 ([6b5e98dd70](https://github.com/ZQuestClassic/ZQuestClassic/commit/6b5e98dd70)). 
   >
- Script splines drawn a pixel off on Apple Silicon and arm64 [`c05f119c5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c05f119c517e3899cabe46834b775c440bba4ed0)
   &nbsp;
   >On arm64 builds, Screen->Spline could place a point one pixel away from where x86 builds put it, so replays recorded on one architecture failed on the other.  
   >
   >Bug introduced when AArch64 support was added in 3.0.0-prerelease.201+2026-07-19 ([a720c27f87](https://github.com/ZQuestClassic/ZQuestClassic/commit/a720c27f87)). 
   >
- Moving up or down in liquid with the Walk-Through Walls cheat [`a97a39fb9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a97a39fb94a89736834483e7e4328eb6e76d65c3) [Discord](https://discord.com/channels/876899628556091432/1577829033138200678)
   &nbsp;
   >With 'Newer Hero Movement', walking through deep liquid with the Walk-Through Walls cheat and no (or too weak) flippers only let the player move left or right; moving up or down acted like walking into a wall.  
   >
   >Regressed in 3.0.0-prerelease.224+2026-09-21 ([fdc12b510d](https://github.com/ZQuestClassic/ZQuestClassic/commit/fdc12b510d)). 
   >

### Editor

- Screen history gained screens that were never viewed [`355aa315a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/355aa315a98fc17ff8cf2614a969fa4347782edf)
   &nbsp;
   >Clicking a map page button, or raising the map count, added screens to the back/forward history that were only passed through on the way. Raising the map count also cleared the forward history.  
   >
   >Bug introduced when screen history was added in 3.0.0-prerelease.142+2025-11-20 ([7b0e5333d2](https://github.com/ZQuestClassic/ZQuestClassic/commit/7b0e5333d2)). 
   >
- Prevent crash when jumping to a map the quest doesn't have [`b7224da50`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b7224da50785a4896e677396d4bebf523b405da9)
   &nbsp;
   >The editor could move to one map past the last and then crash drawing the screen. This happened when clicking a map tab left over from a larger quest (quests from before 2.55 don't store map tabs, so they kept those of the last quest opened), and from anything else that asked for a map that doesn't exist.  
   >
   >Bug has existed since at least 2.53-Beta-11 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1)). 
   >

### ZScript

- Script draws offset wrongly in old quests after drawing to a bitmap [`433422341`](https://github.com/ZQuestClassic/ZQuestClassic/commit/43342234135180ab86918a2e2f4f719b52b57103)
   &nbsp;
   >Quests with the "Use DrawBitmap() Offsets Prior to 2.50.2" QR rely on an old drawing quirk: once a script draw on a layer targets an offscreen bitmap, later draws to the screen on that layer ignore the subscreen offset. Quests that compensated for this drew 56 pixels too low, such as the dark room lighting in the original `Quest 744`.  
   >
   >Regressed in 3.0.0-prerelease.83+2024-12-29 ([27fb9a85b0](https://github.com/ZQuestClassic/ZQuestClassic/commit/27fb9a85b0)). 
   >
- Weighted greyscale tint slightly darker on arm64 [`9641edf23`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9641edf23df62b3ee9a458a1e38518b50c78333f)
   &nbsp;
   >`Graphics->MonochromeHue()` with the distributed greyscale gave some colors one step darker in arm64 builds than in x64 builds, which also made replays using it differ between the two.  
   >
   >Bug introduced when arm64 builds were first published in 3.0.0-prerelease.210+2026-08-08 ([fc1cb83cc2](https://github.com/ZQuestClassic/ZQuestClassic/commit/fc1cb83cc2)). 
   >
- Character literals outside ASCII didn't match string characters [`3d95e8a92`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3d95e8a929e3fd38f0d3e0a39ff5f62e8e43c367)
   &nbsp;
   >Characters outside ASCII in script strings became 0-255 everywhere, but a character literal such as '\xE9' was still a negative number on Windows, macOS and x86 Linux, so comparing a string's character against one stopped matching. Character literals are now 0-255 too.  
   >
   >File->PutChar and File->UngetChar also logged an error when given such a character from a string, though they wrote the right byte.  
   >
   >Regressed in 3.0.0-prerelease.233+2026-10-29 ([cd18c9376e](https://github.com/ZQuestClassic/ZQuestClassic/commit/cd18c9376e)). 
   >
- 'Transform' defense effect sprite had TileWidth and TileHeight swapped [`89ac95143`](https://github.com/ZQuestClassic/ZQuestClassic/commit/89ac951439edd1ef914446d897ff67e4902b5b5a)
   &nbsp;
   >The effect sprite shown when an enemy changes into another through the 'Transform' defense (an LW_SPARKLE lweapon) had the enemy's TileHeight as its TileWidth and the enemy's TileWidth as its TileHeight. It draws as a single tile unless a script sets its Extend, so this mostly showed to scripts reading its size.  
   >
   >Bug introduced when the 'Transform' defense was reworked in 2.55-alpha-26 ([09604ce8d7](https://github.com/ZQuestClassic/ZQuestClassic/commit/09604ce8d7)). 
   >
- Constant times an expression evaluated the expression twice [`19367c545`](https://github.com/ZQuestClassic/ZQuestClassic/commit/19367c545ad853f1eb5563a1c386478296976b38)
   &nbsp;
   >Multiplying a constant by an expression, or raising a constant to the power of one, ran the expression twice. So `2 * f()` called `f` two times, and `10 * Cos(time++)` advanced `time` by two.  
   >
   >Multiplying in the other order (`f() * 2`) was not affected.  
   >
   >Scripts must be recompiled to pick up the fix.  
   >
   >Regressed in 2.55-alpha-108 ([dd9753202c](https://github.com/ZQuestClassic/ZQuestClassic/commit/dd9753202c)). 
   >
- #option ignored by global and namespace variables [`9657af236`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9657af236f93d639c6aad4c3408b1e4d7ead57ea)
   &nbsp;
   >The initializer of a global variable ignored any #option set in its file, and a variable declared directly in a namespace also ignored the namespace's own #option. Both were always compiled with the quest's default options.  
   >
   >Bug introduced when compiler options were added in 2.55-alpha-16 ([5ef54be4fa](https://github.com/ZQuestClassic/ZQuestClassic/commit/5ef54be4fa)). 
   >
- Allow an enum before a number in template arguments [`d142052c4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d142052c4e4a0208505b9978de6073ecfeb5e07f)
   &nbsp;
   >Calling a template function such as `Min` or `Cond` with an enum value followed by a plain number failed to compile, though the other order worked.  
   >
   >Regressed in 3.0.0-prerelease.45+2024-04-02 ([633d754718](https://github.com/ZQuestClassic/ZQuestClassic/commit/633d754718)). 
   >

# Documentation

- Remove mention of the removed HEADER_GUARD option [`136639d94`](https://github.com/ZQuestClassic/ZQuestClassic/commit/136639d9435c33d468b7cbf92e932286e9ffc2f8)
   &nbsp;
   >The option stopped having any effect in [626c877724](https://github.com/ZQuestClassic/ZQuestClassic/commit/626c877724); a file included more than once is always ignored after the first time. 
   >

# Build

- Use #pragma once instead of include guards [`3feaf2f08`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3feaf2f08ec7133f88cfe75fd2aed9aa7972bb7a)
- Require C++23 [`cf1abfa31`](https://github.com/ZQuestClassic/ZQuestClassic/commit/cf1abfa31f27a5f605b8693a809eed0b0d699a77)
   &nbsp;
   >Building from source now needs gcc 12, clang 19, Xcode 15 or Visual Studio 2022 17.3. 
   >
- Include licenses of dependencies with overridden source dirs [`f4f0c88d4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f4f0c88d413c7a430d33970e7587b6a613a3be36)
   &nbsp;
   >The license collection only looked in _deps/<name>-src, so dependencies built from a local checkout via FETCHCONTENT_SOURCE_DIR_<NAME> (as the Flatpak does) were left out. Also read those overrides from the CMake cache. 
   >
- Fix compile error with GCC 15 [`575278615`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5752786158b28370f75d4de4e299df5559e6fb6b)
   &nbsp;
   >GCC 15 failed to build with an out-of-bounds array warning (treated as an error) where decimal number literals are used in the source code. These literals are now parsed when compiling, which avoids the false warning. 
   >
- Remove the parts of allegro-legacy that are never built [`61b30f093`](https://github.com/ZQuestClassic/ZQuestClassic/commit/61b30f093e0717b23341df3f315cdbb2ab888e07)
- Remove unused modules from allegro-legacy [`036f93c77`](https://github.com/ZQuestClassic/ZQuestClassic/commit/036f93c77454037a5c2ba1f18f8f68221ce829d2)

### ZScript

- Stop linking Allegro into the compiler [`7f93e848b`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7f93e848bee31eea3945c44aab33d0c32548c690)

### ZUpdater

- Stop linking Allegro into the updater [`83f483131`](https://github.com/ZQuestClassic/ZQuestClassic/commit/83f483131698e951cd939311a4b2c44019225d0f)

# Chores

- List the info popup link fix in the 2.55.18 changelog [`a84144734`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a84144734fc67f8ea55feb57254ed893b497d79c)
   &nbsp;
   >The fix was committed with "!", which hides it from the changelog, but the bug shipped in 2.55.17 final, so 2.55.18 users should see it. The override rewords the 2.55 commit and the 2.55.18 changelog gets the missing entry. 
   >
- Update replay_uploads_known_good_replays.json [`850a9d275`](https://github.com/ZQuestClassic/ZQuestClassic/commit/850a9d275bf05d0cabb6563f66cb3cedfded47af)
- Update replay_uploads_known_good_replays.json [`0879011fc`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0879011fcae18f049ee2329e9fadb08294d362db)
- Exclude dependabot commits from all changelogs [`867ae3fee`](https://github.com/ZQuestClassic/ZQuestClassic/commit/867ae3fee3f1854038c727e0e3c25e8525bed618)
   &nbsp;
   >Dependency bumps are committed with a "!" so stable changelogs skip them, but nightly changelogs include "!" commits. Filter by author so they never appear. 
   >
- Update replay_uploads_known_good_replays.json [`c4656e31d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c4656e31d7ce736f5692c7e2bf82b19c54c9b7cd)
- Fix missing blank lines in the plaintext changelog [`67da6a89d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/67da6a89d487a22ce3858fcd6e4bd8245543f2c2)
   &nbsp;
   >An entry with a body that followed an entry without one was not set off by a blank line, so it read as the previous entry's body. Sections that started or ended with an entry without a body also got one blank line around their header instead of two. 
   >
- Update replay_uploads_known_good_replays.json [`6f3ba68d9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6f3ba68d920214269ceb35e17f287f568483c648)
- Update cherrypicks-3.0.md [`f86f67405`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f86f67405b189770eed2847365cded25c14e3b63)

# Refactors

- Use std::expected [`9bd0dd8f7`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9bd0dd8f77287106b5b2437fae1ffad96ce91a0a)
   &nbsp;
   >Removes the vendored nonstd::expected. 
   >
- Use std::to_underlying for casts to an enum's underlying type [`05020c1a8`](https://github.com/ZQuestClassic/ZQuestClassic/commit/05020c1a890d282d7cf3c051f7612e31254edf0e)
- Use contains for substring checks [`50d33e035`](https://github.com/ZQuestClassic/ZQuestClassic/commit/50d33e03535025467a98496ffb694f231366341b)
- Give every solid_object field a default [`eaa4ae831`](https://github.com/ZQuestClassic/ZQuestClassic/commit/eaa4ae83194a878a0b3798e112fdc21c3c7faf39)
- Give every sprite field a default [`699008126`](https://github.com/ZQuestClassic/ZQuestClassic/commit/699008126ab2ea6a9879b0f736f9bd7748ce93e2)
- Copy sprites without listing every field [`d4ff1f5b1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d4ff1f5b123f1049663c2e8e304a4bff91f25aab)
- Move the ZASM instruction and metadata types out of zdefs.h [`3b734b54a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3b734b54ab083512bcb624ba44c398a6eefe3614)
- Remove Allegro 4 calls that do nothing [`68246405c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/68246405ca2400754b332b413905bdd1ddeec6d3)
- Check for, delete and measure files with std::filesystem [`e119e429e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e119e429e5634dcf84d2fb4a3f2f2bae010c9a3c)
- Take file names and extensions apart without Allegro 4 [`952f9f1b5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/952f9f1b545d08b6e1327159177462649143e0c4)

### Player

- Give a sprite's original tile a starting value [`1f5bcee8b`](https://github.com/ZQuestClassic/ZQuestClassic/commit/1f5bcee8b9f40038f5be9d577d2d6b1bfd04867d)
   &nbsp;
   >sprite::o_tile had no initializer and sprite's constructors never set it, so it held whatever was in memory until the code creating the sprite assigned it. Nothing drawn depended on that, but a script could read it as OriginalTile. 
   >
- Remove weapon constructor assignments that repeat defaults [`19ee9de47`](https://github.com/ZQuestClassic/ZQuestClassic/commit/19ee9de47e5767fbdccdcb9952397f08e28dd98a)
- Remove weapon fields that nothing reads [`19939ba28`](https://github.com/ZQuestClassic/ZQuestClassic/commit/19939ba282b6fb86787eb170064c1e5b57465a56)
- Copy weapons for reflections through a clone helper [`3196adb3b`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3196adb3bebb3aa4b5aaf1a67cb2ab3a8902532e)
- Drop unused parameters from the effect weapon constructor [`620ad8c68`](https://github.com/ZQuestClassic/ZQuestClassic/commit/620ad8c685e4c877d097a87f54c4226dae1470a4)

### ZScript

- Use optional transform for unary constant folding [`3596e7dde`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3596e7ddea3febed47a336451c6db902ed91de2c)
- Don't free the AST and scopes when the compiler is about to exit [`312603e88`](https://github.com/ZQuestClassic/ZQuestClassic/commit/312603e88c6bd437ad60f5ea5dc256e147056036)
- Share one copy of a file's name between all its AST nodes [`b41b838b4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b41b838b4a2eb993c3e6718458e37ef61015208b)
- Stop constructing a string stream for every token lexed [`1bf355631`](https://github.com/ZQuestClassic/ZQuestClassic/commit/1bf3556317b2a411e2b519b43fbd28f6da86d1ab)
- Cheaper type checks on each node before generating code [`2dc4a302f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2dc4a302ffa4b3a55b103eae63d7c9cc120ffb40)
- Stop copying a function's opcodes for each ZASM comment [`b9e24aed5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b9e24aed56a6df567c37867b4303a213fcfe55b5)

# Tests

- Cover the effects of the 'Transform' enemy defense [`5b68b5dc6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5b68b5dc633873067b850588cb1b4ac8acdb1ba7)
   &nbsp;
   >Covers each kind of 'Transform Effect': none, a sprite (on square, wide and tall enemies), the explosions, the bomb blasts for show and the bomb blasts that do damage. Checks that the effect is the right kind and size, plays out and goes away, and that the ones for show hurt nothing. 
   >
- Show a crashed replay's stderr in failure details [`8b8080cb9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8b8080cb95d5cedf4ebbb43afceb4cded75e221d)
   &nbsp;
   >A replay that crashed reported only its exit code in the failure details (e.g. from test_zeditor's quick-assign test), so the backtrace CI writes to its stderr was never seen. Now the last lines of stderr are included when a replay exits abnormally. 
   >
- Size the Asan replay time estimate to the -O1 build [`9bea38b68`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9bea38b68a8b886f9528f6425a75cc57243d71da)
   &nbsp;
   >The replay runner assumed an Asan build runs 15 times slower, from the days it was built at -O0. On the Linux CI runners the -O1 build runs about 3 to 4 times slower than RelWithDebInfo. The estimate caps how many frames a --max_duration replay plays, so the old factor cut the uploaded replays' coverage under ASan by 15.  
   >
   >The same factor scales each replay's start and stall timeouts, so under ASan those are now 4 minutes rather than 15. Every replay and known good uploaded replay made that in the Linux ASan run. Windows keeps the old factor: MSVC still builds its Asan config from the Debug flags. 
   >
- Let replay_uploads.py run the known good replays in CI [`002fa2952`](https://github.com/ZQuestClassic/ZQuestClassic/commit/002fa2952ae50133d18df5b172ff414757f9f063)
   &nbsp;
   >The uploaded-replay assert has only ever run on one machine, because the baselines it compares against existed only there. Now each known good replay also pins the sha256 of its baseline, and the baselines are stored by content in a bucket of their own (ZC-replay-baselines, as <sha256>.zplay.xz), so anyone can assert exactly what a commit was validated with. The json is the pointer and the bucket is the store, the same roles the checked-in .zplay files play for the test suite.  
   >
   >Also:  
   >
   >- --refresh_known_good re-records the current set and refuses to drop
   >  anything, separate from --update --update_known_good, which rebuilds
   >  the set from whatever passes. --only limits either to given replays
   >  and leaves the other pins alone.
   >- --ci PLATFORM asserts the way CI does: it downloads only the pinned
   >  baselines and qst files of the shard it runs (--shard N/M), never the
   >  originals, and fails if any replay does not pass. --replay plays them
   >  back without asserting.
   >- The exit code is non-zero when replays fail, and failures come from
   >  the test results instead of being assumed for every path passed.
   >- A local recording is kept through an assert: only --ci and a refresh
   >  replace a local copy with its pinned baseline.
   >
- Keep raw key events out of the uploaded replay baselines [`64ba82cc0`](https://github.com/ZQuestClassic/ZQuestClassic/commit/64ba82cc03bae02ef245a50b8bf5d12a6c461127)
   &nbsp;
   >A key bound to a game button is recorded as that button, so the raw key events in an uploaded replay are unbound keys: typed names, cheats, system keys, and anything typed into the wrong window while the game had focus. Now that CI runs these replays, a failure could put that text in a public artifact, log or compare report. Strip the raw key events when a copy is made from an original and again before every update, so no baseline carries them. A quest that needs them fails to update and leaves the known good set. 
   >
- Pin every known good uploaded replay to a baseline [`086ea7046`](https://github.com/ZQuestClassic/ZQuestClassic/commit/086ea7046583aad81c7d886d5280cb70ed4f1d88)
   &nbsp;
   >All 685 known good replays were re-recorded with their raw key events removed, and every one passes with the JIT and optimizer. Each entry now pins its baseline in the bucket, and records how long it took to assert on the Linux CI runners. 
   >
- Group replays by quest title in compare report [`805efed45`](https://github.com/ZQuestClassic/ZQuestClassic/commit/805efed456d94b1534b311f80aa6b094e717379f)
   &nbsp;
   >The replay dropdown now has a section per quest, named by the replay's quest title, so uploaded replays show a readable quest name instead of an opaque hash. Replays without a title are grouped by their folder. 
   >
- Let a compare report have a baseline per platform [`e8a6ce027`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e8a6ce027224a5ee05c5897b9a19f8d14465f655)
   &nbsp;
   >The report took its first test run as the one baseline, which every other run was diffed against. Test results can now say that they are a baseline, and then each platform's results are diffed against that platform's baseline, which is listed right before them.  
   >
   >Also, a report that is too large for surge was cut down to the replays of the first test run only. 
   >
- Balance replay shards by measured speeds, not guessed ones [`f8fe6b5b5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f8fe6b5b54a16cc2380f45f86a3038e87f1ebf3f)
   &nbsp;
   >How long a replay takes was estimated from a table of a few quests' speeds, last updated long ago and 1500 fps for the rest. It called the four Linux x64 shards equal when one had 31 minutes of replays and the others 18.  
   >
   >Speeds now come from a snapshot of what each replay ran at in CI (tests/replay_fps.json, written by tests/update_replay_fps.py). A replay that is not in it gets the median.  
   >
   >The snapshot is of the Linux x64 runners. The other CI runners are scaled from it by how much slower they ran the same replays: mac 4x, Windows x64 and win32 2.2x, Windows arm 1.4x, Linux arm 1.25x. This also sets what --max_duration stops a replay at (win32), and the start and stall timeouts, which get longer on those platforms. 
   >
- Cut an uploaded replay off where it sits idle for half an hour [`9213056a1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9213056a1bc8a8e9cb0ebca2d52ac8ca755926dc)
   &nbsp;
   >A replay in which the player walked away for that long, and came back, is now pinned to what came before. Whatever was played after is dropped with the idling: nothing can be taken from the middle of a replay.  
   >
   >The baselines of the 8 replays this shortens are the ones they had, cut off there: nothing was recorded again. 
   >
- Run a replay under the debugger only after it crashes [`32bbaeb91`](https://github.com/ZQuestClassic/ZQuestClassic/commit/32bbaeb91bbe6596d45029f930ce45aabed9423d)
   &nbsp;
   >In CI, a run of replays with no retries started every one of them under lldb, which takes about 30 seconds a launch on the mac runners. A unit test of the editor runs 166 replays that way, and took 19 minutes there.  
   >
   >Now such a replay runs plainly, and again under the debugger for a backtrace only if it crashed, which is what run_target.py already does for everything else. With retries, they still are what uses the debugger. 
   >
- Skip the fetch in the ZScript database test when it isn't needed [`0e619bc17`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0e619bc17bc0d8283d05b4e5657e33cdf78584e8)
   &nbsp;
   >The pinned commit is nearly always already in the local clone. 
   >
- Order a compare report's platforms the same on every file system [`168ed8d34`](https://github.com/ZQuestClassic/ZQuestClassic/commit/168ed8d348db5f3396946b9262f55f478e5a2677)
   &nbsp;
   >Test results were collected in whatever order the file system listed them, so the platforms of a report came out in a different order on the Linux arm runners, where the unit test of it failed. 
   >
- Add unit tests for the uploaded replays script [`5c70e6b0f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5c70e6b0f02c06e3162e711b98fdfcbf717732be)
   &nbsp;
   >How much of an uploaded replay is used, what goes into its baseline, which baseline a run downloads, how the replays are split into shards and what a refresh writes: none of it was tested, and a mistake in any of it is silent.  
   >
   >replay_uploads.py now reads its arguments in a main function, so it can be imported without running. 
   >
- Write the compare report as UTF-8 on Windows [`3bfca5ebd`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3bfca5ebd1233ab37b6625a1ee0c2972f2742e40)
   &nbsp;
   >Building a compare report on Windows failed: the page has characters that the default encoding there cannot write. 
   >
- Link a compare report's snapshots with forward slashes on Windows [`754837caf`](https://github.com/ZQuestClassic/ZQuestClassic/commit/754837caf8be101e663b7d474c828d3c8bc59c7f)
   &nbsp;
   >A report built on Windows had backslashes in the paths of its images, which are URLs. 
   >
- Add unit tests for building a compare report [`91c9e58ab`](https://github.com/ZQuestClassic/ZQuestClassic/commit/91c9e58ab160dd2ba4005f3ec9c8263099d534d3)
   &nbsp;
   >For the arguments the baseline build is run with, which come from the test results of the failing replays, and for the report itself: the script is run on the results of two platforms and of their baselines, laid out as the compare workflow has them. 
   >
- Say why a local uploaded replay baseline is not the pinned one [`85781265f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/85781265fcc39f5c07bd9e6b29cb18d676b43537)
   &nbsp;
   >A local copy left from before a baseline was re-pinned got the same warning as one recorded with --update, which reads as if it had been re-recorded locally. 
   >
- Import DrawLayerFix.zh for newbie-item in the ZScript database test [`bee736568`](https://github.com/ZQuestClassic/ZQuestClassic/commit/bee736568471a989f971274c7de6ae80c1465d2d)
   &nbsp;
   >Its README lists the header as required. Also update the notes on which failures remain to be looked at. 
   >

# CI

- Run code coverage weekly instead of on every tests/ change [`2fe4e188d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2fe4e188dfeb9d65b43328eb90d240a49b232a4f)
   &nbsp;
   >The coverage job now runs on a weekly schedule (and manual dispatch), and is skipped if src/ and tests/ are unchanged since the last successful run. 
   >
- Do not publish a release when a platform fails to build [`4df5203ba`](https://github.com/ZQuestClassic/ZQuestClassic/commit/4df5203ba70c14463b89f03a9652e22be0eb0e54)
- Assert the uploaded replays in CI, with a workflow to refresh them [`be9ab9381`](https://github.com/ZQuestClassic/ZQuestClassic/commit/be9ab9381b77341c0ce446caf252c09e607333cf)
   &nbsp;
   >CI now asserts the known good uploaded replays on every run: 685 replays of 232 quests that players recorded, against the Linux x64 build, in six shards of about 16 minutes. Every replay runs to its end. The job needs the read key of the baselines bucket, and does nothing without it (pull requests from forks).  
   >
   >A second workflow, Refresh uploaded replay baselines, re-records baselines after a change that intentionally alters what the replays record, with a fresh build of the branch it is dispatched on, and commits the new pins there. Given the id of a CI run it re-records only the replays that failed in that run. 
   >
- Report the uploaded replays that fail, with a compare report [`7c8cacda1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7c8cacda1a1ec068cdfe7be3e8e9ba078c896453)
   &nbsp;
   >When uploaded replays fail in a CI run, each failing shard re-runs its failures with the latest build of the base branch that passed them, and a new job, Replay uploads report, builds one compare report from every shard's results. It lists what failed, with the report's link and the command that refreshes those baselines, in its job summary, on pushes as well as pull requests.  
   >
   >On a pull request from a branch of this repository it also leaves that as a comment. Later runs edit the comment rather than adding another, and a passing run after a failing one says so there. 
   >
- Skip the uploaded replays when nothing they depend on changed [`5f0a037b6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5f0a037b6d3cc75e01f99dd1a3d8f7263a6d7dc6)
   &nbsp;
   >The uploaded replays are the most expensive part of a CI run in runner time and in bandwidth, and what they do only depends on the engine and on the scripts and workflows that run them. A push or pull request that changes none of that (documentation, the web build, the editor extension, test suite replays) now skips them. About one commit in seven of the last 300 would have. 
   >
- Run the replays under AddressSanitizer weekly [`ef60455e5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ef60455e5e125b1cc165e4c753b19cf0e5eefb8f)
   &nbsp;
   >A new workflow plays back every replay test, plus the known good uploaded replays, against a Linux Asan build once a week (and on demand). The regular replay runs only notice a memory error when it changes what the game does; a write into freed memory that nothing reads back passes them. ASan fails the replay at the bad access instead, with a stack trace. The uploaded replay baselines caught exactly such a bug on Linux only, by luck of what the freed memory was reused for. 
   >
- Share the setup steps of the uploaded replay jobs [`85c9326a2`](https://github.com/ZQuestClassic/ZQuestClassic/commit/85c9326a23ea8818972ee9d9bca7a544399cec11)
   &nbsp;
   >The uploads job and the refresh job set up the same way: Python and its packages, what zplayer needs on Linux, and the build extracted to ZC-extracted. That is one composite action now, .github/actions/setup-uploaded-replays, used by both after checkout. 
   >
- Split ci.py into a file per group of commands [`6be1becdf`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6be1becdfcc1c63291b4b730d5d0ee5ec977c75f)
   &nbsp;
   >ci.py had grown to 1,700 lines. It stays the entry point; its commands move, unchanged, to ci_build.py, ci_test.py and ci_replay_uploads.py, and what they share to ci_common.py. 
   >
- Drop the shard number from the uploaded replay summaries [`251b53339`](https://github.com/ZQuestClassic/ZQuestClassic/commit/251b53339fb58a3385a37fe8f0009e9da48a0b00)
   &nbsp;
   >Nothing read it: each shard's summary arrives in that shard's own artifact, so it needs no name of its own either. 
   >
- Pick the uploaded replays' baseline run with the shared outcome check [`f9f7a4cbd`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f9f7a4cbd22c2a2c9dcfdfd0c4a6cf97a6bff642)
   &nbsp;
   >The search for a baseline run worked out by hand whether a run's uploaded replay jobs had all passed, which the report already has a helper for. 
   >
- Leave checking the replays to refresh to replay_uploads.py [`c9c11d8f2`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c9c11d8f2a935302b419f4d47ae92b5ed2a3b1c4)
   &nbsp;
   >The refresh command rejected replays that are not known good on the branch before calling the script, which rejects them itself. 
   >
- Drop two leftovers from the uploaded replay report [`41dfa1943`](https://github.com/ZQuestClassic/ZQuestClassic/commit/41dfa1943430d42cb24559d18c41b1a0f73a8955)
   &nbsp;
   >The report's summary carried the report's URL, which nothing reads, and surge was handed a copy of the environment it already inherits. 
   >
- Share the check that skips a weekly run when nothing changed [`87c863500`](https://github.com/ZQuestClassic/ZQuestClassic/commit/87c86350072a22ce085c7065925b3be8d0a99bae)
   &nbsp;
   >The coverage and Asan workflows each had a copy of it. 
   >
- Run and accept uploaded replays for a fork's pull request [`cb9101ab6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/cb9101ab69694a1ec783d653d8d0204d92290b31)
   &nbsp;
   >CI cannot run the uploaded replays for a pull request from a fork, which gets no secrets. A maintainer who has reviewed its code can now run them with a workflow, giving the pull request and the commit that was reviewed, and gets the usual report comment. The refresh workflow takes the same two inputs to re-record what failed. The refreshed pins cannot be pushed to a fork, so the pull request gets a comment with the command that fetches them.  
   >
   >The refresh now also starts a CI run after pushing to a branch, since a push by a workflow starts none, and both that run and the refresh update the pull request's report comment. The comment gives the command for each step, and where to run the workflow by hand. 
   >
- Comment on a pull request with the compare report of its failing replays [`e483d339e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e483d339e27439507966b3e7097b8dd3847ebaa8)
   &nbsp;
   >The compare report for the test suite's replays was only posted to Discord. The compare workflow now also writes it to one comment on the pull request, edited in place by later runs, and says so there once a later run passes. A pull request from a fork gets it too. 
   >
- Keep the compare report in the comment after refreshing uploaded replays [`03010a985`](https://github.com/ZQuestClassic/ZQuestClassic/commit/03010a985081295e8472f14330fa0867e00e6f3c)
   &nbsp;
   >The refresh replaced the pull request's comment with a note that the baselines were re-recorded, leaving what had failed and its compare report only in the comment's edit history. The note now goes above them. 
   >
- Show the file name of each failing uploaded replay in the report comment [`36b8bced7`](https://github.com/ZQuestClassic/ZQuestClassic/commit/36b8bced703996f176485cfc1edea6b6ea0772e1)
   &nbsp;
   >The table had the first eight characters of the quest's hash and of the replay's name, which identified neither. 
   >
- Say on the pull request when a refresh of its uploaded replays starts [`edad2f35f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/edad2f35f100e720c5f185c472e1fd81a7da2d26)
   &nbsp;
   >Re-recording takes several minutes, and until it finished nothing on the pull request showed that it was going. The report comment now links to the refresh run as soon as it starts. 
   >
- Collect the compare baseline of failing replays in the failing job [`468189510`](https://github.com/ZQuestClassic/ZQuestClassic/commit/46818951092a0dbe212b41fa2fc1def9312a070e)
   &nbsp;
   >A Replays job whose replays fail now re-runs them with the base branch's latest build for its own platform that passed them, over the frames that differed, and uploads those results as a replay-baselines-* artifact. The uploaded replays' jobs already did this; both now share the code.  
   >
   >Nothing reads the new artifact yet: the compare workflow still starts a baseline run of its own. 
   >
- Build the compare report from the baselines the failing jobs collected [`0cbec5e45`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0cbec5e45d6c197eeb1423bda4b30f5843422fea)
   &nbsp;
   >The compare workflow no longer waits for a baseline run when the failing run's jobs collected a baseline themselves: the report is built from the run's replays-* and replay-baselines-* artifacts, with a baseline per platform. A run without such artifacts still gets a baseline run.  
   >
   >The uploaded replays' report is built by the same code. 
   >
- Stop starting a baseline run from the compare workflow [`6f5763283`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6f57632832e7c17f14903bfb8facada6e6a73469)
   &nbsp;
   >The failing jobs collect their own baseline now, so the compare workflow only reads artifacts: it needs no write access to actions or contents, leaves no compare-baseline-* branches behind, and does not wait for a second run. A run whose jobs collected no baseline gets a report of just its failing frames.  
   >
   >tests/run_test_workflow.py can still start a baseline run, which the local tooling uses. 
   >
- Cancel the CI run of a superseded push to a branch [`923350cbe`](https://github.com/ZQuestClassic/ZQuestClassic/commit/923350cbe22d6356f8c79be49b4b9ffc365f45cd)
   &nbsp;
   >Merging several pull requests in a row started a full CI run for each push to main. A newer push to the same branch now cancels the older run. Pull requests and manual runs are unaffected. 
   >
- Find the compare baseline build whatever config it was built with [`21ee3df9e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/21ee3df9ee8b9b9c96aca0d321eb85577e2ea137)
   &nbsp;
   >A run of the Test workflow started by hand builds with a different config than CI does, so its failing replays found no baseline. 
   >
- Run the no-JIT replays on Linux x64 only, the no-optimizer ones on Linux [`dd8523bd9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/dd8523bd9a502dd50ecd89bcd63e91d69bbc0e71)
   &nbsp;
   >The no-JIT step runs the interpreter, which is the same code on every platform, and does so without headless: that takes about 10 minutes on the mac runner and 6 on the Linux arm one, against 1 on Linux x64.  
   >
   >The no-optimizer step is quick, but exercises the JIT. Linux has both of its backends (x64 and arm64) between its runners, so the mac one adds nothing.  
   >
   >Both run for the clang builds only. The gcc job is Linux x64 too, and ran each of them a second time. 
   >
- Print the slowest unit tests [`f4c6de33d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f4c6de33ddf8a0fc75ee09c46499d42637ea5e70)
   &nbsp;
   >The unit tests take about 40 minutes on the mac runner and 8 to 16 elsewhere, and the log did not say which ones. 
   >
- Run the Windows arm replays in 3 shards, not 5 [`c7cb2b56d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c7cb2b56d7317144638d6eeceedb29ea5623cc17)
   &nbsp;
   >Each shard there spends about 4 minutes on setup (Python runs emulated) and under 6 on replays. With 3, a shard should take about 14 minutes instead of 10, which still ends well before the mac jobs do. 
   >
- Use a million frames of an uploaded replay at most, in 4 shards [`eda57a81a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/eda57a81a7dafb489fab974ec6f607339ba2c65a)
   &nbsp;
   >A few of the hundreds of uploaded replays are several times longer than a million frames (4.6 hours of play), and the 20 longest took half the time of all of them. A replay is now pinned to its first million frames at most, which keeps 71% of the frames for about two thirds of the runner time, in 4 jobs rather than 6.  
   >
   >The baselines of the 17 replays that were longer are the ones they had, cut off there: nothing was recorded again. 
   >
- Cache the VS Code extension's node_modules [`6470a9070`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6470a90705a3bb27e4ed991a6e7abe3c9791012f)
   &nbsp;
   >The unit tests spent about 50 seconds on `npm install` on every platform. 
   >

# Misc.

- Add 2.55.18 changelog [`2a39ee95d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2a39ee95d53dfcfdedf2d34158d024a3d6c1dbf0)
- Add 2.55.19 changelog [`634533741`](https://github.com/ZQuestClassic/ZQuestClassic/commit/634533741fc6a03b02b6b2493521987cae4066ed)
