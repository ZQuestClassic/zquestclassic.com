---
title: "3.0 Prerelease 245 2026-12-16"
description: ""
date: 2026-12-17T07:35:47Z
assets: 
  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.245%2B2026-12-16/3.0.0-prerelease.245%2B2026-12-16-linux-aarch64.tar.gz"
    name: "3.0.0-prerelease.245+2026-12-16-linux-aarch64.tar.gz"
    platform: linux-aarch64
    size: 34275012

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.245%2B2026-12-16/3.0.0-prerelease.245%2B2026-12-16-linux-x64.tar.gz"
    name: "3.0.0-prerelease.245+2026-12-16-linux-x64.tar.gz"
    platform: linux
    size: 35077429

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.245%2B2026-12-16/3.0.0-prerelease.245%2B2026-12-16-mac-universal.dmg"
    name: "3.0.0-prerelease.245+2026-12-16-mac-universal.dmg"
    platform: mac
    size: 41011947

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.245%2B2026-12-16/3.0.0-prerelease.245%2B2026-12-16-windows-arm64.zip"
    name: "3.0.0-prerelease.245+2026-12-16-windows-arm64.zip"
    platform: windows-arm64
    size: 37073800

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.245%2B2026-12-16/3.0.0-prerelease.245%2B2026-12-16-windows-x64.zip"
    name: "3.0.0-prerelease.245+2026-12-16-windows-x64.zip"
    platform: windows-x64
    size: 36594009

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.245%2B2026-12-16/3.0.0-prerelease.245%2B2026-12-16-windows-x86.zip"
    name: "3.0.0-prerelease.245+2026-12-16-windows-x86.zip"
    platform: windows-win32
    size: 34654568
prerelease: true
id: 486036835
tag_name: "3.0.0-prerelease.245+2026-12-16"
channel: '3'
tags:
  - releases
---

# Features

### ZScript

