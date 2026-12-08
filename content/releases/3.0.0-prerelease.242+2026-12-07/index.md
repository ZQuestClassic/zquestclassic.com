---
title: "3.0 Prerelease 242 2026-12-07"
description: ""
date: 2026-12-08T06:16:52Z
assets: 
  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.242%2B2026-12-07/3.0.0-prerelease.242%2B2026-12-07-linux-aarch64.tar.gz"
    name: "3.0.0-prerelease.242+2026-12-07-linux-aarch64.tar.gz"
    platform: linux-aarch64
    size: 34183379

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.242%2B2026-12-07/3.0.0-prerelease.242%2B2026-12-07-linux-x64.tar.gz"
    name: "3.0.0-prerelease.242+2026-12-07-linux-x64.tar.gz"
    platform: linux
    size: 34981793

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.242%2B2026-12-07/3.0.0-prerelease.242%2B2026-12-07-mac-universal.dmg"
    name: "3.0.0-prerelease.242+2026-12-07-mac-universal.dmg"
    platform: mac
    size: 40940315

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.242%2B2026-12-07/3.0.0-prerelease.242%2B2026-12-07-windows-arm64.zip"
    name: "3.0.0-prerelease.242+2026-12-07-windows-arm64.zip"
    platform: windows-arm64
    size: 37007654

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.242%2B2026-12-07/3.0.0-prerelease.242%2B2026-12-07-windows-x64.zip"
    name: "3.0.0-prerelease.242+2026-12-07-windows-x64.zip"
    platform: windows-x64
    size: 36532584

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.242%2B2026-12-07/3.0.0-prerelease.242%2B2026-12-07-windows-x86.zip"
    name: "3.0.0-prerelease.242+2026-12-07-windows-x86.zip"
    platform: windows-win32
    size: 34595672
prerelease: true
id: 473432611
tag_name: "3.0.0-prerelease.242+2026-12-07"
channel: '3'
tags:
  - releases
---

# Bug Fixes

### Player

