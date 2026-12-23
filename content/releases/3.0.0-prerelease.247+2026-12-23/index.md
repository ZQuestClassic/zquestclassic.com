---
title: "3.0 Prerelease 247 2026-12-23"
description: ""
date: 2026-12-23T08:47:08Z
assets: 
  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.247%2B2026-12-23/3.0.0-prerelease.247%2B2026-12-23-linux-aarch64.tar.gz"
    name: "3.0.0-prerelease.247+2026-12-23-linux-aarch64.tar.gz"
    platform: linux-aarch64
    size: 34303108

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.247%2B2026-12-23/3.0.0-prerelease.247%2B2026-12-23-linux-x64.tar.gz"
    name: "3.0.0-prerelease.247+2026-12-23-linux-x64.tar.gz"
    platform: linux
    size: 35100261

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.247%2B2026-12-23/3.0.0-prerelease.247%2B2026-12-23-mac-universal.dmg"
    name: "3.0.0-prerelease.247+2026-12-23-mac-universal.dmg"
    platform: mac
    size: 41046980

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.247%2B2026-12-23/3.0.0-prerelease.247%2B2026-12-23-windows-arm64.zip"
    name: "3.0.0-prerelease.247+2026-12-23-windows-arm64.zip"
    platform: windows-arm64
    size: 37098962

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.247%2B2026-12-23/3.0.0-prerelease.247%2B2026-12-23-windows-x64.zip"
    name: "3.0.0-prerelease.247+2026-12-23-windows-x64.zip"
    platform: windows-x64
    size: 36623067

  - url: "https://github.com/ZQuestClassic/ZQuestClassic/releases/download/3.0.0-prerelease.247%2B2026-12-23/3.0.0-prerelease.247%2B2026-12-23-windows-x86.zip"
    name: "3.0.0-prerelease.247+2026-12-23-windows-x86.zip"
    platform: windows-win32
    size: 34673810
prerelease: true
id: 495215104
tag_name: "3.0.0-prerelease.247+2026-12-23"
channel: '3'
tags:
  - releases
---

# Bug Fixes

### Player

