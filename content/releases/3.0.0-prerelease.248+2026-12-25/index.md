---
title: "3.0 Prerelease 248 2026-12-25"
description: ""
date: 2026-12-25T07:37:50Z
assets: 
  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.248%2B2026-12-25/3.0.0-prerelease.248%2B2026-12-25-linux-aarch64.tar.gz"
    name: "3.0.0-prerelease.248+2026-12-25-linux-aarch64.tar.gz"
    platform: linux-aarch64
    size: 34309246

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.248%2B2026-12-25/3.0.0-prerelease.248%2B2026-12-25-linux-x64.tar.gz"
    name: "3.0.0-prerelease.248+2026-12-25-linux-x64.tar.gz"
    platform: linux
    size: 35104996

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.248%2B2026-12-25/3.0.0-prerelease.248%2B2026-12-25-mac-universal.dmg"
    name: "3.0.0-prerelease.248+2026-12-25-mac-universal.dmg"
    platform: mac
    size: 41050632

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.248%2B2026-12-25/3.0.0-prerelease.248%2B2026-12-25-windows-arm64.zip"
    name: "3.0.0-prerelease.248+2026-12-25-windows-arm64.zip"
    platform: windows-arm64
    size: 37106553

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.248%2B2026-12-25/3.0.0-prerelease.248%2B2026-12-25-windows-x64.zip"
    name: "3.0.0-prerelease.248+2026-12-25-windows-x64.zip"
    platform: windows-x64
    size: 36626513

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.248%2B2026-12-25/3.0.0-prerelease.248%2B2026-12-25-windows-x86.zip"
    name: "3.0.0-prerelease.248+2026-12-25-windows-x86.zip"
    platform: windows-win32
    size: 34679152
prerelease: true
id: 497134708
tag_name: "3.0.0-prerelease.248+2026-12-25"
channel: '3'
tags:
  - releases
---

# Features

### Player

- Christmas title screen [`5833440c4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5833440c488fbb52fbe9684b0fa9f2bab49bbfc7)

# Bug Fixes

### Player

- Hero hops into walls next to water with 'Disable LA_HOPPING' [`428d24a78`](https://github.com/ZQuestClassic/ZQuestClassic/commit/428d24a788a3eb667565014f1ff249479a605d07)
   &nbsp;
   >With 'Disable LA_HOPPING' on and Flippers, the Hero could hop into, and through, a wall right after touching water next to it.  
   >
   >Regressed in 3.0.0-prerelease.244+2026-12-14 ([2e90257320](https://github.com/ZQuestClassic/ZQuestClassic/commit/2e90257320)). 
   >

### ZScript

- Old quests lose the last letter of strings that just fit [`96645b8e9`](https://github.com/ZQuestClassic/ZQuestClassic/commit/96645b8e9d405e7c38330491faa4e576df0f1d0e)
   &nbsp;
   >With the compat rule "Scripts truncate strings to fit too-small arrays", a string exactly as long as the array it was written to lost its last character.  
   >
   >Regressed in 3.0.0-prerelease.242+2026-12-07 ([5e80a9f515](https://github.com/ZQuestClassic/ZQuestClassic/commit/5e80a9f515)). 
   >
- ReadString notices end of file too late in old quests [`231d0f358`](https://github.com/ZQuestClassic/ZQuestClassic/commit/231d0f358932f38e992ff705a814e8eeab9bc5d6)
   &nbsp;
   >With the compat rule "Scripts truncate strings to fit too-small arrays", when file->ReadString filled the array with the last characters of a file, file->EOF was not set until the next read. So a script that reads until the end of the file got one extra empty string.  
   >
   >Regressed in 3.0.0-prerelease.242+2026-12-07 ([5e80a9f515](https://github.com/ZQuestClassic/ZQuestClassic/commit/5e80a9f515)). 
   >

# Tests

- Update the known good uploaded replays [`8faade8a2`](https://github.com/ZQuestClassic/ZQuestClassic/commit/8faade8a2aeebb63443b7e53519a6d69eed2b927)
   &nbsp;
   >Rebuilt from every uploaded replay, with the build of main.  
   >
   >Added, run by CI: 13 Added, skipped by CI: 30 Different length: 2 Re-recorded: 8 Runs a different part in CI: 9 
   >
