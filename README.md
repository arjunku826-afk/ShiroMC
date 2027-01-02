<div align="center">

<img src="docs/logo.png" alt="ShiroMC fox logo" width="120">

# ShiroMC

**Clean. Smooth. Client.**
A Minecraft Bedrock client for Android phones and tablets: instances, loaders, HUD modules, a glass mod menu, skins, servers, packs and themes, in one launcher.

![Platform](https://img.shields.io/badge/platform-Android%2010%2B-7FD4FF?style=flat-square)
![Edition](https://img.shields.io/badge/edition-Bedrock-7FD4FF?style=flat-square)
![Version](https://img.shields.io/badge/version-1.1.144-7FD4FF?style=flat-square)
![Release](https://img.shields.io/badge/release-1%20January%202027-F4F7FB?style=flat-square)

[Website](https://arjunku826-afk.github.io/ShiroMC) ·
[Discord](https://discord.gg/UuWZbeqbTj) ·
[Changelog](#whats-new)

<img src="docs/banner.jpg" alt="ShiroMC banner" width="100%">

</div>

> **Releasing on 1 January 2027.** Until then, ShiroMC is in testing. You can build it yourself from this repository (see [Build from source](#build-from-source)).

---

## Contents ShiroMC

1. [What is ShiroMC](#what-is-shiromc)
2. [What's new](#whats-new)
3. [Full feature overview](#full-feature-overview)
4. [Modules](#modules)
5. [Install and first run](#install-and-first-run)
6. [Settings and Diagnostics](#settings-and-diagnostics)
7. [Experimental features](#experimental-features)
8. [Troubleshooting and logs](#troubleshooting-and-logs)
9. [Build from source](#build-from-source)
10. [Project layout](#project-layout)
11. [Roadmap](#roadmap)
12. [Team and credits](#team-and-credits)
13. [Legal](#legal)

---

## What is ShiroMC

ShiroMC is an Android app that wraps the Minecraft Bedrock game you already own. It can start the Minecraft app installed on your phone with a floating HUD on top, or run your own imported copy of the game inside ShiroMC (the **Built-in** mode). Around the game it adds a launcher, a module system, skins, servers, packs, themes and detailed logs.

Highlights:

- **Instances.** Up to 8 setups, each with its own name, version, game files and launch settings.
- **Two launch modes.** Installed (opens the Minecraft app on your phone) or Built-in (runs your imported copy inside ShiroMC).
- **19 modules.** FPS and CPS counters, keystrokes, clock, battery, thermal, screenshot, gyro look, direction and more.
- **A glass mod menu.** One white box per module, each with a switch and a settings button.
- **Heavy customization.** Presets, accents, corner styles, glow, blur, fonts, backgrounds, interface size and a tablet-only Fresh UI.
- **Honest diagnostics.** Launch logs, crash reports with the key lines first, and the reason Android gave for the last exit.

ShiroMC contains **no Minecraft files**. You import your own copy.

---

## What's new

This section covers versions **1.1.133 to 1.1.144**.

### 1.1.144: Customize fixes

- **Fresh UI works on tablets.** The glass home screen was being hidden by the new home. It now replaces the new home whenever **Interface > Fresh UI** is selected.
- **Tablets are detected by screen size.** Before, the window size was used, which failed on tablets in landscape with system bars showing. A device now counts as a tablet when its smallest screen side is about 600 dp or more.
- **Backgrounds work on the new home.** Choose a background in **Customize > Background** and it shows behind the home screen, together with Darken, Blur, Slow zoom and Floating dust. **Reset** returns to the plain dark home.
- **Duplicate rows removed.** The quick rows at the top of Customize (Accent, Corners, Glow, Blur, Font, Look, Brightness) repeated options that already exist in the lists below, so they are gone. **Presets** stays because it sets several options at once.

### 1.1.143: Direction module and frame hook

- **Direction module.** Shows which way you face (N, NE, E, SE, S, SW, W, NW) and the heading in degrees, in the game's action bar. It works through a small add-on (a behavior pack using Minecraft's Script API, module `@minecraft/server` 1.19.0), so no hooks or memory access are involved. See [Direction add-on](#direction-add-on).
- **Frame hook (Diagnostics, experimental).** Counts the game's screen updates so the FPS counter and the info panel show the real frame rate of the game. Read-only, off by default. See [Frame hook](#frame-hook).

### 1.1.142: Hook system, step 1

- The ByteDance **ShadowHook** library is part of the app (arm64).
- **Settings > Diagnostics > Hook library test** proves hooking works on your phone before anything depends on it.
- New native library `libfmchook.so` (separate from `libfmc.so`).

### 1.1.141 and 1.1.138: Game start fix

The built-in game crashed during start-up in `initAccessibilityDisclosurePopup` because the game looks up its own screens by name, and inside ShiroMC both resource tables share one package id.

- Names are now looked up in the game's own resource table.
- Game pop-up layouts that cannot be loaded safely get a **stand-in screen** that answers every button or text the game asks for (the pop-up simply never shows).
- If a layout id of 0 is requested, the same stand-in is used.
- The log names every resource that was looked up and what happened.

### 1.1.140: Readable crash logs

After a game run that did not end normally, the saved phone log now starts with **key lines** (ShiroMC, the game, crashes) and then the last lines with screen-drawing noise removed. Previously the useful lines were buried in hundreds of redraw messages.

### 1.1.139: New mod menu look

The in-game glass panel (**New glass UI** module) was redesigned:

- frosted glass panel with no outline,
- a tall white sidebar with the tabs (Modules, Skin, HUD editor, Cosmetics),
- modules as white rounded boxes in two columns, each with a switch and a settings button,
- the close button at the top right.

### 1.1.136: Preload module (experimental)

A new C++20 library, `libfmcpre.so`, reads the ELF headers of the game's `.so` files, works out the load order (dependencies first) and the app loads them in that order through the game's own class loader. It never touches game memory. See [Preload game libraries](#preload-game-libraries).

### 1.1.134 and 1.1.135: About panel

A new **About** entry in the menu: the ShiroMC logo and version, the contributors with their profile pictures and what each built, fun facts and links (Discord, website, GitHub).

### 1.1.133: The ShiroMC look

- Square pixel-bevel buttons, solid dark panels and the ice-blue of the fox logo instead of glow and glass.
- The old default blue is mapped to the new ice blue; a custom accent you picked is kept.
- **Force run old UI** in Diagnostics brings the previous look back. Nothing was deleted.

### 1.1.128: New name

FantasticMC is now **ShiroMC**, with a new fox logo, banner and app icon. The package name stays `com.fantasticmc.client`, so new builds install over old ones.

### Earlier in the same line

- **1.1.127** Split screen (Android 12+, tablets): the game opens in the middle with a joystick on the left (W, A, S, D) and a Jump button on the right.
- **1.1.122** **DNA API**: a hook system so modules can add tools to the launcher. Hooks fire on launch start and end, on settings changes, on panel opens and once a second.
- **1.1.120** **Tools > Music** is an audio player: disc artwork, play and pause, a progress bar you can drag, volume, shuffle and repeat.
- **1.1.115 to 1.1.121** **New home screen**: a big Play button, Launch logs, Account, Instance, News and Changelogs, and a menu. Launch logs opens the full history of every launch. It fits phones in landscape.
- **1.1.109** Settings are grouped into General, Game, Floating HUD, Permissions, Data, Diagnostics and About.
- **1.1.107** The launch screen shows each launch step one at a time for about five seconds. Diagnostic mode can force a crash at launch (six kinds) to test the crash log.

---

## Full feature overview

### Launcher

| Feature | Details |
| --- | --- |
| **Instances** | Up to 8 instances. Each keeps its own name, version, game files and launch settings. Account and app settings are shared. |
| **Launch modes** | **Installed** opens the Minecraft app on your phone with the HUD floating on top. **Built-in** runs your own imported copy inside ShiroMC (experimental). |
| **Vertical launch** | Starts Minecraft so the game fits the way you hold the phone. |
| **Split screen** | Android 12+ tablets: game in the middle, joystick on the left, Jump on the right. |
| **Loaders** | **FantasyLoader** and **WhiteLoader**, chosen per instance. |
| **Launch screen** | About five seconds, each launch step shown in turn. |
| **Launch logs** | Every launch is recorded. The home screen shows the count, and the full history opens from it. |
| **Import** | Import your own Minecraft APK. ShiroMC unpacks the game libraries and assets and shows the detected version. |

### Home screen

- Big **Play** button with a picture you can change.
- **Launch logs**, **Account**, and shortcuts to **Instance**, **News** and **Changelogs**.
- A menu: Servers, Customize, Skins, Settings, Tools, Import / Export, Mods and About.
- **Fresh UI** (tablets): a liquid glass home with latest changes and news cards.

### Skins and account

- 3D skin preview you can drag to turn, Classic and Slim models.
- Upload a skin (PNG, 64x64 or 64x32), load one by username (needs internet) or reset to the default skin.
- Saved skins and several profiles with player name, label and picture.
- Cosmetics tab, and an **Xbox Acc** tab in the account panel.
- A ShiroMC account to keep your settings and cosmetics.

### Servers

- A server list with favorites.
- **Server alerts** can tell you when a favorite server comes online (installed app).

### Tools

- **Banner editor.** Pick a base colour, add up to 16 layers with 28 patterns and layer colours, undo, clear and save. Saved on the phone only, as a preview.
- **Textures.**
- **Music.** An audio player for the music discs from the Minecraft APK you imported (read only).

### Import and export

- Export and import your configuration. Old exports made under the FantasticMC name can still be imported.

### Customize

| Option | Choices |
| --- | --- |
| **Presets** | Ocean, Sunset, Lime, Ruby, Violet, Mint, Aqua, Gold and more, plus Random and Reset. |
| **Accent colour** | A set of accents, or your own. |
| **Corner style** | Sharp, Blocky, Round. |
| **Glow** | A slider for the light around buttons and the logo. |
| **Fonts** | Heading font and text font (Mojangles, Orbitron, Clean) with an option to replace the file. |
| **Background** | Built-in pictures or your own image, with Darken, Blur, Slow zoom and Floating dust. |
| **Menu side** | Left or right. |
| **Interface** | Original UI or Fresh UI (tablets). |
| **Menu labels** | Icons only or icons with text. |
| **Interface size** | Scales the whole app. |
| **Start button text** | Up to 12 characters. |
| **Reset** | Restores defaults. Profiles stay. |

### Mod menu

The **New glass UI** module opens a panel over the game from the floating ShiroMC button:

- **Modules** tab: a box for each module with a switch and a settings button.
- **Skin**, **HUD editor** and **Cosmetics** tabs.
- The HUD editor lets you pick a widget and set its size, opacity and label, and drag it into place.

---

## Modules

Modules draw on the floating HUD or add a tool to the launcher. Turn them on in **Modules**, in the mod menu or from the home menu.

| Category | Module | What it does |
| --- | --- | --- |
| Performance | **FPS counter** | Frames per second on the floating HUD. With the [frame hook](#frame-hook) on, it reads the game's real frame rate. |
| Input | **Keystrokes** | Shows the keys you press, with the space bar glowing on jump. |
| Input | **CPS counter** | Your clicks per second on the game. |
| Input | **Gyro look** | A gyro button on the screen. Tap it to look by tilting the phone. |
| Info | **Direction** | Which way you face in the action bar. See [Direction add-on](#direction-add-on). |
| Info | **Info panel** | A button that opens a half-screen panel: frame-rate graph, FPS, CPS, device model, RAM and storage, and a RAM used chart. |
| Info | **Debug screen** | Live status of the app, the game, input, the frame counter and the log. |
| Info | **Name card** | Your name on screen with the ShiroMC logo. |
| Info | **Plutonium** | Optimizer. Slows this app's timers and frees memory while on. Does not touch the game. |
| Tools | **Timer** | A stopwatch with start, stop and end buttons. |
| Tools | **Clock** | Real life time from your phone, updated every second. |
| Tools | **Battery** | Battery percentage, with CHG while charging. |
| Tools | **Thermal manager** | Battery temperature from your phone. |
| Tools | **Watermark** | Shows ShiroMC in a corner of the screen. |
| Tools | **Session** | Play time and FPS stats (average, minimum, maximum, peak RAM). Tap Reset to start over. |
| Tools | **Signal strength** | Wi-Fi or mobile signal strength. Asks for location and phone permission. |
| Tools | **Screenshot** | A HUD button that saves a picture of the game to `Pictures/ShiroMC`. |
| Tools | **Brightness** | A HUD button that cycles brightness 30%, 60%, 100%. Android asks once to allow changing system settings. |
| Look | **New glass UI** | The glass mod menu and tabbed panels. |

### Direction add-on

Where you face is only known inside the game, so the **Direction** module works with Minecraft's own add-on system instead of hooking the game:

1. Turn **Direction** on in the modules. ShiroMC writes a behavior pack called **ShiroMC Direction** into the built-in game's `behavior_packs` folder.
2. In your world, open **Behavior Packs** and activate **ShiroMC Direction**.
3. The action bar shows something like `NE 45°` (colored, updated several times a second).
4. Turn the module off in ShiroMC and the pack is removed.

Notes: behavior packs can turn off achievements in that world, and the add-on is written for script API `@minecraft/server` 1.19.0. If a game version rejects that version, the pack shows a script error and the log line tells you which version is expected.

---

## Install and first run

**Requirements**

- Android 10 or newer (API 29), 64-bit ARM (arm64-v8a).
- About 2 GB of free space if you use the Built-in mode.
- Your own copy of Minecraft Bedrock: the app installed on the phone (Installed mode) or its APK (Built-in mode).

**Steps**

1. Install the ShiroMC APK. New builds install over the old one.
2. Open ShiroMC and allow the permissions you want. **Display over other apps** is needed for the floating HUD, and **Usage access** lets the HUD hide when Minecraft closes.
3. **Installed mode:** press **Play**. ShiroMC opens Minecraft and shows the HUD over it.
4. **Built-in mode:** open **Settings > Game > Built-in game**, press **Import Minecraft** and pick your Minecraft APK. Wait for **Ready**, then press **Test load**, then **Play**.

**Permissions used:** internet and network state, Wi-Fi state, location (signal strength module), phone state, change system settings (brightness module), display over other apps, foreground service, media projection foreground service (screenshots), notifications, vibration and usage access.

---

## Settings and Diagnostics

Settings are grouped into **General**, **Game**, **Floating HUD**, **Permissions**, **Data**, **Diagnostics** and **About**.

Turn on **Diagnostic mode** to show the Diagnostics tools:

| Tool | What it does |
| --- | --- |
| **Force run old UI** | Brings back the look from before the ShiroMC restyle. |
| **Force run Original UI v1** | Brings back the previous home screen. |
| **Force crash on launch** | Six kinds of forced crash to test the crash log. |
| **Force run tool panel** | Opens the Tools panel for testing. |
| **Hook library test** | Proves the ShadowHook library works on this phone. |
| **Preload game libraries** | Experimental. See below. |
| **Frame hook (FPS)** | Experimental. See below. |

---

## Experimental features

These live under **Settings > Diagnostics** and are **off by default**. If the game crashes with one on, turn it off and read the log.

### Preload game libraries

- `libfmcpre.so` (C++20) reads only the ELF headers of the game's `.so` files and computes a load order, dependencies first.
- The app loads them in that order through the **game's own class loader**, so every library ends up where the game would have put it. `libminecraftpe.so` itself is left to the game.
- If anything fails, the game loads its libraries the normal way.
- **Built-in game > Test** shows the order it would use and any library the game folder is missing, even with the switch off.

### Frame hook

- Hooks `eglSwapBuffers` (the call that shows each frame) with ShadowHook and **only counts calls**. It never changes arguments or results.
- Frames are counted per surface and the biggest surface that is still swapping (the game window, not the small floating HUD) is reported.
- With it on, the FPS counter and the info panel use these numbers instead of the window's frame metrics, which cannot see a game drawn on a separate surface.
- Built-in game only (the hook has to live in the same process as the game).

### Hook system principles

- Hooks only count or read. They do not change what the game does.
- Every hook is optional, off by default, and logged.

---

## Troubleshooting and logs

**Where to find the log:** **Launch logs > Open full history**, then **Copy** on the newest entry.

If the game closes right after launch, reopen ShiroMC. The log for that run contains:

- `Launching the built-in game ...` followed by the steps of the launch,
- `Game resources: helper installed` and any `Resource ...` lines,
- `Previous run ended ...`: the reason Android gave for the last exit (crash, signal, low memory and so on, with memory use),
- for a Java crash, the stack trace; for a native crash, the signal and the library or function,
- a **key lines** block from the phone's log, then the last lines with screen noise removed.

Paste that block when you ask for help (Discord or an issue).

**Common questions**

| Question | Answer |
| --- | --- |
| The background does not change | Update to 1.1.144 or newer. Older versions hid it on the new home. |
| Fresh UI does nothing | Needs a tablet (smallest side about 600 dp) and version 1.1.144 or newer. |
| Direction shows nothing | Activate **ShiroMC Direction** under Behavior Packs in your world. |
| FPS looks wrong | Try Diagnostics > Frame hook (Built-in game only). |
| I want the old look | Diagnostics > Force run old UI. |

---

## Build from source

**Tools:** JDK 17, Gradle 8.7, Android Gradle Plugin 8.5.2, `compileSdk 34`, `minSdk 29`, `targetSdk 33`, NDK `26.1.10909125`, CMake `3.22.1`. Only `arm64-v8a` is built.

```bash
gradle assembleDebug --no-daemon
# app/build/outputs/apk/debug/app-debug.apk
```

**GitHub Actions.** `.github/workflows/build.yml` builds on every push to `main` or `master` (and by hand) and uploads the APK as the **ShiroMC-apk** artifact:

1. Push this folder to your repository, keeping the `.github` folder.
2. Open **Actions**, run **Build APK** (or push), and download **ShiroMC-apk** from the finished run.
3. Install `app-debug.apk`.

---

## Project layout

```
android/
├── .github/workflows/build.yml      CI build
├── build.gradle, settings.gradle
└── app/
    ├── build.gradle                 ShadowHook and HiddenApiBypass dependencies, prefab, CMake
    └── src/main/
        ├── AndroidManifest.xml
        ├── assets/index.html        The whole UI (HTML, CSS, JavaScript), plus images and fonts
        ├── cpp/                     fmc_native.cpp (sensors), fmc_preload.cpp (C++20), fmc_hook.cpp, CMakeLists.txt
        ├── java/com/fantasticmc/client/
        │   ├── McRuntime, FmcFactory, GameResources, AnyIdLayout   built-in game runtime
        │   ├── Preload, Hook, DirectionPack, FrameMeter             optional modules
        │   ├── HudService, Bridge, PackImport, FmcLog, ExitInfo     HUD, JS bridge, packs, logging
        │   └── ...
        └── res/                     icons, layout, values
```

The UI is a single HTML file loaded in a WebView. The Java side exposes a small bridge (`Bridge`) for things only Android can do: launching, permissions, files, logs and the optional modules.

---

## Roadmap

- Draw the HUD and mod menu inside the game's own frames (needs the frame hook to be proven first).
- Read-only HUD data through hooks, only where it can be done safely for each game version.
- More modules through the DNA API.
- Your suggestions on Discord.

Dates and order can change.

---

## Team and credits

| Who | What they did |
| --- | --- |
| **ShiroHz** | Owner and founder. Designed the website, the GitHub page, the client banner, logo and name. Manages the Discord server. Some HTML work. |
| **RkR** | Designed the app UI, designed the old ShiroMC logo and fixed 50+ bugs. |
| **GojoQwer** | Coded how the app works and the launch system, designed the Fresh UI and the mod menu, and fixed 200+ bugs. |

Some of the work was also done with the help of AI.

**Fun facts**

- Until December 15 the client was called **FantasticMC**.
- Before that we made a client called **RibbonMC**. Our old client tester stole it, because at the time our client had no license.
- The developer has an idea to make a client for **Java** instead of Bedrock.

**Third-party**

- [LSPosed HiddenApiBypass](https://github.com/LSPosed/AndroidHiddenApiBypass) (Apache-2.0).
- [ShadowHook](https://github.com/bytedance/android-inline-hook) by ByteDance (MIT).
- Minecraft's Script API (`@minecraft/server`) for the Direction add-on.

**Community:** [Discord](https://discord.gg/UuWZbeqbTj) · [Website](https://arjunku826-afk.github.io/ShiroMC)

---

## Legal

ShiroMC is an independent project. It is **not affiliated with, endorsed by or sponsored by Mojang Studios or Microsoft**. *Minecraft* is a trademark of Mojang Studios. ShiroMC includes no game files: you import your own copy. Use it only with a copy of the game you own, follow the rules of the servers you play on, and note that servers may restrict modified clients.