- Step-> combo triggers on the ground in sideview did nothing [`440281985`](https://github.com/ZQuestClassic/ZQuestClassic/commit/440281985730716e4478ee2a3249e8e149a5ddf0) [Discord](https://discord.com/channels/876899628556091432/1580402096488972339)
   &nbsp;
   >In sideview the Hero stands on top of the ground, not inside it, so 'Step->' and 'Step-> (Sensitive)' combo triggers on solid combos, solid FFCs, sideview platforms and the tops of sideview ladders never activated. Standing on one now steps on it.  
   >
   >Bug introduced when 'Step->' combo triggers were added in 2.55-alpha-108 ([6c17fede25](https://github.com/ZQuestClassic/ZQuestClassic/commit/6c17fede25)). 
   >

### ZScript

- Unknown @extends class aborted debug builds of ZScript [`5a0745117`](https://github.com/ZQuestClassic/ZQuestClassic/commit/5a074511756ee35628cfb2174281068148762473)
   &nbsp;
   >A class whose @extends named a class that doesn't exist was left without a type, so emitting its metadata hit an assert in builds with assertions enabled.  
   >
   >Regressed in 3.0.0-prerelease.245+2026-12-16 ([4309ef6890](https://github.com/ZQuestClassic/ZQuestClassic/commit/4309ef6890)). 
   >

### Visual Studio Code Extension

- Highlight import, bitxor and newer ZScript types [`72edf4775`](https://github.com/ZQuestClassic/ZQuestClassic/commit/72edf4775c8902091242e875009298dec0ccee34)
   &nbsp;
   >The VS Code extension now highlights the `import` keyword, the `bitxor` operator, the `combotrigger`, `weapondata`, `websocket` and `item` types, and the `Viewport` and `Region` globals. Members named `ComboData` and `MusicTrack` are no longer highlighted as if they were global objects.  
   >
   >Bug introduced when keyword highlighting was added to the VS Code extension in 2.55-alpha-116 ([6ecf0775](https://github.com/ZQuestClassic/ZQuestClassic/commit/6ecf0775)). 
   >

# Documentation

- Show a file in a ZScript code block with :file: [`a5b736afb`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a5b736afbc1317132f5bbb9492a56a275322959a)
   &nbsp;
   >The page then shows the same code as the file in the repo, highlighted, without loading it from GitHub in an iframe. Formats other than HTML, which skip ZScript code blocks, get a plain code block instead. 
   >
- Shrink only GitHub source links, not every GitHub link [`16ebb1f5b`](https://github.com/ZQuestClassic/ZQuestClassic/commit/16ebb1f5b036e81318e7b6101918fea922edd523)
   &nbsp;
   >The small font meant for the "Source" links next to API entries also applied to every other link to GitHub, so a link to the repo's test scripts showed up smaller than the links around it.  
   >
   >Bug introduced when the docs site was added in 3.0.0-prerelease.78+2024-11-07 ([ce839d1e8d](https://github.com/ZQuestClassic/ZQuestClassic/commit/ce839d1e8d)). 
   >

### ZScript

- Add "Learn ZScript" pages for people new to ZScript [`17eaa1e20`](https://github.com/ZQuestClassic/ZQuestClassic/commit/17eaa1e20fee6286d3e94dc3371fd19cfbd5d4b9)
   &nbsp;
   >https://docs.zquestclassic.com/zscript/learn/  
   >
   >The ZScript docs describe the whole language, but gave little help to someone starting out. The new "Learn ZScript" pages start with a first script and how to keep scripts in files next to the quest, then walk through short, fully commented scripts, each with the steps to try it in a quest: an FFC that follows the Hero, a dash, a sword stab, an enemy that wanders and shoots, health bars drawn over enemies, a combo that heals the Hero, an item that gives rupees and a key when picked up, and a bounty paid for defeated enemies.  
   >
   >There are also two overview pages: "Coming from other languages" lists what works differently from C-like languages (scripts that run frame by frame, fixed-point numbers, static script members, engine pointers), and "Choosing a script type" says what each script type is for and where to attach it in the editor.  
   >
   >The "Working with script files" page replaces the old introduction page, and the ZScript examples page is removed. 
   >
- Add "Open in Playground" links to ZScript code [`d870a56f7`](https://github.com/ZQuestClassic/ZQuestClassic/commit/d870a56f7f2398c45c65cb85a404cae14dd63df6)
   &nbsp;
   >The Learn ZScript examples now have an "Open in Playground" link that opens the code in the web ZScript playground, ready to compile and edit. 
   >
- Highlight keywords, types and calls that ZScript code missed [`73d0756fb`](https://github.com/ZQuestClassic/ZQuestClassic/commit/73d0756fb9c9f4824fcff2ea444735529a6e6ef7)
   &nbsp;
   >Code on the docs site now highlights the `nonstatic`, `bitnot_eq` and `bitnot_equal` keywords, every type and global object the engine declares (such as `ItemType`, `weapondata` and `Viewport`), and function calls. `true` and `false` are highlighted as literals, and a comment at the end of an `#include` line is highlighted as a comment. Code after a class's destructor is highlighted again. 
   >
- Use calmer colors for ZScript code [`0173efe1a`](https://github.com/ZQuestClassic/ZQuestClassic/commit/0173efe1a9939307ef3f530ce4f636d9096facc0)
   &nbsp;
   >The colors for ZScript code on the docs site are now based on GitHub's, in both the dark and light themes. Light theme types and numbers no longer share a color, names of functions and scripts are colored, and comments are no longer bold. 
   >
- Indent ZScript code 4 spaces per tab instead of 8 [`ce885a1f7`](https://github.com/ZQuestClassic/ZQuestClassic/commit/ce885a1f7a4877e1f5ea1f60d51f0b42fdabd62c)
- Package ZScript highlighting for other websites [`68c6325a4`](https://github.com/ZQuestClassic/ZQuestClassic/commit/68c6325a4e1a269930778e677f7ed185ce70add3)
   &nbsp;
   >scripts/build_zscript_highlight.py makes a folder with the docs site's ZScript highlighting for other websites, such as the "View Script" popup on PureZC: the highlight.js grammar with the engine's type names built in, a stylesheet, a demo page and a README.  
   >
   >The grammar moves from zscript.js to zscript_grammar.js, which only defines it. zscript.js now registers it for the docs site, with the <error> / <warn> markers that only the docs use. The code that finds the type names moves to zscript_symbols.py so the build script can use it without Sphinx. 
   >
- Highlight comments between a function's header and body [`e612f8048`](https://github.com/ZQuestClassic/ZQuestClassic/commit/e612f804883e64425b1301c11a96a95c2b5db68e)
   &nbsp;
   >In ZScript code on the docs site, comments between a function's ')' and its '{', or between a class's name and its '{', were highlighted as code.  
   >
   >Bug introduced when ZScript highlighting was added to the docs site in 3.0.0-prerelease.87+2025-02-01 ([e1cfeefd](https://github.com/ZQuestClassic/ZQuestClassic/commit/e1cfeefd)). 
   >
- Simplify the ZScript highlighting code [`87e8c5a81`](https://github.com/ZQuestClassic/ZQuestClassic/commit/87e8c5a810c33501bc87caf05e435ad282a8334b)
   &nbsp;
   >* The docs colors are CSS variables, set once per theme, which
   >  main.css uses too, instead of every rule repeated for the light
   >  theme.
   >* The <error> and <warn> markers are built by one function from the
   >  same list of modes the rest of the code uses.
   >* 'void run(...)' is handled by the rule for any function declaration.
   >* Removes unused values and CSS selectors that never applied.
   >
   >
   >&nbsp;
   >
   >Highlighting a ZScript code block on the docs site, or a file from the PureZC script database, gives the same result as before. 
   >
- Add a copy button to ZScript code blocks [`cf5a33cdd`](https://github.com/ZQuestClassic/ZQuestClassic/commit/cf5a33cdd6cb34c970c79a03a2836b8aab314548)
   &nbsp;
   >Move the mouse over a block of ZScript code in the docs to show a button that copies the code. On a touch screen the button always shows. 
   >

# Tests

- Update the known good uploaded replays [`59d92fc32`](https://github.com/ZQuestClassic/ZQuestClassic/commit/59d92fc3283a98a59bb70f15d07ae0490d9469d4)
   &nbsp;
   >Rebuilt from every uploaded replay, with the build of main.  
   >
   >Added, run by CI: 17 Added, skipped by CI: 44 Different length: 6 Runs a different part in CI: 6 
   >
- 3 more fixes that 2.55 replays recorded later played back without [`59c956f63`](https://github.com/ZQuestClassic/ZQuestClassic/commit/59c956f63f45009a146abaacc2c042217ce502e7)
   &nbsp;
   >Replays recorded in 2.55.15 or later brought back three bugs that release had already fixed: Newer Player Movement acting differently on its own, solid FFCs stopping their push of the player too soon, and the sideview drowning softlock.  
   >
   >Regressed in 3.0.0-prerelease.191+2026-05-23 ([da97aa2992](https://github.com/ZQuestClassic/ZQuestClassic/commit/da97aa2992)). 
   >
- Re-record a 2.55.17 replay's baseline from its original upload [`a83b8d610`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a83b8d61080f583664d2b6520aac832f6101cbfb)
   &nbsp;
   >The baseline of Link's Rise 2 DX upload c765698d was re-recorded on main while the Newer Player Movement fix was off for 2.55 replays, so it put an RNG step at frame 19633 where the original upload has it at 19632. With that fix on again for replays recorded in 2.55.15 or later, the original plays through but the old baseline cannot be updated (a screen load moves), so it is rebuilt from the original. 
   >
- Refresh 2 uploaded replay baselines [`f171e5031`](https://github.com/ZQuestClassic/ZQuestClassic/commit/f171e5031539fb45170cf8c5aead32ea8d26f0a8)
   &nbsp;
   >Re-recorded with this branch's build.  
   >
   >CB5CD601DEC15954220912A2DB3A88F1/5ce799f2-b510-4822-8c95-d3956d290fa2.zplay CB5CD601DEC15954220912A2DB3A88F1/c1ff85ca-a5d8-4206-9848-88434c51299c.zplay 
   >
- Print all of a crash backtrace in replay failures [`b058e4f1d`](https://github.com/ZQuestClassic/ZQuestClassic/commit/b058e4f1d259be7ecd023dae4edd826c7e839c60)
   &nbsp;
   >Now that a crash backtrace lists every thread, only showing the end of stderr cut off the thread that crashed. 
   >
- Replays that share a file name wrote to the same results folder [`68245e4b3`](https://github.com/ZQuestClassic/ZQuestClassic/commit/68245e4b380d70e035627c692d6d94e6c04896a3)
   &nbsp;
   >Each replay's results went in a folder named after its file name, so two replays with the same name in different folders (ex: 2.55 has both keys_modify.zplay and playground/keys_modify.zplay) ran at the same time in one folder. The second couldn't clear the first's allegro.log, which ended the whole test run. The folder now follows the replay's path under tests/replays (ex: 0/playground/keys_modify). 
   >
- An error before a replay started ended the whole test run [`a033bd0c5`](https://github.com/ZQuestClassic/ZQuestClassic/commit/a033bd0c57ef6b19b875d35e9699ebd262bebd11)
   &nbsp;
   >When clearing a replay's old results failed (ex: a file still in use), the error handler called a function that hadn't been defined yet. That raised a second error, which ended the whole run instead of failing just that replay. 
   >

# CI

- Tweak weekly replay upload PR description [`4dbeebb21`](https://github.com/ZQuestClassic/ZQuestClassic/commit/4dbeebb215059569bb18f1d655ba906534cef1e5)
- Print a backtrace when a C runtime function rejects an argument [`123ae581e`](https://github.com/ZQuestClassic/ZQuestClassic/commit/123ae581ec4a00bff0b02bca0d962ad4ec2ee6a5)
   &nbsp;
   >The Windows CI crash backtraces missed crashes from a C runtime function given a bad argument (ex: a closed FILE*, or a buffer too small for strcpy_s). Those end the process with a fail fast (0xC0000409), which skips the unhandled exception filter and SIGABRT, so CI only reported "process crashed with a stack buffer overrun or fail fast". They now print a backtrace too, and then still end the process as before.  
   >
   >A stack buffer overrun caught by /GS still prints nothing: it ends the process without running any handler. 
   >
- Print every thread's stack when a program crashes on Windows CI [`c9541c634`](https://github.com/ZQuestClassic/ZQuestClassic/commit/c9541c6349a250d1aabceb1ceed708c40ab42ef3)
   &nbsp;
   >A crash in one thread is often caused by another (ex: the main thread freeing something a worker is still using), so the crash backtrace now also shows where every other thread was. 
   >
- Say which address a crash on Windows CI couldn't access [`9398d134c`](https://github.com/ZQuestClassic/ZQuestClassic/commit/9398d134c7a0b7ac1b1cd4d2727ba7d5449b3579)
