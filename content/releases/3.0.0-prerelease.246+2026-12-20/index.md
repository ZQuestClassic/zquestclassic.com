---
title: "3.0 Prerelease 246 2026-12-20"
description: ""
date: 2026-12-20T08:27:03Z
assets: 
  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.246%2B2026-12-20/3.0.0-prerelease.246%2B2026-12-20-linux-aarch64.tar.gz"
    name: "3.0.0-prerelease.246+2026-12-20-linux-aarch64.tar.gz"
    platform: linux-aarch64
    size: 34300720

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.246%2B2026-12-20/3.0.0-prerelease.246%2B2026-12-20-linux-x64.tar.gz"
    name: "3.0.0-prerelease.246+2026-12-20-linux-x64.tar.gz"
    platform: linux
    size: 35099712

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.246%2B2026-12-20/3.0.0-prerelease.246%2B2026-12-20-mac-universal.dmg"
    name: "3.0.0-prerelease.246+2026-12-20-mac-universal.dmg"
    platform: mac
    size: 41047552

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.246%2B2026-12-20/3.0.0-prerelease.246%2B2026-12-20-windows-arm64.zip"
    name: "3.0.0-prerelease.246+2026-12-20-windows-arm64.zip"
    platform: windows-arm64
    size: 37093564

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.246%2B2026-12-20/3.0.0-prerelease.246%2B2026-12-20-windows-x64.zip"
    name: "3.0.0-prerelease.246+2026-12-20-windows-x64.zip"
    platform: windows-x64
    size: 36617253

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.246%2B2026-12-20/3.0.0-prerelease.246%2B2026-12-20-windows-x86.zip"
    name: "3.0.0-prerelease.246+2026-12-20-windows-x86.zip"
    platform: windows-win32
    size: 34668239
prerelease: true
id: 489860604
tag_name: "3.0.0-prerelease.246+2026-12-20"
channel: '3'
tags:
  - releases
---

# Bug Fixes

- Update game-music-emu to 0.6.6 [`be2ea4a47`](https://github.com/ZQuestClassic/ZQuestClassic/commit/be2ea4a47a57ccc12ab836a2da362c558a729b90)
   &nbsp;
   >This release of the library fixes memory errors that a corrupt music file could cause, including:  
   >
   >* VGM: a tiny PSG clock in the header wrote past a sound buffer
   >  (CVE-2026-151647).
   >* AY: a file that writes to the sound chip's data port before
   >  selecting a register wrote outside of the chip's registers
   >  (CVE-2026-151648). An AY file with the extension of a supported
   >  format gets played as AY.
   >* GBS, GYM and HES files that read or wrote outside of the emulated
   >  memory.
   >
- Prevent out-of-bounds read after a failed seek in OGG music [`8ee8bd2f6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8ee8bd2f685e0ddb6c04cbf87a51855da20074fa)
   &nbsp;
   >A corrupt OGG file could make a seek fail, and asking for the playback position after that read outside of the file's stream info (CVE-2026-137078).  
   >
   >Bug introduced when getting and setting the position of OGG music was added in 2.55-Alpha-21 ([20e7b40cca](https://github.com/ZQuestClassic/ZQuestClassic/commit/20e7b40cca)). 
   >
- Ignore a VGM file's writes to a second PSG chip it doesn't enable [`c14d19219`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c14d19219507d8480d8763c67beae34f4620d991)
   &nbsp;
   >Found by fuzzing. The second chip has no output unless the VGM header enables it, so it is silent either way, but its time was never moved on at the end of a frame. Later writes to it then went back in time, which fails an assert in builds that have them on. 
   >
- Prevent hang playing a VGM file whose loop has no delay in it [`d4861e776`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d4861e776632478ddc5fd6151aef654014982090)
   &nbsp;
   >Playing such a file went around the loop forever without moving the music on, which froze the game. Now it ends the song instead.  
   >
   >Bug present since at least 2.53 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1), the initial commit). 
   >
- Prevent hang playing an NSF file whose code runs into unmapped memory [`283f9974c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/283f9974c6d31ea3695ba028387388de2bb90df2)
   &nbsp;
   >Such a file could take minutes to play a fraction of a second, which froze the game. Real NSF files play the same as before.  
   >
   >Bug present since at least 2.53 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1), the initial commit). 
   >
