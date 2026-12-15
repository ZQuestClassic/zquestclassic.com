---
title: "3.0 Prerelease 244 2026-12-14"
description: ""
date: 2026-12-15T05:08:18Z
assets: 
  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.244%2B2026-12-14/3.0.0-prerelease.244%2B2026-12-14-linux-aarch64.tar.gz"
    name: "3.0.0-prerelease.244+2026-12-14-linux-aarch64.tar.gz"
    platform: linux-aarch64
    size: 34262051

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.244%2B2026-12-14/3.0.0-prerelease.244%2B2026-12-14-linux-x64.tar.gz"
    name: "3.0.0-prerelease.244+2026-12-14-linux-x64.tar.gz"
    platform: linux
    size: 35068363

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.244%2B2026-12-14/3.0.0-prerelease.244%2B2026-12-14-mac-universal.dmg"
    name: "3.0.0-prerelease.244+2026-12-14-mac-universal.dmg"
    platform: mac
    size: 41001075

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.244%2B2026-12-14/3.0.0-prerelease.244%2B2026-12-14-windows-arm64.zip"
    name: "3.0.0-prerelease.244+2026-12-14-windows-arm64.zip"
    platform: windows-arm64
    size: 37063764

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.244%2B2026-12-14/3.0.0-prerelease.244%2B2026-12-14-windows-x64.zip"
    name: "3.0.0-prerelease.244+2026-12-14-windows-x64.zip"
    platform: windows-x64
    size: 36586393

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.244%2B2026-12-14/3.0.0-prerelease.244%2B2026-12-14-windows-x86.zip"
    name: "3.0.0-prerelease.244+2026-12-14-windows-x86.zip"
    platform: windows-win32
    size: 34647961
prerelease: true
id: 482815912
tag_name: "3.0.0-prerelease.244+2026-12-14"
channel: '3'
tags:
  - releases
---

# Features

### Player

- -dump-screen lists the combos a screen's combos turn into [`48b9adb36`](https://github.com/ZQuestClassic/ZQuestClassic/commit/48b9adb36c5432a7a90de6f0fe5832178ef2936a)
   &nbsp;
   >-dump-screen now has "reachable_combos": the combos a screen doesn't
   >start with, but that its combos turn into during play - a pot cut into a
   >floor switch, an opened chest, an animation's next combo, what a lifted
   >pot leaves behind, a trigger's combo change - each with what turns into
   >it. "combo_triggers" now has their triggers too, and those of the combos
   >on layers 1 to 6 and in their secret combos.
   >
   >
   >&nbsp;
   >
   >A floor switch hidden under a "Slash->Next" pot was invisible to the dump before, since only the pot is placed on the screen. 
   >
- -dump-screen says what triggers a screen's secrets [`98aad530a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/98aad530acc16f57b6610448aaba220e649eae6e)
   &nbsp;
   >-dump-screen now has "secrets_triggered_by", everything that can
   >trigger the screen's secrets:
   >
   >
   >&nbsp;
   >
   >* combos stepped on or lit (placed, or reached by cutting a pot, ...)
   >* combo triggers that trigger secrets, and combo scripts that can
   >* flags hit by a weapon, played on with the whistle, or pushed onto
   >* the enemies-cleared and item-pickup screen flags
   >* enemies with the Trigger Secrets defense
   >* a screen string with the trigger secrets SCC
   >* FFC, screen and global scripts whose code can trigger secrets
   >* other screens whose secrets carry over to this one
   >
   >
   >&nbsp;
   >
   >and "secret_changes", what every position on every layer and every FFC becomes when the secrets trigger. A layer uses its own layer screen's secret combos, which is easy to get wrong when reading the dump by hand. 
   >