- Let a comment at the end of a line document more [`96669c7cf`](https://github.com/ZQuestClassic/ZQuestClassic/commit/96669c7cfd1fd19b43861bf6450789ae03976c93)
   &nbsp;
   >A comment at the end of a line is used as documentation for what that line declares. It now also works for:  
   >
   >- a constant whose type is a typedef, such as `DEFINE X = 1; // ...`
   >- every variable or enum member declared on the line, not only the
   >  first
   >
   >
   >&nbsp;
   >
   >Such a comment may also end with `@versionadded`, `@versionchanged` or `@deprecated` tags, so a short description and a tag fit on one line. 
   >
- Make portal a sprite [`ada6a0e62`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ada6a0e62f9bf492846854f289ccf8432f893885)
   &nbsp;
   >The `portal` class now shares the `sprite` base class with npcs, weapons, items, ffcs and the Hero, so a portal can be given to anything that takes a `sprite`.  
   >
   >This gives portals what scripts could not reach before: the variables that change how a sprite is drawn (CSet, script tile, extended size, scale, rotation, flip, draw style, draw offsets, invisibility, light), 32 `Misc` values, and owned objects. The engine animation of a portal can also now be turned off, to set its tile directly.  
   >
   >The engine still only warps the Hero by distance from the portal, and never moves one, so the hitbox and movement variables do nothing. 
   >
- Let ffcs use more of the sprite variables [`e6dd23642`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e6dd2364263cf39d8594f748dfe9fe656848c525)
   &nbsp;
   >For a ffc, these now work as they do for other sprites:  
   >
   >* DrawXOffset and DrawYOffset move where it is drawn.
   >* InvisibleTimer hides it, and counts down.
   >* DrawStyle can make it translucent.
   >* LightRadius, LightShape and LightOffset make it emit light.
   >
   >
   >&nbsp;
   >
   >NoCollisionTimer also counts down, though a ffc has no use for it. 
   >
- `Hero->ScriptTile`, ScriptFlip and Animation work as for other sprites [`52b2314a6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/52b2314a6d847e3034292d0fee75cd0a1564ead1)
   &nbsp;
   >Hero->ScriptTile now defaults to -1 and any tile from 0 up is drawn exactly as given, so tile 0 can be used and the attack animation no longer moves on from the script's tile. Hero->Tile and Hero->Flip keep the engine's values while a script tile or flip is set.  
   >
   >Hero->Animation now does something: while it is false, the engine leaves the Hero's Tile, Flip and Extend for scripts to set.  
   >
   >Older quests get the new compat rule "Old Hero->ScriptTile, ScriptFlip and Animation", which keeps how these worked before. 
   >

# Bug Fixes

### Player

- Enemies in sideview fell off ledges too early in old quests [`467dc6ad0`](https://github.com/ZQuestClassic/ZQuestClassic/commit/467dc6ad0ea98a76f9fdf9264b8e7bbdf4d07b68) [Discord](https://discord.com/channels/876899628556091432/1312547999334793348)
   &nbsp;
   >In quests saved before 2.55-alpha-112, an enemy in sideview fell as soon as the left half of its hitbox was off the ground. Walking left off a ledge, it fell while still mostly over it and slid down the side. In 2.50 it stood until both halves were off. This made the second Bubble puzzle in level 1 of "The Forbidden City" hard to solve: the Bubble has to fall straight down past a ledge onto a switch.  
   >
   >Those quests now get the new compat rule "2.50 Enemy Sideview Platform Hitbox", which checks both halves again.  
   >
   >Regressed in 2.55-alpha-112 ([ca85669d60](https://github.com/ZQuestClassic/ZQuestClassic/commit/ca85669d60)). 
   >
- Make the portals of saved portals when entering a screen [`e1bca7016`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e1bca7016fb0750ed2590ffc669043ffa5620433)
   &nbsp;
   >Entering a screen only made the Magic Mirror's portal, so a saved portal a script created never showed up.  
   >
   >Regressed in 3.0.0-prerelease.89+2025-02-18 ([6b5e98dd70](https://github.com/ZQuestClassic/ZQuestClassic/commit/6b5e98dd70)). 
   >
- Keep a sprite's light on when the sprite isn't drawn [`b73cb59ea`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b73cb59ea9a1c8764e7a4c5d6502c7b8185c2835)
   &nbsp;
   >In a dark room, the light of a sprite went out whenever the sprite was drawn in an unusual way or not at all: bombs while exploding, sword beams while breaking apart, enemies drawn cloaked, flickering or invisible enemies, and the Hero when invisible or flickering from a hit.  
   >
   >Also, sprite->InvisibleTimer now hides exploding bombs, sword beam shards and cloaked enemies.  
   >
   >Bug introduced when sprite light was added in 2.55-alpha-97 ([7ff7d99a27](https://github.com/ZQuestClassic/ZQuestClassic/commit/7ff7d99a27)). 
   >

### ZScript

- Pixels written to a blank tile were never drawn [`b276f9e32`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b276f9e328a6d66a88ab1289841c39c4eac25cfb)
   &nbsp;
   >Pixels a script wrote with Graphics->SetTilePixel to a tile that started out blank never showed up, unless something else had already made the tile non-blank, such as copying another tile onto it.  
   >
   >Bug introduced when Graphics->SetTilePixel was added in 2.55-alpha-120 ([b9b290a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/b9b290a1)). 
   >
- A class could not extend a class defined after it [`4309ef689`](https://github.com/ZQuestClassic/ZQuestClassic/commit/4309ef68909d4ea311574e5b85e83ed84bb24607)
   &nbsp;
   >A class whose @extends named a class defined later (for example, in a file included afterwards) failed with "Unknown class in @extends". In the VS Code extension, this broke opening a bindings file like sprite.zh, since the open file is compiled after everything else.  
   >
   >Bug introduced when @extends was added in 3.0.0-prerelease.77+2024-10-27 ([93048592847](https://github.com/ZQuestClassic/ZQuestClassic/commit/93048592847)). 
   >
- Load the Magic Mirror's saved portal with -1 [`dcf08c2da`](https://github.com/ZQuestClassic/ZQuestClassic/commit/dcf08c2da6f60b8bfbb60bb7acc1b8d680989419)
   &nbsp;
   >`Game->LoadSavedPortal(-1)` is documented to give the saved portal of the Magic Mirror, but gave an invalid pointer.  
   >
   >Bug introduced when saved portals were added in 2.55-alpha-114 ([debfac90f5](https://github.com/ZQuestClassic/ZQuestClassic/commit/debfac90f5)). 
   >

### Visual Studio Code Extension

- Show errors from other files [`fc5e2682a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/fc5e2682acaef598968d2e04ffaa9a836bd20902)
   &nbsp;
   >An error in a file other than the one being edited (such as an included file) was left out of the extension's diagnostics, so the extension only showed a generic error on the first character. Now the error is shown at the top of the file, with its message and where it happened.  
   >
   >Bug introduced when compiler diagnostics were added in 3.0.0-prerelease.61+2024-08-05 ([6ae06e15d7b](https://github.com/ZQuestClassic/ZQuestClassic/commit/6ae06e15d7b)). 
   >

# Documentation

- Add a guide to keeping old quests and replays working [`d4b1896e0`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d4b1896e047bbfd5145003e08d2ef78aebdea059)
   &nbsp;
   >Explains when a player change needs a compat rule, a replay version check, a section version change, or nothing, with past commits as examples, and how the 2.55 branch differs. 
   >
- Move the quest inspection guide out of AGENTS.md into a skill [`4a6a1a28d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/4a6a1a28df6d85225b34007ae3e1ef95e537967c)
   &nbsp;
   >AGENTS.md is loaded into every agent session, and this guide was over a third of it. It is only needed when looking inside a quest file, so it is now a skill that loads on demand, with a pointer left behind. 
   >
- Show the version a script symbol was added as a small badge [`f0083a3ee`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f0083a3ee34531c6e14b403ada509131520deccb)
   &nbsp;
   >On the ZScript API pages, a symbol that only says which version added it now shows that version as a badge at the end of its signature, instead of a full-width "Added in version" box under it. Hovering the badge shows "Added in <version>".  
   >
   >Notes that carry text, such as a version change, still get a box, and it now comes after the description rather than before it. 
   >

### ZScript

- `mapdata->Flags[]` is the raw screen flag bytes [`cdd381315`](https://github.com/ZQuestClassic/ZQuestClassic/commit/cdd381315e5c5597e26e3c1e784a77e894891765)
   &nbsp;
   >The docs said mapdata->Flags[] holds the screen flags split into groups, indexed by ScreenFlagGroup. It actually reads and writes the 11 bytes of flags as the engine stores them: bit b of Flags[i] is Flag[i * 8 + b]. The grouped description now goes on mapdata->SFlags[], which had no description.  
   >
   >screendata->ScreenFlags[] is the same raw array. Its docs now say so, and give its length as 11 instead of 10. 
   >
- Note which 2.55 releases fixed script functions [`8817901e2`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8817901e20d52af4ebdc009f97937341c8e7c316)
   &nbsp;
   >The bindings now say, for each function or variable, which 2.55.x release fixed a bug in it and what changed. This covers the npc walk functions and portal loaders fixed in 2.55.20 ([62ca08b514](https://github.com/ZQuestClassic/ZQuestClassic/commit/62ca08b514)), and other fixes from 2.55.10 through 2.55.20 that were never noted.  
   >
   >The note on Screen->Arc and bitmap->Arc said 3.0, but that fix shipped in 2.55.16. 
   >
- Note which 2.55 releases added script symbols [`fb6b4fc5c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/fb6b4fc5cc19c2c48e80dd30a62aaddc720b1068)
- Correct how `Screen->LoadPortal` counts portals [`9d6cb894d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9d6cb894d88e70926b5ac092dc93ea857fbcef0e)
   &nbsp;
   >It said portals are numbered from 1, but they are numbered from 0, like `Screen->Portals`. It also did not say that -1 loads the Magic Mirror's portal. 
   >
- Note which sprite variables each sprite type ignores [`0bcb81c16`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0bcb81c1617f2f2c7fc3b939e65e9a4dbe3515fd)
   &nbsp;
   >Many variables of the sprite class do nothing for some of the classes that extend it, mostly ffc. Say so on each variable, and correct the note on SwitchHooked, which does work for ffc and Hero. 
   >
- Document the npc movement functions' walk type argument [`711fbd249`](https://github.com/ZQuestClassic/ZQuestClassic/commit/711fbd249a2962f7293a391550cba823b9940505)
   &nbsp;
   >Explain what each NPCWalkType value does, and which apply to the scripted movement functions (Move, CanMove, CanPlace, ...) versus the engine walk functions (NewDir, ConstantWalk, ...). Rename the argument from "special" to "walk_type" to say what it is; scripts are unaffected, since ZScript arguments can't be passed by name. Also correct the CanMove/CanMoveAtAngle/CanMoveXY descriptions: they check a move without making it. 
   >
- Explain what each polygon render mode does [`5bb173964`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5bb173964c39b9c7ee95192d09b309ddd8219617)
   &nbsp;
   >Rewrite the PolygonRenderMode docs: what the perspective, masked, lit and translucent variants do, how the solid-color modes read each vertex's color, and why PT_COLSHADED is nearly unusable. Link the render mode argument of the Quad and Triangle draw functions to it, and correct bitmap->Quad3D claiming to be identical to Screen->Quad. 
   >

# Refactors

- Declare the mirror portal in one place [`894424e2f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/894424e2f3aa61ed513918cb8ebd73c4cfa3fa19)
- Avoid arithmetic between different enum types when reading old subscreens [`b36367293`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b36367293e2faf3cb706614a24c699136c1160cb)
- Avoid arithmetic between different enum types in pstream [`c5fe0874b`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c5fe0874b05929307db70aa26a18b8fe50a5150e)
   &nbsp;
   >Its two buffer size constants were separate anonymous enums, so subtracting one from the other mixed two enumeration types, which is deprecated since C++20. Make them constexpr ints, as a local edit. 
   >

### Editor

- Avoid bitwise ops between different enum types in Complex Mountain autocombo [`730bf0761`](https://github.com/ZQuestClassic/ZQuestClassic/commit/730bf076135719c67af4c5ed73726ad5b0eab88e)
   &nbsp;
   >The Complex Mountain autocombo's extra connection flags were an anonymous enum, so OR-ing them with the direction flags combined two enumeration types. That is deprecated since C++20 and ill-formed in C++26. Make them constexpr uint32_t values, matching the type of the connection flags. 
   >

# Tests

- Cover script API that only uploaded replays reached [`6d58599a4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6d58599a491241ad48a97a16792f7996185ab779)
   &nbsp;
   >Coverage showed these were run only by players' uploaded replays:  
   >
   >- paldata: colors
   >- Game: BottleState[], DMapCompass[], DMapContinue[], save name,
   >  GetScreenFlags()
   >- mapdata: SideWarpID[], LayerOpacity[], InitD[], Flags[]
   >- itemdata: InitD[]
   >- dmapdata: MapInitD[], DisabledItems[]
   >- shopdata: Type, HasItem[]
   >- genericdata: ExitState[]
   >- Input: ReadKey[]
   >- Audio: PanStyle, MusicRefresh
   >- subscreen widget: Flags[], VisibleFlags[], CSet[]
   >- npc: Shield[], Attack(), LinedUp(), ConstantWalk8(), friendly enemy
   >  types
   >- Hero: Immortal, BunnyClk, LadderX/Y, Diagonal
   >
- Fail when a ZScript test script that should compile does not [`a911e1c69`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a911e1c69a0df97354f6feef7d8f5fafd7f6d78c)
   &nbsp;
   >A test script that failed to compile got the compile error recorded as its expected output, and then passed without checking any ZASM. On 2.55, four auto tests were like that because they lacked an include.  
   >
   >Now only scripts in tests/scripts/errors, scripts with "err" in their name, and a short list of others may fail to compile. The check runs before the snapshot is compared or updated. 
   >
- Name the namespace_options scripts as ones that fail to compile [`ea7032137`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ea70321373152b5c3bd8bdbd439237ca319f15df)
   &nbsp;
   >These two were the only scripts outside tests/scripts/errors that are meant to fail to compile without "err" in their name, so the test kept a list of them. They are now namespace_options_err.zs and namespace_options_import_err.zs, and the list is gone. 
   >
- Cover sprite lights of each shape and darkness setting [`6d0401e66`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6d0401e6692b8c0a017f574db0aa2efa8af39e6e)
   &nbsp;
   >The Hero, an enemy and a weapon each emit a light in a dark room, for each light shape (and each direction of a cone), with several dither types, dither and transparency percents, and a light wave. The replay's screen hashes cover what is drawn.  
   >
   >It was recorded while each sprite's light was emitted once a frame, and still passes now that the Hero, enemies and weapons emit it twice when they reach the shared sprite draw. 
   >

# CI

- ZScript version lint only warns when main and 2.55 are out of step [`9e4801ca7`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9e4801ca794bc5c1d3d33ecf1e4a3b7aad5879b0)
   &nbsp;
   >Some of what the lint finds is only main and releases/2.55 being out of step: a quest rule picked to 2.55 but not pushed there yet, or a symbol picked to 2.55 that main still tags as added in 3.0. These are now warnings instead of failures: the lint exits 2 for them, and CI shows them in the run's summary. A symbol missing its version tag still fails, including any other quest rule.  
   >
   >CI now runs the lint on one platform only, so a warning appears once. 
   >