- Keep a GBS file's sound chip writes in order when its stack is there [`8bf984606`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8bf9846060f89d65eb92be81a9e79174a6de289d)
   &nbsp;
   >A GBS file whose stack is in the sound chip's registers wrote to the chip, when the music called its play routine, at an earlier time than its last write. Release builds ignore such a write, but it failed an assert in builds that have them. 
   >
- Keep the return address a GBS file pushes near $FFFF in range [`e37286eb3`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e37286eb3e5c0cf934c28a458c2a1a387ea3e4f0)
   &nbsp;
   >A call near the top of memory pushed a return address past $FFFF. When the stack was in the sound chip's registers, a value too big for one went to the chip. Release builds cut it to a byte, but it failed an assert in builds that have them. 
   >

### Player

- -extract-ZASM drops most scripts' files [`276da090a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/276da090ad30a013f4bdbf0974a6041dde1d06bf)
   &nbsp;
   >Scripts are written in parallel, and each one creates the same output folder. When two threads raced to create it, one would give up partway and then fail to open its file, so only some scripts (often just the last) were written, while the log still claimed all of them were. Regressed in 3.0.0-prerelease.32+2024-01-24 ([9ae7f4e860](https://github.com/ZQuestClassic/ZQuestClassic/commit/9ae7f4e860)). 
   >
- Player stuck swimming down out of the bottom of sideview water [`8299398e5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8299398e55ebbebc4a849963d465463058aba8cf) [Discord](https://discord.com/channels/876899628556091432/1583916367466205355)
   &nbsp;
   >In sideview with sideview swimming, swimming down to the bottom edge of water with air under it got the player stuck there, unable to drop out or swim back up. "Nostalrul Plus" hardlocked on this in its last level.  
   >
   >Regressed in 3.0.0-prerelease.218+2026-09-07 ([4985ce2fbf](https://github.com/ZQuestClassic/ZQuestClassic/commit/4985ce2fbf)). 
   >
- Keep the old save when the end of a save file fails to write [`8898b0f0e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8898b0f0eaec17e6ec2944153b66787642960e6c) [Discord](https://discord.com/channels/876899628556091432/1583918581593411594)
   &nbsp;
   >If the disk refused the last part of a save file (for example, because it was full), the game didn't notice. It moved the old save to the backup folder and put the cut-short file in its place, so the next time the player tried to load it, it failed. Now saving reports an error and leaves the old save as it was.  
   >
   >Bug present since at least 2.53 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1), the initial commit). 
   >
- Say why the disk refused to write a save [`08df5bc5e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/08df5bc5ef869956c12c7687c144d74a272dc674) [Discord](https://discord.com/channels/876899628556091432/1583918581593411594)
   &nbsp;
   >When saving failed because the disk refused the write, the error only gave a code (for example "code: 53"). It now also says why, such as "No space left on device", and the error is written to allegro.log.  
   >
   >The error for a save that couldn't be moved into place showed "%s" instead of the reason.  
   >
   >Regressed in 3.0.0-prerelease.73+2024-10-11 ([dc46c0c41b](https://github.com/ZQuestClassic/ZQuestClassic/commit/dc46c0c41b)). 
   >
- Keep only the 10 newest backups of each save file [`c2cbf9373`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c2cbf9373aea85d3a48815432e84010706e89cf5) [Discord](https://discord.com/channels/876899628556091432/1583918581593411594)
   &nbsp;
   >Every save moved the previous save file into the backup folder, and nothing ever deleted those backups. Although save files are small, this could add up over time.  
   >
   >Now only the newest 10 backups of each save file are kept, and older ones are deleted after the new save is written. This limit can be changed with "Save Backups" in the ZC Player tab of the launcher. 
   >

### ZScript

- Make npcdata::SizeFlags int bitflags, not a bool [`2ae409eaf`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2ae409eafd2c80c5620cc6a3e2a6fb255e5488ce) [Discord](https://discord.com/channels/876899628556091432/1583124248304685318)
   &nbsp;
   >npcdata::SizeFlags was declared as a bool, so scripts could not read the size override flags as SizeOverrideBitflags, and any value written to it became just SZFLAG_TILEWIDTH. It is now an int, like itemdata::SizeFlags and weapondata::SizeFlags.  
   >
   >Bug introduced when npcdata::SizeFlags was added in 3.0.0-prerelease.87+2025-02-01 ([45b9f17949](https://github.com/ZQuestClassic/ZQuestClassic/commit/45b9f17949)). 
   >
- Prevent crash in `bitmap->CountColor` with negative coordinates [`83c191752`](https://github.com/ZQuestClassic/ZQuestClassic/commit/83c191752132915f1e2db64671e66ed5861a2652)
   &nbsp;
   >A mask placed partly off the top of the bitmap read outside it, which could crash, and one partly off the left counted pixels from the end of the row above. Now the part of the mask that is off the bitmap isn't counted.  
   >
   >Bug introduced when bitmap->CountColor was added in 2.55-alpha-110 ([904df59a6b](https://github.com/ZQuestClassic/ZQuestClassic/commit/904df59a6b)). 
   >
- Keep draws to bitmaps that were queued on a warp's frame [`965367141`](https://github.com/ZQuestClassic/ZQuestClassic/commit/965367141bbc709e05f56681cfc16f9678bf3871)
   &nbsp;
   >A warp threw away every draw command scripts had queued that frame, including the ones that draw to a bitmap. Those draws were simply lost, so a bitmap drawn once on that frame stayed blank. This was easy to hit with a timed warp of 1 frame, since the warp happens on the first frame the player is on the screen. Draws to the screen are still thrown away unless "Scripts Draw During Warps" is on.  
   >
   >Bug present since at least 2.53 ([429df347a1](https://github.com/ZQuestClassic/ZQuestClassic/commit/429df347a1), the initial commit). 
   >

### Web

- Find external music for quests with the .qst in a subfolder [`e622889fd`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e622889fdd1e97a1ea1140c47a9368b4d9b3aaaf)
   &nbsp;
   >Quests whose download has the .qst inside a folder, such as Legend of Link: The New Legacy, played without their external music in the web version. 
   >

# Documentation

- Mention Python and uv in the build prerequisites [`2bde295c2`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2bde295c2c9bbbe7064780aa3a29b920e860785a)
- Run the Python scripts and tests with uv run [`70c3512b4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/70c3512b4e7e5ee7b2f3674d97352d8f79725477)
   &nbsp;
   >`uv run` brings .venv in line with uv.lock before running anything, so the commands in the docs, skills, script comments and printed hints now use it. CI, CMake, the git hooks and the server scripts still run `python` directly, as does the 2.55 cherry-pick skill, since that branch has no uv project. 
   >
- Drop the leftover pip setup steps for Linux Mint and the vscode tests [`352201b67`](https://github.com/ZQuestClassic/ZQuestClassic/commit/352201b67226429b7aa8e54675e50566da2cae81)

### ZScript

- Link a symbol's name to its anchor instead of a 🔗 [`c7e8a0bca`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c7e8a0bcaad26be58d4f04218479d1eef645d9ed)
   &nbsp;
   >The bold name of each variable, function, enum and enum member now links to its own anchor, replacing the 🔗 link that followed it. 
   >
- npcdata::SizeFlags is also in 2.55.20 [`afd60a5f7`](https://github.com/ZQuestClassic/ZQuestClassic/commit/afd60a5f778c2fd7e58cca30500a0ecfbf6c66cb)
   &nbsp;
   >2.55.20 replaces its npcdata->SizeFlag[], which no script could use,
   >with SizeFlags.
   >

# Build

- Manage the Python packages with uv [`82ddb2169`](https://github.com/ZQuestClassic/ZQuestClassic/commit/82ddb216994500f9f23ddf4ffb4052965b079d12)
   &nbsp;
   >The packages the scripts, tests, docs and api server use are now listed in pyproject.toml, in a group for each, and locked for every platform in uv.lock, replacing requirements.txt. `uv sync` installs them all into .venv, which CMake now prefers when it finds Python.  
   >
   >The locked versions are the ones requirements.txt pinned, without the two that nothing needed (bs4, pytz); tzdata is now only installed on Windows, the one platform without a time zone database. CI installs the lock into the setup-python interpreter as before; the api server and the docs update cron install only their own group into their existing virtual environments, installing uv first if the machine lacks it. Dependabot reads uv.lock instead. 
   >
- Apply a changed dependency patch without a clean build [`6a4ac53a4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6a4ac53a494c3c3d36e5fc8bb75963281d75c262)
   &nbsp;
   >The patches to game-music-emu, SDL and stduuid are applied when configuring, but a change to one of them alone didn't make a build configure again. So after pulling a commit that changed a patch, the build kept the sources the old patch made, until something else made it configure. 
   >

### Web

- Compile less code on the first frame of play [`934a8b4d6`](https://github.com/ZQuestClassic/ZQuestClassic/commit/934a8b4d6477e1df11495d56c16268f872a840f9)
   &nbsp;
   >The web version stuttered for a moment when play began, while the browser compiled the code for it. That code is now kept in smaller pieces, and the browser only compiles the pieces that run. 
   >

# Refactors

- Include Allegro from drawing.h, which uses its types [`d1ea2d3ee`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d1ea2d3eec2c46b75ad2f49378502360b5892af9)
   &nbsp;
   >It relied on each file that includes it having included Allegro first. 
   >

### Player

- Name the replay checks for 26 more fixes [`aa1a3cb8d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/aa1a3cb8d7b06f30652cf6f877aac42902ed40c6)

### ZScript

- Route script commands to their type with a table [`49943b9ee`](https://github.com/ZQuestClassic/ZQuestClassic/commit/49943b9ee34b0823a93660e98cc0954465e746a8)
   &nbsp;
   >Commands that run_script_int doesn't handle itself were tried against each type's run_command function in turn. A table built from a list of each type's commands now picks the one function to call, like register_routing_table does for registers. A new test checks the list against the commands each run_command function handles.  
   >
   >On the web, the browser now only compiles the run_command functions of the types a quest uses, rather than every one ahead of the right one in the chain. 
   >
- Move npc script commands to types/npc.cpp [`6955f036e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6955f036e65872fd1bd5c379f179194d2bfe4bd6)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move combotrigger script commands to types/combotrigger.cpp [`8b6bf3d91`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8b6bf3d911cd5b3827952cd1c51352c55f43ffdf)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move itemsprite script commands to types/itemsprite.cpp [`624b8f601`](https://github.com/ZQuestClassic/ZQuestClassic/commit/624b8f601384e8e06a3890712abc9b9aae7abca2)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Remove unused weapon sprite lookups from script helpers [`5f84fea8c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5f84fea8c622550663df1912ee77114b18614ee4)
   &nbsp;
   >LwpnH and EwpnH each had a getDefWeaponSprite that nothing calls; FFScript::getDefWeaponSprite is the one in use. 
   >
- Move the lweapon and eweapon script helpers to their types [`bfedff5f8`](https://github.com/ZQuestClassic/ZQuestClassic/commit/bfedff5f84fa6e5221331279509d08e4c43c8c32)
   &nbsp;
   >LwpnH and EwpnH now live in types/lweapon and types/eweapon, as ItemH and GuyH already do for items and npcs. 
   >
- Move lweapon script commands to types/lweapon.cpp [`df2bd035b`](https://github.com/ZQuestClassic/ZQuestClassic/commit/df2bd035b601855a0bec352ec3e26b4499682686)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move eweapon script commands to types/eweapon.cpp [`b7dc4ea35`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b7dc4ea35c5065d20ba56d84e75e5bf888f79a79)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move combodata script commands to types/combodata.cpp [`6fa27bfc2`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6fa27bfc2a0e5c65e644e81e3b2bf544d20eae20)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move bottledata script commands to types/bottledata.cpp [`047ecfafe`](https://github.com/ZQuestClassic/ZQuestClassic/commit/047ecfafec005c6077875e68693e20c0d81d86e7)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move bottleshopdata script commands to types/bottleshopdata.cpp [`cf4474032`](https://github.com/ZQuestClassic/ZQuestClassic/commit/cf44740324df4ae0448c0ac3f4a1f8656ff4bf74)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move portal script commands to types/portal.cpp [`3a6c8e1d8`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3a6c8e1d823e9d6043dae21afeabdec96034d975)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move savedportal script commands to types/savedportal.cpp [`2a2966f50`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2a2966f50013b6af26574dacf0c722d87576e106)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move mapdata script commands to types/mapdata.cpp [`f7d30d41f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f7d30d41f84c220a595d38cd8e8da472ee3ecf83)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move messagedata script commands to types/messagedata.cpp [`feeed8096`](https://github.com/ZQuestClassic/ZQuestClassic/commit/feeed8096be5cf106941108b77544c0bac7e54e4)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move ffc script commands to types/ffc.cpp [`66172f20e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/66172f20ecd7ee12e5480c509115bbd2cde0b18e)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move genericdata script commands to types/genericdata.cpp [`7452fc32c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7452fc32c17f8e76fdaf9e57fa94141cb34a7baa)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move dmapdata script commands to types/dmapdata.cpp [`1cd5bf376`](https://github.com/ZQuestClassic/ZQuestClassic/commit/1cd5bf3768403bc15dcae6130f1dba0a463babd3)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move itemdata script commands to types/itemdata.cpp [`761c86703`](https://github.com/ZQuestClassic/ZQuestClassic/commit/761c8670302e534f1425dbf1c5803f688c5b4b11)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move subscreendata script commands to types/subscreendata.cpp [`67bccba4d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/67bccba4dc1f2f0a6d370e2d6aa7cfbb0e971526)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move subscreenpage script commands to types/subscreenpage.cpp [`adac344bd`](https://github.com/ZQuestClassic/ZQuestClassic/commit/adac344bd22412898938e7ef368f335dc2d84448)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move subscreenwidget script commands to types/subscreenwidget.cpp [`f76e82574`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f76e82574645c08abe8df49543776f1c366dd332)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move randgen script commands to types/randgen.cpp [`72c01fd1f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/72c01fd1f16dc5a12a848d41466ccdfdfe5604aa)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move sprite script commands to types/sprite.cpp [`2175bbc2f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/2175bbc2f2b7a5d293dcb14bff6251b990882d71)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move stack script commands to types/stack.cpp [`f273b5db1`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f273b5db184b741a1d377b7665d3b90ca13c9e12)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move paldata script commands to types/paldata.cpp [`dc6771318`](https://github.com/ZQuestClassic/ZQuestClassic/commit/dc6771318b6aeaa5db0dee9aa4aaeb91c88a031a)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move text script commands to types/text.cpp [`99b5aec59`](https://github.com/ZQuestClassic/ZQuestClassic/commit/99b5aec59d71ee2d88ef19fe34812cab60664834)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move module script commands to types/module.cpp [`9a54f47c4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9a54f47c4ddce2c616a893af07239a3d179d4dc4)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move file script commands to types/file.cpp [`73b16fce3`](https://github.com/ZQuestClassic/ZQuestClassic/commit/73b16fce347b07f54dede048bff1d42dad7002d4)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move graphics script commands to types/graphics.cpp [`622db6663`](https://github.com/ZQuestClassic/ZQuestClassic/commit/622db6663c6960919b0c522d687cc3d506b74dcc)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move bitmap script commands to types/bitmap.cpp [`0d10bd249`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0d10bd249b0952e1455fd9e7fe636ea9ca390846)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move audio script commands to types/audio.cpp [`ce8d0cb8c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ce8d0cb8ca747e9d717154c22fe5563325fd8496)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move global script commands to types/global.cpp [`3e37a9b5d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3e37a9b5d86cfc076535a34689e9f90fde6b44b9)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move hero script commands to types/hero.cpp [`7f0ee3f3c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7f0ee3f3cab7eff666fd257bdf09aab749708e15)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move game script commands to types/game.cpp [`7b0fc4d66`](https://github.com/ZQuestClassic/ZQuestClassic/commit/7b0fc4d663ba6a511a3ce6109c6fa09922dd4b6c)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >
- Move screendata script commands to types/screendata.cpp [`0f87a423f`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0f87a423f6bfeed5a1a860dc85620a531485849e)
   &nbsp;
   >These ran in the script interpreter's main loop. They now run from the type's own file, like the other commands of each type do. 
   >

# Tests

- Run all the Python tests with pytest [`e479fd994`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e479fd994b947a6ee23c32adaf3eea934fde8fd1)
   &nbsp;
   >`uv run pytest` now runs every Python test, the unittest ones included, here and in CI, which ran them in two passes. Snapshot tests take `--update` as a pytest option; a test file run directly still takes it too. 
   >
- Check that the engine handles every register scripts use [`3fcca6367`](https://github.com/ZQuestClassic/ZQuestClassic/commit/3fcca636739e88523799f9e48a66871cf64425fe)
   &nbsp;
   >A register a binding reads or writes is handled by the get/set function of the subsystem it is routed to. If that function has no case for it, the script hits NOTREACHED, or does nothing at all, as npcdata->SetSizeFlag(), SetDefense() and SetAttribute() did on 2.55. This test reads the bindings and the subsystems' sources, so it needs no build. 
   >
- Fuzz around the clock on a spare machine, filing new crashes [`6fa3144ed`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6fa3144edf84933724d9e12c077c5a30c7ee3ac8)
   &nbsp;
   >scripts/fuzzing/run_forever.sh runs rounds of pulling, rebuilding and fuzzing every target. After each round, report_issues.py groups the new crashes and opens an issue (labelled fuzz) for each one not seen before, in the private ZQuestClassic/fuzzing repo, as each issue has an input that crashes the game. Issues are matched by a signature of the crash's kind and top stack frames without line numbers: an open one is left alone, one closed as completed is reopened, and one closed any other way stays closed.  
   >
   >When the build fails, it downloads the dependencies again and retries once, as game-music-emu is patched after it is downloaded, which stops CMake from moving it to a new version.  
   >
   >triage.py's grouping is now a module report_issues.py uses, and it recognizes glibc's assert messages and libFuzzer's "deadly signal". 
   >
- Stop the ZASM fuzzer from reporting a crash at every exit [`6e2333449`](https://github.com/ZQuestClassic/ZQuestClassic/commit/6e23334495c9465fb9c30b535ad1bbe7f3e247fe)
   &nbsp;
   >When libFuzzer finished, its exit() destroyed the mirror portal after the script engine, and the portal's destructor then released script objects that were gone. Every ZASM fuzzing job ended with that use-after-free, so each round filed an empty input as a crash. Mark the app as exiting first, as quitting the game does. 
   >
- Fuzz music beside the other targets in the always-on fuzzer [`458cc8869`](https://github.com/ZQuestClassic/ZQuestClassic/commit/458cc8869fca140e412b1e59bd5fecd239d07ac1)
   &nbsp;
   >Before it fuzzes, libFuzzer runs the whole corpus again in one process. The music corpus is slow to play, so that took about 27 minutes, with the other cores idle. That is longer than music's share of a short round, so it fuzzed almost nothing new. It now fuzzes on two cores for the whole round while the other targets take turns on the rest.  
   >
   >Each target's share of a round, and which targets fuzz beside the rest for the whole round (and on how many cores), are settings, and docs/fuzzing.md lists them all. It also runs half as many processes by default, one for each core rather than each hyper-thread, for a machine that runs it all the time. 
   >
- Stop the fuzzer writing zplayer's log [`fba410d4e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/fba410d4ecf60d2ef275219db0e0e9b81f0d5781)
   &nbsp;
   >Every fuzzing process wrote each line of the log to the same file, so loading a quest with many strings that log warnings took 26 seconds rather than 2, and some timed out. The log also grew without limit. 
   >
- Let the always-on fuzzer keep its crashes without GitHub [`4e7a95596`](https://github.com/ZQuestClassic/ZQuestClassic/commit/4e7a95596ed1823ea07500295000f97afe6891ae)
   &nbsp;
   >With ISSUES=0, it opens no issues. Each new crash's details and input are kept in a folder of their own on the machine instead, and listed in its log. 
   >

# CI

- Install every job's Python packages with uv [`69fcbdca5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/69fcbdca5de3f0a8773904a5832858f9547192ea)
   &nbsp;
   >The workflows that still used pip now share one setup step with those that already used uv. It installs uv with its own action rather than with pip, and no longer keeps setup-python's pip cache, which uv never filled. 
   >
- Take every job's Python version from .python-version [`ea301a177`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ea301a177995260b84580d23ea165bb68d1d29a0)
   &nbsp;
   >The release job pinned 3.12.8 on its own. The advisories job, which only uses the standard library, now runs the runner's own Python. 
   >
- Run CI's Python from a uv-managed .venv [`918283d71`](https://github.com/ZQuestClassic/ZQuestClassic/commit/918283d71825acb214b210c1800ca251cf539d67)
   &nbsp;
   >CI now installs the Python in .python-version with uv and syncs uv.lock into .venv, as `uv sync` does locally, instead of installing the packages into the interpreter setup-python provides. 
   >
- Run native arm64 Python in the Windows arm64 jobs [`bd3be71f0`](https://github.com/ZQuestClassic/ZQuestClassic/commit/bd3be71f03182ae117d7a08c52cd093fc459e154)
   &nbsp;
   >The packages that had no Windows arm64 builds are now covered: pyyaml has them since 6.0.5, and windows-curses, which never has, is skipped there (the replay runner works without it). 
   >
- Say more about what the weekly uploaded replays update changes [`02f838fbb`](https://github.com/ZQuestClassic/ZQuestClassic/commit/02f838fbbb1784042ef0e89f10d840e4c4e6ead9)
   &nbsp;
   >The pull request of the weekly update of the known good uploaded replays now:  
   >
   >- warns about replays that stopped passing only when there are some,
   >  and lists them first
   >- splits the added replays into those CI runs and those it skips
   >- lists replays whose only change is how much of them CI runs, which
   >  were left out before
   >- gives each replay its frames and how much of it CI runs, before and
   >  after, and each section how many frames CI runs of it
   >- gives the frames and replays CI ran before, next to what it runs now
   >
- List the weekly uploaded replays update by quest name [`0b92e88a4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0b92e88a46e1dd197b5c74177e08edc35607d49a)
   &nbsp;
   >Each section of the pull request lists its replays under a line with their quest's name and hash, in order of name, so a quest's replays (and its releases) are listed together. 
   >