- Lit bombs made by scripts exploded too early [`ef23e7975`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ef23e797549a37b864772e13bf2f91afffc6dbd8)
   &nbsp;
   >A lit bomb that comes from no item, like one a script creates, takes its fuse from the quest's bomb item. It had started using a fixed fuse of 50 frames instead, so in quests whose bomb item has a longer fuse, bombs made by scripts went off early.  
   >
   >Regressed in 3.0.0-prerelease.120+2025-07-19 ([b43e006d74](https://github.com/ZQuestClassic/ZQuestClassic/commit/b43e006d74)). 
   >
- Enemy weapons set by scripts didn't movein old quests [`1704f4fa1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/1704f4fa18a972c8265ab9c620779ed63bfcc63c)
   &nbsp;
   >In quests made before 3.0, an enemy with no weapon in the editor could be given one by a script (npc->Weapon), but what it fired had a speed of 0 and stayed where it spawned. For example, the flying rocks in the desert sideview screens of "Link and Zelda: Panoply of Calatia" were stuck on the sides of the screen.  
   >
   >Regressed in 3.0.0-prerelease.67+2024-09-07 ([36f92c7bfc](https://github.com/ZQuestClassic/ZQuestClassic/commit/36f92c7bfc)). 
   >
- Enemy weapons set by scripts had the wrong speed in old quests [`be276b143`](https://github.com/ZQuestClassic/ZQuestClassic/commit/be276b143d24ccdb9dc276103d4d1723ef3419a4)
   &nbsp;
   >In quests made before 3.0, a weapon a script made an enemy fire (npc->Weapon) moved at the usual speed of the enemy's own weapon instead of its own. For example, the Zelda II hammer throwers in "Link and Zelda: Panoply of Calatia" threw their bolas at an arrow's speed. [1704f4fa18](https://github.com/ZQuestClassic/ZQuestClassic/commit/1704f4fa18) only fixed this for enemies with no weapon.  
   >
   >Regressed in 3.0.0-prerelease.67+2024-09-07 ([36f92c7bfc](https://github.com/ZQuestClassic/ZQuestClassic/commit/36f92c7bfc)). 
   >
- Wand magic fell in sideview when the player had a book [`048d618a8`](https://github.com/ZQuestClassic/ZQuestClassic/commit/048d618a81efe635c722b8993c617b926ca5761b)
   &nbsp;
   >When the player had a Magic Book, magic fired by a wand used the book's movement settings. In quests made before weapon movement settings existed, the book's are set to obey gravity (for the fire it makes), so in sideview rooms the wand's magic fell to the ground and bounced instead of flying upwards. Wand magic uses the wand's movement settings again.  
   >
   >Regressed in 3.0.0-prerelease.120+2025-07-19 ([b43e006d74](https://github.com/ZQuestClassic/ZQuestClassic/commit/b43e006d74)). 
   >

### Editor

- Solidity overlay shows liquid where the effect squares are off [`ba69bc7c1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ba69bc7c1b5ee1adf9f9fa3f2c6a2087cb5fe357) [Discord](https://discord.com/channels/876899628556091432/1570112870098800730)
   &nbsp;
   >The map's "Show Solidity" overlay drew every non-solid quarter of a Liquid combo as water, even quarters without the effect square set, which the game does not treat as water. It now matches the combo pane and the game.  
   >
   >Bug introduced when effect squares were added in 2.55-alpha-97 ([0f60ceb120](https://github.com/ZQuestClassic/ZQuestClassic/commit/0f60ceb120)). 
   >

### ZScript

- Old quests truncate strings to fit too-small arrays again [`5e80a9f51`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5e80a9f51561a061668ce36ecc31434a6a9fba9c)
   &nbsp;
   >Internal functions that fill a script array (npc->GetName, itemdata->GetName, strcpy, strcat, file->ReadString, ...) started growing the array to fit, which broke quests that relied on a small array cutting the string off - for example, Panoply of Calatia's enemy names showed the author's notes over the EXP counter. Quests made before that change now truncate again, via the new compat QR "Scripts truncate strings to fit too-small arrays". Functions that already grew the array keep doing so.  
   >
   >Regressed in 3.0.0-prerelease.223+2026-09-14 ([c47c0410f7](https://github.com/ZQuestClassic/ZQuestClassic/commit/c47c0410f7)). 
   >
- Strncmp and strnicmp swapped strings, ignored const length [`218453299`](https://github.com/ZQuestClassic/ZQuestClassic/commit/218453299a8c864d17e0df62ee788242c38e0711)
   &nbsp;
   >The strncmp and strnicmp global functions were broken in two ways:  
   >
   >- they swapped their two strings, so a result of 1 or -1 came out
   >  flipped.
   >- when the length was a constant, they ignored it and used whatever
   >  value was left over from earlier code as the length.
   >
   >
   >&nbsp;
   >
   >Scripts need to be recompiled to get the fixes.  
   >
   >Regressed in 2.55-alpha-26 ([ad1991bcb0](https://github.com/ZQuestClassic/ZQuestClassic/commit/ad1991bcb0)) and 2.55-alpha-112 ([0fc0b28858](https://github.com/ZQuestClassic/ZQuestClassic/commit/0fc0b28858)). 
   >
- `Hero->SetItemSlot` ignored a constant 'force' argument [`a161ddb94`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a161ddb9484e3c89109adc9e3dd30ae262a75478)
   &nbsp;
   >When the 'force' argument of Hero->SetItemSlot was a constant, it was ignored and whatever value was left over from earlier code (usually the item id) was used instead. Scripts need to be recompiled to get the fix.  
   >
   >Regressed in 2.55-alpha-112 ([0fc0b28858](https://github.com/ZQuestClassic/ZQuestClassic/commit/0fc0b28858)). 
   >
- `Audio->ContinueSound` ignored which sound to continue [`77105d4be`](https://github.com/ZQuestClassic/ZQuestClassic/commit/77105d4beb9042437689647be29c8221c3a2166f)
   &nbsp;
   >Audio->ContinueSound did not use the sound it was given, so it resumed some other sound, or none at all. Scripts need to be recompiled to get the fix.  
   >
   >Bug introduced when Audio->ContinueSound was added in 2.54-Alpha-1 ([cd79983d5b](https://github.com/ZQuestClassic/ZQuestClassic/commit/cd79983d5b)). 
   >
- Utol, ltou and convcase sometimes changed the wrong string [`b61d5aafa`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b61d5aafac880631753d27c5c63e197beeefc43d)
   &nbsp;
   >utol, ltou and convcase could change a different string from the one they were given, for example when given a global array. Scripts need to be recompiled to get the full fix.  
   >
   >Regressed in 2.55-alpha-112 ([0fc0b28858](https://github.com/ZQuestClassic/ZQuestClassic/commit/0fc0b28858)). 
   >
- Weapon MakeAngular/MakeDirectional changed wrong weapon [`b7597637b`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b7597637b584fc19c21957d0c4b5964eb9983479)
   &nbsp;
   >lweapon->MakeAngular, lweapon->MakeDirectional and eweapon->MakeAngular changed whichever weapon a script had used most recently, not the one they were called on. eweapon->MakeDirectional did nothing at all. Scripts need to be recompiled to get the fix.  
   >
   >Bug introduced when these were added in 2.55-alpha-107 ([634d5040ba](https://github.com/ZQuestClassic/ZQuestClassic/commit/634d5040ba)). 
   >
- `npc->RepairShield` repaired the wrong npc [`d120b4bbb`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d120b4bbb6f9ee126384206833cd870dff95e7c5)
   &nbsp;
   >npc->RepairShield repaired whichever npc a script had used most recently, not the one it was called on. Scripts need to be recompiled to get the fix.  
   >
   >Bug introduced when npc->RepairShield was added in 3.0.0-prerelease.79+2024-11-18 ([ef15f9019c](https://github.com/ZQuestClassic/ZQuestClassic/commit/ef15f9019c)). 
   >
- `websocket->GetError` could write to the wrong array [`d7fe80d47`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d7fe80d4784459cd672c74cf694ea0cc94aca515)
   &nbsp;
   >websocket->GetError could write the error to a different array from the one it was given, in some optimized scripts.  
   >
   >Bug introduced when websockets were added in 3.0.0-prerelease.35+2024-02-05 ([41c3622a43](https://github.com/ZQuestClassic/ZQuestClassic/commit/41c3622a43)). 
   >
- Tag quest rules with the 2.55 release that added them [`76657f714`](https://github.com/ZQuestClassic/ZQuestClassic/commit/76657f71452995287e80826d9e9ea0cb0dafd258)
   &nbsp;
   >Every quest rule missing from 2.55's hand-written ZScript header was documented as added in 3.0, including dozens that 2.55 has. Rules now say which 2.55.x release added them, and have no tag if they were already in 2.55.0. 
   >

### ZConsole

- [win] stop "Invalid parameter" error in debug console [`caab201b1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/caab201b137043663c5c169f07d83531654ef2d5)
   &nbsp;
   >The logging console could show "Invalid parameter - Rows=32765" when it opened, which looked like a script error. The console no longer runs the command that printed it. Its large scrollback buffer is also now set up correctly when the console window is wider than usual.  
   >
   >Bug introduced when the large console scrollback was added in 2.55.0 ([1e58612f0c](https://github.com/ZQuestClassic/ZQuestClassic/commit/1e58612f0c)). 
   >
- [win] harden console header parsing [`a75d0eaa2`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a75d0eaa2863471370ffc35808dbab0e97d3666c)
   &nbsp;
   >The logging console helper wrote one byte past its header buffer when given a header of 1024 bytes or more, and crashed when the header had no title. ZC always sends a short header with a title, so neither could happen in practice; only a different program serving the pipe could hit them.  
   >
   >Bug introduced when the logging console was added in 2.55.0 ([d837ccb220](https://github.com/ZQuestClassic/ZQuestClassic/commit/d837ccb220)), as a prebuilt helper; its source came in [6bd1fac2ed](https://github.com/ZQuestClassic/ZQuestClassic/commit/6bd1fac2ed). 
   >

# Refactors

- Keep combo animation state in one cache line [`84984dfd3`](https://github.com/ZQuestClassic/ZQuestClassic/commit/84984dfd3ff4d81c0d51665cd51e22b2a234bc97)
   &nbsp;
   >animate_combos() runs over every animated combo each frame (1-4k in the long uploaded replays), but the fields it reads were spread across the 352-byte newcombo, so each combo cost 2-3 cache lines. Moving o_tile, cur_frame, aclk and delay next to tile/frames/speed brings it to one. animate_combos went from 9.5% to 7.7% of replay CPU. 
   >
- Look up bounded_map elements once per access [`8ee512ab6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8ee512ab606aac9f4d7afde223079c6fce9d9eeb)
   &nbsp;
   >at() checked contains() and then indexed the map again. Engine object slot writes (script arrays backed by screen/generic data) went from 1.7% to 1.0% of CPU in a script-heavy uploaded replay. 
   >
- Find an old-style combo animation's last frame directly [`ccd94ee0e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ccd94ee0e1f218386e54e30ddcdb065fb55f68eb)
   &nbsp;
   >With the old combo animation (qr_NEW_COMBO_ANIMATION off), each frame advance looped over the animation's frames to see if it had reached the last one. The last frame's tile can be computed directly: skipped rows never change the tile's column, so the number of row crossings is known up front. Checked against the loop on 1.36 billion inputs with no mismatches.  
   >
   >This halved combo animation time in an old-style quest (12.6 to 6.0 us per frame), making its long uploaded replays about 7.5% faster. 
   >
- Inline the common case of combo animation [`1b6727f80`](https://github.com/ZQuestClassic/ZQuestClassic/commit/1b6727f801b5fd3d16b13c08e6ba56a376d976cd)
   &nbsp;
   >Most animated combos don't advance on a given frame. animate_combos() now handles that case inline and reads the animation QR once per frame instead of per combo, making the loop 5-17% faster. 
   >

### Player

- Use flat arrays for the current item cache [`5dac270c9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5dac270c945b97405b7763a076839b4feed79b6a)
   &nbsp;
   >The game asks for the current item of a type 400-500 times a frame, and each lookup went through an unordered_map. Two 512-entry arrays (4 KB) replace the maps. current_item_id went from 4.0% to 3.7% of CPU. 
   >

# Tests

- Let replay_uploads.py rebuild the known good list in shards [`724a0ee92`](https://github.com/ZQuestClassic/ZQuestClassic/commit/724a0ee92d3b05472f8696b726569cb6d6a0fcaf)
   &nbsp;
   >With --shard, --update --update_known_good takes only its share of the uploaded replays (whole quests, balanced by file size), downloads just those and the qst of each quest, and rebuilds only those quests' part of the known good list. That is what lets the rebuild run in CI, where one job cannot run every uploaded replay in time.  
   >
   >A quest that has left the database is now skipped with a warning. 
   >
- Update the known good uploaded replays [`d5d2d94f9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d5d2d94f9fd6a9d8fc20c3d5472459a68a7c4da6)
   &nbsp;
   >Rebuilt from every uploaded replay, with the build of main.  
   >
   >Added: 46 Different length: 5 
   >
- 2.55 replays recorded after a bug fix played back with the bug [`d209bc27c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d209bc27c1aaf4bc86f1f63b6493d44ace9d847f)
   &nbsp;
   >For bugs fixed in both 3.0 and 2.55, playing back a replay recorded in 2.55 brought the bug back even when the replay was recorded after 2.55 got the fix, because 2.55 replays always have replay version 39. Among others this used the old trig, so aimed enemy weapons flew slightly off, and rolled a random number for drops of nothing. Found with an uploaded replay of Link and Zelda: Panoply of Calatia recorded in 2.55.17.  
   >
   >Regressed in 3.0.0-prerelease.135+2025-10-08 ([33a6d74fa0](https://github.com/ZQuestClassic/ZQuestClassic/commit/33a6d74fa0)). 
   >
- Replay update mode accepted screens loading earlier than recorded [`bd9f13da5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/bd9f13da5bd42f181d0ab38682fd3612ca243cb4)
   &nbsp;
   >Updating a replay failed if a screen loaded later than when it was recorded, or not at all, but not if a screen loaded earlier, or one more time than recorded. A replay that played differently could then update anyway and keep the screen loads of the build that updated it, so later builds were checked against that build instead of the recording. An uploaded replay of Link and Zelda: Panoply of Calatia had been updated this way by a prerelease with a lit bomb bug. 
   >
- Add a script to find where two builds play a replay differently [`a81171938`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a81171938b103917134a2340556935314760f92e)
   &nbsp;
   >scripts/replay_rng_diff.py plays a replay with two builds (build folders or release versions) and reports the first frame where the state of the random number generator or the hero's position differs. With --calls it prints a stack trace for every draw from the generator in that frame, lined up between the two builds, which usually points right at the code that played differently.  
   >
   >For it, zplayer has -replay-rng-trace, which prints that state after every frame, and -replay-rng-trace-calls <first>-<last>, which prints a stack trace for every draw in those frames (where execinfo exists). 
   >
- Check uploaded replays against what the player recorded [`fc61be891`](https://github.com/ZQuestClassic/ZQuestClassic/commit/fc61be8916b86351f42fcfeb6346bc3757a65091)
   &nbsp;
   >--update reused the local copy of a replay that isn't known good, as
   >updated by whichever build last updated it, so a replay was checked
   >against that build rather than the recording. Such copies are now made
   >anew from the original for every update, as they are in CI.
   >
   >
   >&nbsp;
   >
   >--debug had the same problem, checked the version that last updated the
   >local copy rather than the one it was recorded with, and assumed every
   >replay recorded in 2.55.10 or later plays in 3.0.0-prerelease.1. It now
   >works from the original, bisects from the version it was recorded with
   >to the newest build of the same branch, and for a 2.55 replay that only
   >3.0 plays differently prints a scripts/replay_rng_diff.py command to
   >compare against a 2.55 build. Its bisect also quotes paths, which failed
   >on the mac app bundle's space.
   >
- Compare reports say how to find where a replay played differently [`8ac744cc4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8ac744cc4c63747be045c2a6c0f8361a66a521f9)
   &nbsp;
   >For a failure the frames can't show (an rng desync, a comment that differs), the compare report now gives the scripts/replay_rng_diff.py command that finds the first frame where the failing build plays differently than its baseline. A build is given as a release version when it can be downloaded, as build/Release for a local run, and otherwise as a placeholder naming the commit to build. 
   >
- Refresh known good uploaded replays recorded in 2.55 [`a3681f9ac`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a3681f9acc4a1873d1f04bf8aabfb0c872c4427f)
   &nbsp;
   >Since 2.55 replays get the bug fixes of the 2.55 release that recorded them, 122 known good uploaded replays recorded in 2.55 play differently than their baselines, which were recorded with the bugs. 70 differ only in graphics; in the rest, mostly of The Deep, the hero moves a pixel or two differently.  
   >
   >Each was checked against what the player recorded: built from the original, all play the whole recording without a screen loading early, late, or not at all. Six of them (four of The Deep, Path of Shadows and Destiny of the Oracles) could not be re-recorded from their old baselines, whose screen loads came from the bugged playback, so their baselines are made from the originals.  
   >
   >Titan's Gate is cut from 168087 frames to 138000. Past that the player restarts the game, which happens at a different frame from run to run (138535 or 138836), and later the game restarts where the player did not, on the builds before this change too.  
   >
   >Recorded locally on macOS, not in CI. 
   >
- Refresh 3 uploaded replay baselines [`9550ffbb7`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9550ffbb7f251ce74753bdbd71595e7dcf6f2bbe)
   &nbsp;
   >Re-recorded with this branch's build.  
   >
   >69162522CA4C5DAD4DA0CAEDA505FBFB/17b4a48d-6453-46f2-98f5-4c70d3f2d71c.zplay 69162522CA4C5DAD4DA0CAEDA505FBFB/3af895bf-b628-498f-be94-6fef44ce7e0e.zplay 69162522CA4C5DAD4DA0CAEDA505FBFB/407eb352-5595-466e-8b66-488499c56565.zplay 
   >
- Replay test ETA costed pending replays by the wrong replay [`d55cf8891`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d55cf88914938ff9d5eda924d69ddab23e18d0d1)
   &nbsp;
   >Every replay still waiting to run was estimated using the frame count of the last in-progress replay instead of its own, so the ETA could be far off when replay lengths vary, as with uploaded replays.  
   >
   >Bug introduced when the ETA was added in 3.0.0-prerelease.44+2024-03-12 ([a2ab3ac30a](https://github.com/ZQuestClassic/ZQuestClassic/commit/a2ab3ac30a)). 
   >
- Drop unreachable fallbacks from replay test ETA [`b8ae9e8ab`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b8ae9e8ab6cb781af7acab80f157a0b608af4eaf)
   &nbsp;
   >The ETA returns early until the running average fps is established, so the branches for the unestablished case could never run. 
   >
- Make replay test ETA more accurate [`b1b8a6bbb`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b1b8a6bbb846e0738210e2cd784b63a5631d95ec)
   &nbsp;
   >The ETA shown while running replay tests was often double the time left, mostly from assuming 10 seconds of startup per replay (it is about a quarter second locally). Now it:  
   >
   >- measures the per-replay startup time from replays that finished
   >- stops counting frames past a replay's frame limit (--max_duration)
   >- predicts a replay that was never measured, such as an uploaded one,
   >  from the speed of other replays of its quest
   >- scales measured replay speeds by how fast this run is going
   >- shows the time to 5 seconds under a minute, and 10 seconds under ten
   >
- Build large compare reports about 3.5x faster [`e17ff9cf4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e17ff9cf4efa9749cb07b81f572eb108581356c9)
   &nbsp;
   >A compare report of 590k snapshots (357k distinct) took 343 s, most of it decoding every image to hash it and then copying the distinct ones one at a time. It now takes 98 s, and writes the same report.  
   >
   >Images are hashed by worker processes once there are enough of them to pay for starting the workers. They are copies of compare_replays.py in a hidden --hash_images mode, given paths on stdin, rather than a multiprocessing pool, which would re-import the caller's main script in each worker (run_replay_tests.py runs at import). Threads only gained about 3x, as too much of the work holds the GIL.  
   >
   >The distinct images are copied by 8 threads, since creating the files is the cost; hard links were no faster on macOS. Snapshot paths are built as strings instead of with Path.relative_to, which alone took 30 s, and the snapshots of a results folder are only walked once. 
   >
- Replace a stale uploaded replay baseline without being asked [`5fe3dc36a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5fe3dc36ac680ae3fa5f15fcdced62163a4d1e21)
   &nbsp;
   >A local copy of a known good replay that is just a download of an older pin was kept, with a warning to pass --use_pinned_baselines, so an assert ran against baselines that predate the current pins. Only a copy recorded locally with --update needs keeping, and the two were already told apart for the warning. A stale download is now replaced with the pinned baseline, and the flag is only needed to discard a local recording.  
   >
   >The check for whether a copy was ever a pin now looks at every branch, so that it also holds with an older commit checked out. 
   >
- Add a second label line to playground auto tests [`9edb06c6b`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9edb06c6bf6b53a952ac1a2f63b819ffa7420ac7)
   &nbsp;
   >Test::Sublabel draws a second line under the case label, for showing which variant of a case is running. The next Test::Label clears it. 
   >

### ZScript

- Cover built-ins reading arguments from wrong registers [`b872b12d8`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b872b12d832b653e7d91e00a72e14d154ca59ee4)
   &nbsp;
   >Adds one auto test for strncmp/strnicmp, utol/ltou/convcase, Hero->SetItemSlot, the weapon MakeAngular/MakeDirectional functions, npc->RepairShield and websocket->GetError. Audio->ContinueSound can't be observed in a headless replay, so only the ZASM snapshot covers it.  
   >
   >The new global array shifts object UIDs by one in three other replays. 
   >

# CI

- Rebuild the known good uploaded replays weekly, as a pull request [`916b35c7f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/916b35c7fee06d759d5d322c11da3a4104f29852)
   &nbsp;
   >The list could only be rebuilt locally, but its baselines are recorded on Linux x64. replay-uploads-update.yml does it there, once a week on the default branch and on dispatch: six shards run every uploaded replay and upload the baselines of what passes, then a last job puts their changes into the base branch's list, pushes that to the branch replay-uploads-known-good, opens or updates its pull request and starts a CI run on it.  
   >
   >It is the only workflow that reads the uploads bucket, with a read-only key in new secrets (ZC_REPLAY_UPLOADS_READ_*). 
   >
- Report the failing uploaded replays when only one shard failed [`ef29ab669`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ef29ab6693b653d8f554b618a181323dcd433e98)
   &nbsp;
   >The report job found nothing to report ("0 failed") and built no compare report: a single artifact is downloaded straight into the folder, not into a directory of its own, and the results were only looked for in such directories. 
   >
- Don't fail the compare workflow when no test suite replay failed [`3743e4cea`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3743e4ceae41d713fc3c9c46358a3d477caa0b57)
   &nbsp;
   >It runs after every failed CI run, and failed too when that run had no test suite replay results: a build or unit test failure, or only uploaded replays failing, which the run's own report job covers. 
   >
- Keep what a refresh re-recorded when a second run passes after it [`829bd1424`](https://github.com/ZQuestClassic/ZQuestClassic/commit/829bd1424dbcbc997770187a73bd7bdd823e13eb)
   &nbsp;
   >After a refresh of uploaded replay baselines, both the CI run the refresh starts and the pull request's own run report on the same commit. The first kept the failures from before the refresh (and their compare report) in the comment, but the second only looked for them in the refresh's comment, so it replaced them with just "all pass". Now a passing run also keeps them from an earlier passing run's comment, and the comment says which commit re-recorded the baselines.  
   >
   >Seen on https://github.com/ZQuestClassic/ZQuestClassic/pull/1447 
   >
- Stop a repeat local replay-tests run from waiting for input [`73b0c4c86`](https://github.com/ZQuestClassic/ZQuestClassic/commit/73b0c4c864039b14dba74f5f11916f76843ced71)
   &nbsp;
   >Running tests/test_ci.py a second time hung on "Would you like to generate a compare report?". A local run of the replay-tests command has no run id, so it always used the same results folder, and the results left there by the last run made the replay test script stop and ask about them instead of running. A local run now clears that folder first. 
   >