- -dump-screen shows layer combos and where the hero can walk [`70f9ad220`](https://github.com/ZQuestClassic/ZQuestClassic/commit/70f9ad2208a0d504ffd75a3bacdd0d09de6f9371)
   &nbsp;
   >-dump-screen now has "layer_combos", the combos on layers 1 to 6 (the
   >same fields as "combos", plus each one's layer), and "walkability": the
   >screen as 22 rows of 32 characters, one per quarter of a combo, built
   >from the solidity of layers 0 to 2 and solid FFCs. It also marks push
   >blocks, pitfalls, liquid, damaging combos and warps
   >("walkability_legend").
   >
   >
   >&nbsp;
   >
   >The walkability is of the screen as the hero enters it, with its dungeon doors in place. Those depend on the DMap the screen is shown on, so the dump also has that DMap ("DMap") and the screen's doors ("doors").  
   >
   >Telling which parts of a screen connect took a dump of each layer screen and a script before. 
   >
- Name screen flags and scripts in -dump-screen, add -dump-strings [`8c6e261af`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8c6e261afd748db02086c62a830d36fc72f65ec9)
   &nbsp;
   >-dump-screen now has the names of the screen flags that are set
   >("flag_names"), the screen its secrets carry over to ("carryover"), the
   >screen's script, and each script's name next to its number.
   >
   >
   >&nbsp;
   >
   >-dump-strings prints every string as one line of JSON, with its number,
   >the string it continues into, and its text as the string editor shows
   >it - for finding what an NPC or sign says from the string number in its
   >script's InitD.
   >
- Add -render-screen, to draw a screen as a PNG [`4b7338c29`](https://github.com/ZQuestClassic/ZQuestClassic/commit/4b7338c290d157273c9909bd9776108ab9bb9ee1)
   &nbsp;
   >`zplayer -render-screen <qst> <map> <screen> <out.png>` draws a screen's layers and FFCs as the game would on entry, in the palette of a DMap that shows it (or the one given with -render-DMap). With -render-overlay, it is drawn at twice the size with where the hero can walk marked over it, and every position that the screen's secrets change outlined. 
   >
- 'Disable LA_HOPPING' makes solid water hops quick [`2e9025732`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2e90257320875062b237542076c6915701c5ac3b) [Discord](https://discord.com/channels/876899628556091432/1578216156009861261)
   &nbsp;
   >With 'Disable LA_HOPPING' on, the Hero now hops into solid water with Flippers as soon as they push against it, instead of having to push against it for a moment first, and hops in and out at walking speed. This is how the hop already worked with 4-way gridlock, and it now works the same with all three movement rules.  
   >
   >Older quests get the new compat rule "'Disable LA_HOPPING' doesn't speed up solid water hops", which keeps the push and the slower hop. 
   >

### ZScript

- Add IsValidObject [`08071f955`](https://github.com/ZQuestClassic/ZQuestClassic/commit/08071f9551f2371b692a4cd0025cf7238e28accc)
   &nbsp;
   >`IsValidObject(obj)` returns true if `obj` refers to a custom user object (an instance of a class) that still exists.  
   >
   >A variable typed as a class keeps its object alive, so this is only needed for objects kept in an `int` or `untyped` variable. 
   >

# Bug Fixes

- Screen gravity no longer shares its setting with the maze flags [`9f08ed4dd`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9f08ed4dd799893ae602ea7a04b1e05bdc8ba1d8)
   &nbsp;
   >Turning on a screen's custom gravity also turned on "Can Get Lost In Maze" and "Loopy Maze", and turning on either maze flag gave the screen custom gravity (of 0, unless set). Older quests are converted when loaded: a maze flag on its own stays a maze flag with no custom gravity, and custom gravity stays on screens that aren't mazes.  
   >
   >Bug introduced when per-screen custom gravity was added in 3.0.0-prerelease.131+2025-08-31 ([e2f856083a](https://github.com/ZQuestClassic/ZQuestClassic/commit/e2f856083a)). 
   >

### Player

- Draw bombed doors in the right place on the map view [`e2d56a7ca`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e2d56a7ca25750334996f47df3c957ada6c3bdcc)
   &nbsp;
   >The map view (and the map picture saved from the menu) drew a bombed door's overlay 56 pixels above the door, so it was mostly cut off.  
   >
   >Regressed in 3.0.0-prerelease.89+2025-02-18 ([6b5e98dd70](https://github.com/ZQuestClassic/ZQuestClassic/commit/6b5e98dd70)). 
   >

### ZScript

- Make script number conversions agree between build types [`2f789e91c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2f789e91c1e8dfa00c998bdf30c64c58bd630366)
- Some read-only internal arrays could be written to [`6f22e1d5a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6f22e1d5a3d011306bce906300e22a556ca06815)
   &nbsp;
   >Game->Scrolling[] accepted writes, changing the engine's own scrolling state. Several other read-only arrays silently ignored writes instead of reporting an error.  
   >
   >Regressed in 3.0.0-prerelease.115+2025-06-30 ([df3ce2079c](https://github.com/ZQuestClassic/ZQuestClassic/commit/df3ce2079c)). 
   >
- `mapdata->FFCPosState[]` rejected the last FFC [`59929c25f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/59929c25f5a64c0a20bdc1063c32d418fe362483)
   &nbsp;
   >mapdata->FFCPosState[] is indexed by FFC number (starting at 1), but was bounds checked as if it started at 0, so the last FFC's index was rejected.  
   >
   >Bug introduced when this was added in 3.0.0-prerelease.194+2026-06-14 ([3643d5c261](https://github.com/ZQuestClassic/ZQuestClassic/commit/3643d5c261)). 
   >
- Debugger mishandled 1-indexed internal arrays [`fe23785de`](https://github.com/ZQuestClassic/ZQuestClassic/commit/fe23785de03958ab6b64bdb46155362cb04e328d)
   &nbsp;
   >In the debugger, 1-indexed internal arrays like Screen->LayerMap[] showed the wrong values (the first was always 0 and the last was missing), could not be read or written at their last index, allowed index 0, and had negative indices one off. Arrays of a mapdata's FFCs (like mapdata->FFCData[]) also showed the wrong values, shifted by one.  
   >
   >Bug introduced when the debugger was added in 3.0.0-prerelease.161+2026-02-16 ([c7a2ccbb84](https://github.com/ZQuestClassic/ZQuestClassic/commit/c7a2ccbb84)). 
   >
- Negative indices on mapdata FFC arrays were one FFC off [`174deb724`](https://github.com/ZQuestClassic/ZQuestClassic/commit/174deb724285da2a60f9834ef0ea7a28382715d3)
   &nbsp;
   >mapdata->FFCData[-1] (and the other mapdata->FFC* arrays) read and wrote the second-to-last FFC instead of the last, and -SizeOfArray errored instead of reaching the first FFC.  
   >
   >Bug introduced when negative internal array indices were added in 3.0.0-prerelease.134+2025-09-28 ([fae2ad2b](https://github.com/ZQuestClassic/ZQuestClassic/commit/fae2ad2b)). 
   >
- Prevent crash writing `subscreenwidget->Counter[]` on percent bars [`a92f71864`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a92f71864306f7147de0816a448050b7654a7703)
   &nbsp;
   >Writing to subscreenwidget->Counter[] for a Counter Percent Bar widget crashed the game. It now sets the widget's counter.  
   >
   >Regressed in 3.0.0-prerelease.115+2025-06-30 ([df3ce2079c](https://github.com/ZQuestClassic/ZQuestClassic/commit/df3ce2079c)). 
   >
- `file->ReadChars` broke past index 65535 of the buffer [`8a92cdda6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8a92cdda6e1270fb6c2a3c1d09e13845c89b73c4)
   &nbsp;
   >file->ReadChars used a 16-bit index into the buffer, so reading at a position past 65535 (or more than 65535 characters) wrapped around and wrote the characters, and the null terminator, to the wrong part of the buffer.  
   >
   >Bug introduced when file->ReadChars was added in 2.55-alpha-75 ([ef54b03d25](https://github.com/ZQuestClassic/ZQuestClassic/commit/ef54b03d25)). 
   >
- Prevent crash in array draws when the array ends mid-entry [`750b52589`](https://github.com/ZQuestClassic/ZQuestClassic/commit/750b52589f9b2a7e9b74435d89d8b3266ca28ceb)
   &nbsp;
   >Screen->PutPixels, Screen->Lines, Screen->DrawTiles and Screen->DrawCombos read their array in fixed-size entries (4, 10, 5 and 5 values). If the array's size was not a multiple of that, the player crashed when drawing the last, incomplete entry. That entry is now ignored.  
   >
   >Bug introduced when these functions were added in 2.55-alpha-1 ([355ec3d9ff](https://github.com/ZQuestClassic/ZQuestClassic/commit/355ec3d9ff), [48edc87059](https://github.com/ZQuestClassic/ZQuestClassic/commit/48edc87059)). 
   >
- Triangle3D ignored the z of its third vertex [`590f7fc3d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/590f7fc3d2980007c7d29ff759883a52a6c23a19)
   &nbsp;
   >Screen->Triangle3D and bitmap->Triangle3D only read the first 8 of the 9 values in their position array, so the third vertex's z was always 0. This warped perspective-correct textures (such as PT_PTEXTURE).  
   >
   >Bug present since at least 2.53 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1), the initial commit). 
   >
- `bitmap->Triangle3D` drew too low on user bitmaps [`42e0ddbe1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/42e0ddbe1a5996071a3567c45c5b4f33d4f095a1)
   &nbsp;
   >bitmap->Triangle3D drew 56 pixels lower than requested when drawing to a bitmap created by a script, unlike every other bitmap drawing function.  
   >
   >Bug introduced when bitmap->Triangle3D was added in 2.55-alpha-1 ([d4ac10bda2](https://github.com/ZQuestClassic/ZQuestClassic/commit/d4ac10bda2)). 
   >
- `bitmap->Quad3D` logged a debug message on every call [`64a558154`](https://github.com/ZQuestClassic/ZQuestClassic/commit/64a558154851abaa9ac78ccb77323eb3646976ab)
   &nbsp;
   >Every bitmap->Quad3D call logged "Quad3D texture is ..." to the console.  
   >
   >Bug introduced in 2.55-alpha-26 ([69ff691e47](https://github.com/ZQuestClassic/ZQuestClassic/commit/69ff691e47)). 
   >
- printf/sprintf read past the end of the format string [`85f90e1fe`](https://github.com/ZQuestClassic/ZQuestClassic/commit/85f90e1fe76668d4fdc5d7d61f89d4fb55aee086)
   &nbsp;
   >printf, sprintf, printfa and sprintfa could read memory past their buffers, adding garbage to the output (or crashing) when the format string ended with a lone '%', or used a 4-digit minimum digits value (like "%01234d").  
   >
   >Bug introduced when sprintf was added in 2.55-alpha-75 ([fb25d06770](https://github.com/ZQuestClassic/ZQuestClassic/commit/fb25d06770)). 
   >
- printf dropped text after an invalid format specifier [`64a4225eb`](https://github.com/ZQuestClassic/ZQuestClassic/commit/64a4225ebf64967e67277bdbef3f5b5f551017f0)
   &nbsp;
   >When a printf/sprintf format string used an invalid specifier (which logs an error), the plain text following it was also dropped from the output, up until the next valid specifier. For example, `printf("%q abc %d", 5)` printed "5" instead of " abc 5".  
   >
   >Bug introduced when invalid specifiers became errors in 2.55-alpha-75 ([cd640b827b](https://github.com/ZQuestClassic/ZQuestClassic/commit/cd640b827b)). 
   >
- `shopdata->Type` said info shop 0 was an item shop [`eae22d45a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/eae22d45af5349fb0664b3d6ba34536a4881d1e9)
   &nbsp;
   >shopdata->Type returned 1 (item shop) for the first info shop instead of 2. Also documents what Type's values mean.  
   >
   >Bug introduced when shopdata->Type was added in 2.55-alpha-51 ([936141cf](https://github.com/ZQuestClassic/ZQuestClassic/commit/936141cf)). 
   >
- `bottleshopdata->Combo[]` was bounded to the counter count [`2ab26bae9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2ab26bae9b6aa0f65dc8c3a406a01d2bf63b4764)
   &nbsp;
   >Setting bottleshopdata->Combo[] to a combo above 106 stored 106 instead.  
   >
   >Regressed in 3.0.0-prerelease.115+2025-06-30 ([df3ce2079c](https://github.com/ZQuestClassic/ZQuestClassic/commit/df3ce2079c)). 
   >
- `npcdata->InitD[]` and `WeaponInitD[]` limited to 0 - 21.4747 [`08b6a1989`](https://github.com/ZQuestClassic/ZQuestClassic/commit/08b6a1989d4f76652697cd8dcd822f419b0270a8)
   &nbsp;
   >Values written to npcdata->InitD[] and WeaponInitD[] were bounded between 0 and 21.4747.  
   >
   >Regressed in 3.0.0-prerelease.171+2026-04-10 ([4541c666fa](https://github.com/ZQuestClassic/ZQuestClassic/commit/4541c666fa)). 
   >
- `subscreenwidget->PageTransArgs[]` limited to 0 - 0.0255 [`a2606deaa`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a2606deaaa5771c694106aea8181bcf77d0a312b)
   &nbsp;
   >Values written to subscreenwidget->PageTransArgs[] were bounded between 0 and 0.0255 (so integer args all became 0).  
   >
   >Regressed in 3.0.0-prerelease.115+2025-06-30 ([df3ce2079c](https://github.com/ZQuestClassic/ZQuestClassic/commit/df3ce2079c)). 
   >
- `spritedata->Flags[SPRFL_BEHIND]` could not be used [`59505ecfe`](https://github.com/ZQuestClassic/ZQuestClassic/commit/59505ecfee4c9c9397eca1cd5ac0e1ce3dee4947)
   &nbsp;
   >Reading or writing it logged an invalid index error instead.  
   >
   >Regressed in 3.0.0-prerelease.115+2025-06-30 ([df3ce2079c](https://github.com/ZQuestClassic/ZQuestClassic/commit/df3ce2079c)). 
   >
- Combotrigger screen state arrays were too long [`8c24d5b04`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8c24d5b0417b0d6bbb23b170f4a6e4b83845ce44)
   &nbsp;
   >combotrigger->ReqScreenState[] and UnreqScreenState[] accepted 256 indices instead of one per screen state, and ReqScreenExState[] and UnreqScreenExState[] accepted 256 instead of 32. Indices past the real states did nothing; they now log an error.  
   >
   >Bug introduced when screen state trigger requirements were added in 3.0.0-prerelease.144+2025-11-25 ([ae5ef3317c](https://github.com/ZQuestClassic/ZQuestClassic/commit/ae5ef3317c)). 
   >
- Dropsetdata `Items[]` and `Chances[]` rejected dropset 0 [`ebf964d1d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ebf964d1dd4571b7177dca7cf124ce8c83160592)
   &nbsp;
   >For dropset 0, reading dropsetdata->Items[] and Chances[] logged an "invalid dropsetdata" error and returned a default value, and writing them did nothing.  
   >
   >Regressed in 3.0.0-prerelease.115+2025-06-30 ([df3ce2079c](https://github.com/ZQuestClassic/ZQuestClassic/commit/df3ce2079c)). 
   >
- Sprite data 0 treated as invalid [`406bdaf91`](https://github.com/ZQuestClassic/ZQuestClassic/commit/406bdaf91774f0ee03697cf5d45d6fdeabefeb84)
   &nbsp;
   >Reading spritedata->CSet or FlashCSet for sprite 0 returned -1, and spritedata->Flags[] could not be read or written for sprite 0. Each logged an invalid pointer error instead.  
   >
   >Regressed in 3.0.0-prerelease.115+2025-06-30 ([df3ce2079c](https://github.com/ZQuestClassic/ZQuestClassic/commit/df3ce2079c)) for Flags[], and in 3.0.0-prerelease.119+2025-07-14 ([b809aa2aa2](https://github.com/ZQuestClassic/ZQuestClassic/commit/b809aa2aa2)) for CSet and FlashCSet. 
   >
- `Game->Swap`*Subscreens rejected every index but 0 [`43ffa15f1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/43ffa15f14a18228df62b18d6d41cdb209d6e635)
   &nbsp;
   >Game->SwapActiveSubscreens, SwapPassiveSubscreens and SwapOverlaySubscreens misread their index arguments, so any index other than 0 was rejected as invalid and nothing was swapped.  
   >
   >Bug introduced when these functions were added in 2.55-alpha-119 ([0d049c6554](https://github.com/ZQuestClassic/ZQuestClassic/commit/0d049c6554)). 
   >
- itemdata script variables accepted one past the last script [`abfbcd5e3`](https://github.com/ZQuestClassic/ZQuestClassic/commit/abfbcd5e37d174770710c9c3260859e162277adc)
   &nbsp;
   >itemdata->Script, PickupScript and SpriteScript could be set to 256, which is not a valid script slot. They now clamp to 255 again.  
   >
   >Regressed in 3.0.0-prerelease.161+2026-02-16 ([1f397dc208](https://github.com/ZQuestClassic/ZQuestClassic/commit/1f397dc208)). 
   >
- Messagedata Tile and PortraitTile accepted one past the last tile [`ac933da11`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ac933da11295035923dc0b709b24ea59bd450ac4)
   &nbsp;
   >messagedata->Tile and messagedata->PortraitTile could be set to one past the last tile. Showing that string then read past the end of the tile list.  
   >
   >Bug introduced when messagedata->Tile was added in 2.54-Alpha-21 ([128d95bd58](https://github.com/ZQuestClassic/ZQuestClassic/commit/128d95bd58)). 
   >
- npcdata tile and offset variables used the wrong limits [`7c80e14a6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7c80e14a6645072e17123adf9eca67b367e6a714)
   &nbsp;
   >npcdata->Tile and STile could not be set above 255, and ExTile and FrozenTile could be set past the last tile. npcdata->DrawXOffset, DrawYOffset, DrawZOffset, HitXOffset and HitYOffset could not be set to negative values.  
   >
   >Bug introduced when npcdata was added in 2.54-Alpha-21 ([9a4276623b](https://github.com/ZQuestClassic/ZQuestClassic/commit/9a4276623b)). 
   >
- `Game->Misc[]` read and wrote the max counters [`1812729d9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/1812729d95419e1ea8706994fecb669bd1ce0f62)
   &nbsp;
   >In old quests, Game->Misc[] read and wrote the counters' max values (Game->MCounter[]) instead of the quest's misc values set in Init Data.  
   >
   >Bug introduced when Game->Misc[] was restored in 3.0.0-prerelease.137+2025-10-20 ([90aa2e38f3](https://github.com/ZQuestClassic/ZQuestClassic/commit/90aa2e38f3)). 
   >
- `Game->DMapMIDI[]` read and wrote the wrong MIDI [`401cbbb12`](https://github.com/ZQuestClassic/ZQuestClassic/commit/401cbbb1254c75720f438be79a5466b943b421da)
   &nbsp;
   >Writing Game->DMapMIDI[] always stored the given value as-is, so the special values for Dungeon, Level 9, Overworld and None set a different MIDI. Reading it also returned the wrong values, and writing it did nothing for a DMap that had no music set.  
   >
   >Regressed in 3.0.0-prerelease.115+2025-06-30 ([df3ce2079c](https://github.com/ZQuestClassic/ZQuestClassic/commit/df3ce2079c)). 
   >
- Subscreenwidget `RequiredMaps[]` and `RequiredScreens[]` swapped [`5c0adb697`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5c0adb6977fc79b33db894801024d21ce8eef300)
   &nbsp;
   >subscreenwidget->RequiredMaps[] accessed the widget's required screens, and RequiredScreens[] its required maps. RequiredMaps[] is indexed by map number (like Game->CurMap), and is now large enough for the last map.  
   >
   >Bug introduced when these were added in 3.0.0-prerelease.141+2025-11-18 ([530b991d5d](https://github.com/ZQuestClassic/ZQuestClassic/commit/530b991d5d)). 
   >
- Setting `combodata->LiftFlags[]` to a raw true cleared it [`f3f811070`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f3f81107025f18513d99148324400f2316fefdc1)
   &nbsp;
   >Setting a flag to a true that isn't stored as 1.0, such as a comparison result in a script compiled with the old BOOL_TRUE_RETURN_DECIMAL option, cleared the flag instead. Reading a set flag also gave values other than 1 when read as a number.  
   >
   >Regressed in 3.0.0-prerelease.115+2025-06-30 ([df3ce2079c](https://github.com/ZQuestClassic/ZQuestClassic/commit/df3ce2079c)). 
   >
- Setting `npc->DrownCombo` also changed `npc->FakeZ` [`a0496b508`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a0496b5088e932bc119b237c62cde436ab983b45)
   &nbsp;
   >In quests with scripts compiled by older versions, writing an enemy's DrownCombo also set its FakeZ (and the Hero's, if the enemy was holding the Hero) to the same number.  
   >
   >Regressed in 2.55-alpha-107 ([637081e646](https://github.com/ZQuestClassic/ZQuestClassic/commit/637081e646)). 
   >
- `combodata->CSet2` and CSet2Flags were set incorrectly [`df9ff755d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/df9ff755dba74e7349b875f290fc52f130486402)
   &nbsp;
   >Writing combodata->CSet2 set the CSet2 offset to 7 for any positive value, and for a negative value set it to -8 while also turning on all four CSet2 corners. Reading a negative CSet2 also returned the wrong value (e.g. -7 instead of -1). Writing combodata->CSet2Flags set the wrong corners.  
   >
   >Bug introduced when these were added in 2.55-alpha-107 ([490d0f865a](https://github.com/ZQuestClassic/ZQuestClassic/commit/490d0f865a)). 
   >
- Old `npcdata->Flags` and Flags2 setters clobbered each other [`874f3f4e3`](https://github.com/ZQuestClassic/ZQuestClassic/commit/874f3f4e36b2ce9de6bb9fa2e6537a3e64913754)
   &nbsp;
   >In quests with scripts compiled by older versions, writing npcdata->Flags2 overwrote the enemy's Flags instead, and writing either cleared the other.  
   >
   >Regressed in 3.0.0-prerelease.62+2024-08-15 ([4124b2982c](https://github.com/ZQuestClassic/ZQuestClassic/commit/4124b2982c)). 
   >
- `eweapon->TotalDYOffset` returned the wrong value [`17b6e1f7c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/17b6e1f7cc4baeacc1939a09136ee58f4563b66a)
   &nbsp;
   >eweapon->TotalDYOffset returned its Y offset divided by 10000 (e.g. 0.0008 instead of 8), plus the switch hook offset.  
   >
   >Bug introduced when TotalDYOffset was added in 2.55-alpha-100 ([e895ad2dd2](https://github.com/ZQuestClassic/ZQuestClassic/commit/e895ad2dd2)). 
   >
- Itemsprite ShadowXOffset and ShadowYOffset read swapped [`ea7eea3a0`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ea7eea3a040186e3e99ad36036ac4572bdc8f6ca)
   &nbsp;
   >In quests with scripts compiled by older versions, reading an item's ShadowXOffset returned the shadow's Y offset, and ShadowYOffset its X offset. Writing them was correct.  
   >
   >Bug introduced when these were added in 2.55-alpha-107 ([634d5040ba](https://github.com/ZQuestClassic/ZQuestClassic/commit/634d5040ba)). 
   >
- Combo trigger tint values read back scaled up [`6fb708932`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6fb708932b90d7063a9ba09db2608ca97d02484b)
   &nbsp;
   >With the 'Scripts use 6-bit color' quest rule, reading combodata's TrigTintR, TrigTintG and TrigTintB, or combotrigger's TintR, TintG and TintB, returned the stored 8-bit value instead of the 6-bit value that was written (e.g. 40 after writing 10).  
   >
   >Regressed in 3.0.0-prerelease.110+2025-06-14 ([56e9081285](https://github.com/ZQuestClassic/ZQuestClassic/commit/56e9081285)). 
   >
- Some combotrigger variables read back as the wrong value [`fb0679eab`](https://github.com/ZQuestClassic/ZQuestClassic/commit/fb0679eab586d799d2b7633b9649b7223a83c00d)
   &nbsp;
   >Reading combotrigger's DestHeroX/Y/Z, ReqHeroX/Y/Z, ReqHeroJump, HeroBounce, ForceIceVx/Vy, GravityStrength and TerminalVelocity returned only the whole part divided by 10000 (e.g. 0.0032 after writing 32.5).  
   >
   >Regressed in 3.0.0-prerelease.123+2025-08-01 ([eb4dd3928d](https://github.com/ZQuestClassic/ZQuestClassic/commit/eb4dd3928d)). 
   >
- `sprite->ShadowXOffset`/ShadowYOffset wrong past 21 pixels [`872dfa3fc`](https://github.com/ZQuestClassic/ZQuestClassic/commit/872dfa3fcedf64239aba1af1c7839a6f634c7f8e)
   &nbsp;
   >Reading sprite->ShadowXOffset or ShadowYOffset returned a garbage value when the offset was 22 or more pixels in either direction.  
   >
   >Bug introduced when the sprite class was added in 3.0.0-prerelease.77+2024-10-27 ([9304859284](https://github.com/ZQuestClassic/ZQuestClassic/commit/9304859284)). 
   >
- `sprite->FakeJump` on an enemy holding the Hero set his Jump [`75a658c6c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/75a658c6c94118dfc4a63222599a1b14d31b4e5a)
   &nbsp;
   >Writing sprite->FakeJump for an enemy that is holding the Hero (like a Wallmaster) set the Hero's Jump instead of his FakeJump. npc->FakeJump was not affected.  
   >
   >Bug introduced when the sprite class was added in 3.0.0-prerelease.77+2024-10-27 ([9304859284](https://github.com/ZQuestClassic/ZQuestClassic/commit/9304859284)). 
   >
- `portal->WarpSFX` and WarpEffect read back as 0 or 1 [`deee4ce88`](https://github.com/ZQuestClassic/ZQuestClassic/commit/deee4ce8887deb2f74ed49d68b2d9e24c6b6da27)
   &nbsp;
   >Reading portal->WarpSFX or portal->WarpEffect returned 1 if it was 0, and 0 otherwise, instead of the sound or effect that was set.  
   >
   >Bug introduced when portal was added in 2.55-alpha-114 ([debfac90f5](https://github.com/ZQuestClassic/ZQuestClassic/commit/debfac90f5)). 
   >
- Setting `eweapon->Vx`/Vy dropped fractional speeds [`2204724c0`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2204724c04b3e86c16a1f010f53ecf83c6045837)
   &nbsp;
   >Setting eweapon->Vx or Vy rounded the weapon's speed down to a whole number of pixels per frame, so slow weapons stopped moving entirely. lweapon->Vx/Vy were not affected.  
   >
   >Bug introduced when Vx/Vy were added in 2.55-alpha-107 ([634d5040ba](https://github.com/ZQuestClassic/ZQuestClassic/commit/634d5040ba)). 
   >
- `Hero->SetItemSlot()` 'force' ignored until scripts were recompiled [`5748b387f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5748b387f5a731fe2e10b3e483c36a847fef74cd)
   &nbsp;
   >The third argument (ITM_REQUIRE_NONE, ITM_REQUIRE_INVENTORY, ...) was taken from leftover script state when it was a constant, so whether the item had to be owned or follow the A slot rule was effectively random, and often the item wasn't set at all. Recompiling a script already fixed this; now scripts work without being recompiled.  
   >
   >Regressed in 2.55-alpha-112 ([48e99905dc](https://github.com/ZQuestClassic/ZQuestClassic/commit/48e99905dc)). 
   >
- `Hero->SetItemSlot()` put Y button items on the X button [`97ebfa64c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/97ebfa64cc1617b356dcac5a6dba154f36582b8e)
   &nbsp;
   >Setting the Y button's item with Hero->SetItemSlot() (with no requirements) made the X button use that item, and left the Y button using its previous item.  
   >
   >Regressed in 2.55-alpha-117 ([f13ef43cad](https://github.com/ZQuestClassic/ZQuestClassic/commit/f13ef43cad)). 
   >
- `Screen->OceanSFX` could not be set for other region screens [`052d2c943`](https://github.com/ZQuestClassic/ZQuestClassic/commit/052d2c943446b9afc18d91d92ffdd16061946b2e)
   &nbsp;
   >In a scrolling region, writing Screen->OceanSFX did nothing unless Screen referred to the screen the Hero is on.  
   >
   >Regressed in 3.0.0-prerelease.89+2025-02-18 ([6b5e98dd70](https://github.com/ZQuestClassic/ZQuestClassic/commit/6b5e98dd70)). 
   >
- Clearing `mapdata->FFCRunning[]` did not restart scripts on web [`35df7030e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/35df7030e90f54d8e20e9f0627c0f78144d289fa)
   &nbsp;
   >In the web version, setting mapdata->FFCRunning[] to false left the FFC's script running from where it was, instead of restarting it.  
   >
   >Bug introduced when the web JIT was added in 3.0.0-prerelease.16+2023-12-20 ([08254299cb](https://github.com/ZQuestClassic/ZQuestClassic/commit/08254299cb)). 
   >
- Changing `ffc->Script` misbehaved for other region screens [`9ad7ecba8`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9ad7ecba8fa6e6f5fd921fc6c4daa638ecfc34ab)
   &nbsp;
   >In a scrolling region, changing the Script of an FFC on any screen but the top-left one restarted the matching FFC on the top-left screen instead, while the changed FFC kept the old script's state. Also, an FFC script was wrongly blocked from changing the Script of the matching FFC on another screen, and an FFC on another screen was allowed to change its own Script.  
   >
   >Regressed in 3.0.0-prerelease.89+2025-02-18 ([6b5e98dd70](https://github.com/ZQuestClassic/ZQuestClassic/commit/6b5e98dd70)). 
   >
- `mapdata->Script` restarted the wrong screen's script [`fda8b5140`](https://github.com/ZQuestClassic/ZQuestClassic/commit/fda8b5140ce2f4554883182bc025c366e4c06f4b)
   &nbsp;
   >Setting Script on a mapdata from Game->LoadTempScreen() restarted the screen script of the screen the calling script is on, rather than that of the mapdata's screen, which instead kept the old script's state under the new script. In a region these can differ. Setting it on a layer's mapdata restarted the screen's script too, though layers don't run screen scripts.  
   >
   >Regressed in 3.0.0-prerelease.89+2025-02-18 ([6b5e98dd70](https://github.com/ZQuestClassic/ZQuestClassic/commit/6b5e98dd70)). 
   >
- Make variables that ignored writes read-only [`8021e5477`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8021e5477671a761481acb9bfaae08d4ad286793)
   &nbsp;
   >Game->Standalone, Hero->InputMouseB, Screen->MovingBlockX, Screen->MovingBlockY and npc->MiscFlags could be assigned to, but the engine always ignored it. They are now read-only, so assigning to them is a compile error.  
   >
   >Bug present since at least 2.53 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1), the initial commit). 
   >
- The debugger showed the wrong shop's `shopdata->Type` [`e96b10942`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e96b10942f7392779e92f773a687cd6dc8af3010)
   &nbsp;
   >Inspecting a shopdata in the debugger showed the Type of whichever shop the script used last, rather than its own.  
   >
   >Bug introduced when the debugger was added in 3.0.0-prerelease.161+2026-02-16 ([c7a2ccbb84](https://github.com/ZQuestClassic/ZQuestClassic/commit/c7a2ccbb84)). 
   >
- Prevent crash writing some read-only variables [`b78281cb9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b78281cb9539231b001c26c55115d67bd474202f)
   &nbsp;
   >Scripts compiled before Game->Standalone, Hero->InputMouseB, npc->MiscFlags, Screen->MovingBlockX and Screen->MovingBlockY were made read-only crashed the player when they wrote to one. These writes are now ignored again.  
   >
   >Regressed in 3.0.0-prerelease.172+2026-04-14 ([d7523f4f81](https://github.com/ZQuestClassic/ZQuestClassic/commit/d7523f4f81)). 
   >
- `combodata->Tile` and `spritedata->Tile` could go past the last tile [`447ea1da5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/447ea1da577ccfe3a2828fd4d51f6b181125282c)
   &nbsp;
   >combodata->Tile and spritedata->Tile could be set to tiles past the last one (up to 214747), instead of being capped at the last tile.  
   >
   >Bug introduced when combodata was added in 2.54-Alpha-21 ([18f0286c49](https://github.com/ZQuestClassic/ZQuestClassic/commit/18f0286c49)), and when spritedata was added in 2.54-Alpha-21 ([0e734eb0ad](https://github.com/ZQuestClassic/ZQuestClassic/commit/0e734eb0ad)). 
   >
- `combodata->Script` could be set past the last combo script [`7195d4f6d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7195d4f6d4d216fe6b69613c84e956304ed9ff01)
   &nbsp;
   >combodata->Script accepted script numbers up to 32767, which ran nothing, instead of being capped at the last combo script.  
   >
   >Bug introduced when combodata->Script was added in 2.55-alpha-51 ([a4901d5aba](https://github.com/ZQuestClassic/ZQuestClassic/commit/a4901d5aba)). 
   >
- Npc WeaponSprite could be set past the last sprite [`a3ba4b681`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a3ba4b6816fba17486e4951c0ac11deae9ebf4e5)
   &nbsp;
   >npcdata->WeaponSprite and npc->WeaponSprite could be set past the last sprite, which could crash the game when the enemy fired.  
   >
   >Bug introduced when npc->WeaponSprite was added in 2.54-Alpha-1 ([0ecc4bf680](https://github.com/ZQuestClassic/ZQuestClassic/commit/0ecc4bf680)), and when npcdata->WeaponSprite was added in 2.54-Alpha-21 ([9a4276623b](https://github.com/ZQuestClassic/ZQuestClassic/commit/9a4276623b)). 
   >
- `Game->LoadGenericData()` accepted one past the last script [`85e07153f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/85e07153fc5879492904c04218d44765cfb9ec87)
- Screen scripts could change their own script via mapdata [`5553c18aa`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5553c18aabaec548bb9b34c375ec8d27e7053379)
   &nbsp;
   >A screen script is not allowed to change its own Screen->Script, but it could do so through mapdata->Script, which reset the script while it was still running. That is now refused the same way.  
   >
   >Bug introduced when mapdata->Script was added in 2.55-alpha-26 ([f70a49f710](https://github.com/ZQuestClassic/ZQuestClassic/commit/f70a49f710)). 
   >

# Documentation

- Describe the new quest dump outputs and -render-screen [`520bc2517`](https://github.com/ZQuestClassic/ZQuestClassic/commit/520bc2517def2be9a5de8dfb3720fd72d1195bab)
   &nbsp;
   >Also how to put the hero anywhere on the screen in a replay, for checking that a route through a quest works. 
   >

### ZScript

- Mark the new message string functions as added in 2.55.20 [`d7269e94f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d7269e94feae788f92f7dcc3598b390ebeb6bc4d)
   &nbsp;
   >Game->CreateMessage, messagedata->ID and messagedata->CopyStyle are being cherry-picked to 2.55, so they are no longer new in 3.0. 
   >
- Fix broken links and wrong array docs in the bindings [`2b8f9eee5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2b8f9eee5e7b8762ed0ec653817579a3e7ef3639)
   &nbsp;
   >Many links in the docs pointed at symbols that don't exist (most of the combo trigger flags, musicdata, weapondata and others), so they showed as plain text. Some array docs were also wrong: bottledata->Amount[] and IsPercent[] said they were indexed by counter, Counter[] holds counters rather than being indexed by them, MoveFlags[] arrays named their index enum as their value, and several arrays that only cover part of their index enum didn't say how long they are. 
   >

# Chores

- Update the 2.55 cherry-pick skill for the auto tests' new layout [`95f70388c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/95f70388c94f03d871d146d81cce029ac7606ec3)

# Refactors

### ZScript

- Check bitwise flag array sizes at compile time [`0cc0c4be8`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0cc0c4be8130389bf98b6485db3a7b00e061daf4)
   &nbsp;
   >A bitwise flags array with more flags than its member has bits would shift past the end of the member. 
   >
- Wrap negative mapdata FFC array indices in one place [`750f3e451`](https://github.com/ZQuestClassic/ZQuestClassic/commit/750f3e45134e569e0cbeccdf3fcaf92c29570bfa)
   &nbsp;
   >The 1-indexed arrays that skip the index check (the mapdata FFC arrays) now have their negative indices wrapped by the array itself, instead of by helpers that each of their 38 getters and setters had to call. This also drops the unused skipIndexCheck(). 
   >
- Write printf output directly instead of in chunks [`b62f87064`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b62f8706415739252cc0ee2976e89db6f191d4ff)
   &nbsp;
   >printf/sprintf copied the format string into a 256 character buffer and flushed it in chunks. Every flush and early return had to keep the buffer terminated and its index in step, which is where several of the recent printf bugs came from. The output is now written straight to the stream, so there is no buffer to get wrong. 
   >
- Collapse `Hero->SetItemSlot()` into one slot assignment [`c1f97a8d9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c1f97a8d9ff536c27d0538f3dfa500e4a194d3c4)
   &nbsp;
   >Hero->SetItemSlot() repeated the same four-slot switch for each of the four 'force' values. The force flags are now checked first, then the slot is set once. The repetition is how the Y button case came to set the X button. 
   >

# Tests

- Update the known good uploaded replays [`a1f7067fe`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a1f7067feed4123f442915e50fe0d200c745a9e7)
   &nbsp;
   >Rebuilt from every uploaded replay, with the build of main.  
   >
   >Added: 182 Different length: 3 
   >
- Add a build option that records which code a replay runs [`a12d5fb68`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a12d5fb6809c443c62b57f35dacc5d580379207e)
- Let a known good uploaded replay run for only part of its baseline [`0631d73b2`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0631d73b25e825c4c798ad6e0c9b95d7d58aec20)
- Simplify choosing how much of each uploaded replay runs [`94fdf6ae6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/94fdf6ae6ef0ee66f9c59a3e208f78c929e358c4)
- Choose how much of each known good uploaded replay CI runs [`40fc423a7`](https://github.com/ZQuestClassic/ZQuestClassic/commit/40fc423a77ad647f968195effd7230238980af3b)
- Stop a playback of an uploaded replay where an assert stops [`13be8fe26`](https://github.com/ZQuestClassic/ZQuestClassic/commit/13be8fe2612fcd6563e12b15b72e359c5598f3de)
- Cover the `npc->WeaponSecondarySFX` crash fix [`58e22bd67`](https://github.com/ZQuestClassic/ZQuestClassic/commit/58e22bd677e1bd043f246d3a212c25fd3ab6799d)
- Check `Game->Misc[]` in the scripting register tests [`dc5129fba`](https://github.com/ZQuestClassic/ZQuestClassic/commit/dc5129fbabc24c5b03bc6db318560850167753f9)
   &nbsp;
   >Game->Misc[] has no binding anymore, so an auto script test can't reach it. 
   >

# CI

- Choose how much of each uploaded replay CI runs in the weekly update [`dea14df0f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/dea14df0fdd2fee46d6fbb0cd149126c562a2f58)
- Show what other frame budgets would cover in the weekly update [`a13f54f2f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a13f54f2f7f7536ce0cba6ca470576dd82f7fe69)
- Count the uploaded replays in the weekly code coverage report [`7cf61f3af`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7cf61f3af8bc14b786dc410f81e3216027a9987e)
- Install ccache on macOS from its release, not Homebrew [`236a10247`](https://github.com/ZQuestClassic/ZQuestClassic/commit/236a102477a6c0297fb5c64686c6957a03a92859)
   &nbsp;
   >Homebrew no longer publishes x86_64 bottles, and since the Dec 11 macos-15-intel runner image (newer Homebrew, ccache 4.14.4) `brew install ccache` builds ccache and its whole dependency tree - LLVM, Python, Rust, z3 - from source. The Intel build job never got past installing dependencies.  
   >
   >Download ccache's universal macOS binary instead, checksum pinned, and add it to PATH for the later steps. 
   >
- Play all of yuurand.zplay in the weekly code coverage run [`d39d232c6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d39d232c6a33b7cd7a422047e322ee577375d8f7)
