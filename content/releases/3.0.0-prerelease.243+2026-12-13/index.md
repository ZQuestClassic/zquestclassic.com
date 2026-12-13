---
title: "3.0 Prerelease 243 2026-12-13"
description: ""
date: 2026-12-13T07:36:03Z
assets: 
  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.243%2B2026-12-13/3.0.0-prerelease.243%2B2026-12-13-linux-aarch64.tar.gz"
    name: "3.0.0-prerelease.243+2026-12-13-linux-aarch64.tar.gz"
    platform: linux-aarch64
    size: 34196204

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.243%2B2026-12-13/3.0.0-prerelease.243%2B2026-12-13-linux-x64.tar.gz"
    name: "3.0.0-prerelease.243+2026-12-13-linux-x64.tar.gz"
    platform: linux
    size: 34997457

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.243%2B2026-12-13/3.0.0-prerelease.243%2B2026-12-13-mac-universal.dmg"
    name: "3.0.0-prerelease.243+2026-12-13-mac-universal.dmg"
    platform: mac
    size: 40954023

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.243%2B2026-12-13/3.0.0-prerelease.243%2B2026-12-13-windows-arm64.zip"
    name: "3.0.0-prerelease.243+2026-12-13-windows-arm64.zip"
    platform: windows-arm64
    size: 37017662

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.243%2B2026-12-13/3.0.0-prerelease.243%2B2026-12-13-windows-x64.zip"
    name: "3.0.0-prerelease.243+2026-12-13-windows-x64.zip"
    platform: windows-x64
    size: 36543528

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.243%2B2026-12-13/3.0.0-prerelease.243%2B2026-12-13-windows-x86.zip"
    name: "3.0.0-prerelease.243+2026-12-13-windows-x86.zip"
    platform: windows-win32
    size: 34605187
prerelease: true
id: 480255664
tag_name: "3.0.0-prerelease.243+2026-12-13"
channel: '3'
tags:
  - releases
---

# Features

### ZScript

- Add `Game->CreateMessage`, `messagedata->CopyStyle` and ID [`13acf6b35`](https://github.com/ZQuestClassic/ZQuestClassic/commit/13acf6b359399ffb12f1b14f2314919da01535ea)
   &nbsp;
   >Scripts could only use the message strings a quest was saved with. `Game->CreateMessage()` adds a new one and returns it, with the same properties as a new string in the editor.  
   >
   >`messagedata->CopyStyle(other)` copies another string's style (frame, font, position, sounds, icons and so on), leaving the text alone.  
   >
   >`messagedata->ID` gives a message's ID, for use with `Screen->Message` and anything else that takes one. 
   >

# Bug Fixes

- Draw UTF-8 accented letters in message strings as one character [`c664bfaad`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c664bfaad3e4d8a00350045436b45b604c88aaee)
   &nbsp;
   >Text pasted into the string editor is UTF-8, where an accented letter is two or more bytes. Message strings were read a byte at a time, so a pasted "ä" drew as "Ã¤", took two ticks to type out, and got the character spacing twice. Words with such letters were also measured too wide when deciding where to wrap, if the string has character spacing.  
   >
   >Letters stored as a single Latin-1 byte, and font symbols in 128-255, still draw as before.  
   >
   >Bug introduced when the readable message string format was added in 3.0.0-prerelease.140+2025-11-05 ([8c038be724](https://github.com/ZQuestClassic/ZQuestClassic/commit/8c038be724)). 
   >
- Measure accented letters right in wrapping labels and text fields [`6405a7c68`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6405a7c68075d8079cfa1245fdc047a584d24a6e)
   &nbsp;
   >Labels that wrap their text and multi-line text fields measured every accented letter (or other character past ASCII) as if it were as wide as "^", while drawing the letter itself. Lines could then break in the wrong place, and in a text field the cursor and mouse clicks did not line up with the text after such a letter.  
   >
   >Regressed in 3.0.0-prerelease.233+2026-10-29 ([5a6f7ada73](https://github.com/ZQuestClassic/ZQuestClassic/commit/5a6f7ada73)). 
   >

### Player

- Hopping into and out of water with Newer Player Movement [`e068f74a4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e068f74a48e377c37e16737c5c6f3ba1bfab9f6b) [Discord](https://discord.com/channels/876899628556091432/1578216156009861261)
   &nbsp;
   >With 'Newer Hero Movement' on, pushing against solid water with Flippers never let the Hero in, and a Hero who ended up swimming in solid water (for example after scrolling onto a screen) couldn't get back out onto land. Leaving walkable water was broken too unless 'Disable LA_HOPPING' was on: with 'Hero Drowns in Walkable Water', the Hero swam onto dry land and kept swimming there. The Hero now hops into and out of water the same way as with the other movement rules.  
   >
   >Quests saved before this change keep the old behavior, via the new compat rule 'Newer Hero Movement can't hop into solid water or out of water'. Some published quests sell or give Flippers and have solid water that Flippers would otherwise reach.  
   >
   >Bug introduced when Newer Player Movement was added in 2.55-alpha-114 ([e18e94dc21](https://github.com/ZQuestClassic/ZQuestClassic/commit/e18e94dc21)). 
   >
- Prevent gap below the dungeon top wall with Newer Player Movement [`777f5bc93`](https://github.com/ZQuestClassic/ZQuestClassic/commit/777f5bc93e2399eeda6ae19aefa2cab60081ce4a)
   &nbsp;
   >In an NES dungeon with the big Hero hitbox and 'Newer Hero Movement', the Hero was stopped 8 pixels short of the top wall. They can now walk right up to it, the same as with the other movement rules.  
   >
   >Regressed in 2.55-alpha-116 ([9762141dbe](https://github.com/ZQuestClassic/ZQuestClassic/commit/9762141dbe)). 
   >
- Walking too close to a Guy with Newer Player Movement [`a984dc0ce`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a984dc0ced59770792f3b39ab34e548cf6e6ec82)
   &nbsp;
   >In a room where a Guy blocks off the top of the screen, the Hero could walk 8 pixels further up than intended when using the small Hero hitbox and 'Newer Hero Movement', overlapping the Guy's row. The Hero now stops at the same spot as with the other movement rules.  
   >
   >Bug introduced when Newer Player Movement was added in 2.55-alpha-114 ([e18e94dc21](https://github.com/ZQuestClassic/ZQuestClassic/commit/e18e94dc21)). 
   >
- Far away damage combos hurting with Newer Player Movement [`ec3f1b450`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ec3f1b450f125473e46ee4606ec48838b84d8603)
   &nbsp;
   >With 'Newer Hero Movement', walking sideways into the corner of a solid combo checked the wrong spot for a damage combo. A damage combo at the top of the screen in that column could hurt the Hero as they were shoved around the corner.  
   >
   >Bug introduced when Newer Player Movement was added in 2.55-alpha-114 ([e18e94dc21](https://github.com/ZQuestClassic/ZQuestClassic/commit/e18e94dc21)). 
   >
- Dark room light radii differ by a pixel in gcc builds [`c9b6e56cf`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c9b6e56cf9c47f6fed7279e69ba6402c8b434931)
- Multishot shooter combos' shots rotated a degree off on arm64 [`7a4bb74c3`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7a4bb74c3581ab6c162640480de46a94fc913905)

### Editor

- Accept typed accented letters in multi-line text fields [`4d10f1725`](https://github.com/ZQuestClassic/ZQuestClassic/commit/4d10f1725323a6213fc42e9844bc0f04f16f74d7)
   &nbsp;
   >Multi-line text fields, such as the text of a message string, ignored typed characters like "ä" on Windows, macOS and x86 Linux, but took them on ARM Linux. They are now accepted everywhere, as single-line text fields already did.  
   >
   >Bug introduced when multi-line text fields were added in 2.55-alpha-104 ([96c0695999](https://github.com/ZQuestClassic/ZQuestClassic/commit/96c0695999)). 
   >
- Copy and paste accented letters in text fields [`84059f879`](https://github.com/ZQuestClassic/ZQuestClassic/commit/84059f879548f3a2ed73710e846a6dfa0ed58d05)
   &nbsp;
   >Copying text with a typed letter like "ü" out of a text field, or with the string editor's Copy Text button, put nothing on the clipboard. Pasting such letters from elsewhere resulted in garbage characters, though the string itself drew them right.  
   >
   >Bug introduced when copy and paste were added in 2.55-alpha-109 ([1dd991d5f8](https://github.com/ZQuestClassic/ZQuestClassic/commit/1dd991d5f8)). 
   >
- Prevent crash when compiling scripts with a very long compiler message [`561a8f1b4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/561a8f1b46d0851d6a066a3552dc7c4931d1d43a)
   &nbsp;
   >Compiling scripts could crash the editor when the compiler printed a single very long message.  
   >
   >Bug introduced when the compiler's output was shown in the editor's console in 2.55-alpha-106 ([971dde0b5a](https://github.com/ZQuestClassic/ZQuestClassic/commit/971dde0b5a)). 
   >

### ZScript

- Optimizer calling a method on its own argument [`71a5ec802`](https://github.com/ZQuestClassic/ZQuestClassic/commit/71a5ec802e670a9c1002af0fe5caf010115ca1bf)
   &nbsp;
   >Calling a method on an object that was just loaded or created, with an argument that loads another object of the same type, could run the method on the argument instead:  
   >
   >    Game->CreateMessage()->CopyStyle(Game->LoadMessageData(1));  
   >
   >Bug introduced when the ZASM optimizer's stack pass was added in 3.0.0-prerelease.23+2024-01-07 ([a273d27c3a](https://github.com/ZQuestClassic/ZQuestClassic/commit/a273d27c3a)). 
   >

# Documentation

### ZScript

- Set qr_BROKEN_NEWER_MOVEMENT_WATER_HOPS as added in 2.55.20 [`6c6631a2a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6c6631a2a204fcf23c92eccaba6ab3011308deb0)

# Refactors

- Add shared helpers for reading and writing UTF-8 text [`7a7f1bc47`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7a7f1bc4758c6266467f4c20e014b362c0286178)

# Tests

- Check that fonts with accented letters keep them [`d63113f6f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d63113f6f75f76d34709efff3070e5aa0fb87b3c)
- 'Newer Player Movement' collision matches the other movement rules [`49b491e94`](https://github.com/ZQuestClassic/ZQuestClassic/commit/49b491e94384cd9c6da067acd8ba7fda8fdd397a)
   &nbsp;
   >Checks the dungeon top wall, a room blocked off by a Guy, and corner shoves around damage combos, under all three movement rules. 
   >
- Record script source paths relative to the repo for test quests [`5cbc4076d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5cbc4076d7323c78d0b59ed2cc07be9bb2114ab1)
- Run the auto script tests in a quest generated from the classic template [`23a8e84ff`](https://github.com/ZQuestClassic/ZQuestClassic/commit/23a8e84ff613c03d4f8b734b7e2092d88acefcf0)
- Move the auto script tests out of playground [`7a98114a1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7a98114a1c6649897b26a8ae4d46c7192c2027b9)
- Add auto tests for `Game->CreateMessage` and an optimizer fix [`f607ad451`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f607ad45179d36edeb1bab53a43a301a53308331)
- Keep an uploaded replay's baseline when it falls back to its pin [`bc30dded8`](https://github.com/ZQuestClassic/ZQuestClassic/commit/bc30dded8ad8d4861b6ea6cf5dadc57374303c0e)

# CI

- Run every replay under gcc, limited to 10k frames [`1c727b083`](https://github.com/ZQuestClassic/ZQuestClassic/commit/1c727b083f7e6bedfc301e2398648b4405498336)
