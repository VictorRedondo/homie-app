<div align="center">

<img src="assets/icon.png" width="128" height="128" alt="Homie icon">

# Homie

**The unified Home menu for Android handhelds.**

[![Latest release](https://img.shields.io/github/v/release/VictorRedondo/homie-app?include_prereleases&label=release&color=22D3EE&style=for-the-badge)](https://github.com/VictorRedondo/homie-app/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/VictorRedondo/homie-app/total?color=0E7490&style=for-the-badge)](https://github.com/VictorRedondo/homie-app/releases)
[![Obtainium](https://img.shields.io/badge/Obtainium-add%20app-7C3AED?style=for-the-badge)](https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/VictorRedondo/homie-app)
<br>
[![Website](https://img.shields.io/badge/website-vredondo.com%2Fhomie-111827?style=for-the-badge)](https://vredondo.com/homie/)
[![Discord](https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/AAzMeAFvfw)
[![Ko-fi](https://img.shields.io/badge/Ko--fi-support-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white)](https://ko-fi.com/vdevaporeta)

</div>

## What is Homie?

Every emulator has its own pause menu, hotkeys and quirks. Homie replaces all of them with **one menu**.
Press **Home** while you play and Homie pauses the game and opens the same menu for every emulator and Android game. Press Home twice to go to your launcher as usual.

- **One pause menu** for RetroArch, PPSSPP, Dolphin, Eden, ARMSX2, melonDS and many more, plus native Android games.
- **Game info**: detects the game, shows its cover, system logo and total playtime.
- **Covers** from Libretro, SteamGridDB, ScreenScraper and LaunchBox, with a gamepad-friendly cover picker.
- **Screenshots** with one button and an in-menu gallery.
- **RetroAchievements**: your latest achievements right in the menu.
- **Close games** properly (on AYN devices, or with Shizuku/root).
- **Works with any launcher**: ES-DE, Cocoon, Daijisho, Beacon, Pegasus or just your home screen. Fully controllable with a gamepad.
- **Full mode with root, Shizuku or AYN mode**, or a **simplified mode** without them. The goal is that none of them will be needed in the future.
- No ads, no analytics.

## Video

<div align="center">

[![Homie video](https://img.youtube.com/vi/P-WlXQkojZc/maxresdefault.jpg)](https://youtu.be/P-WlXQkojZc)

</div>

## Install

### Obtainium (recommended)

Obtainium installs Homie straight from this repository and notifies you of new versions.

<a href="https://apps.obtainium.imranr.dev/redirect?r=obtainium://add/https://github.com/VictorRedondo/homie-app"><img src="https://raw.githubusercontent.com/ImranR98/Obtainium/main/assets/graphics/badge_obtainium.png" height="56" alt="Get it on Obtainium"></a>

1. Install [Obtainium](https://github.com/ImranR98/Obtainium).
2. Tap the badge above on your device, or in Obtainium tap **Add App** and paste
   `https://github.com/VictorRedondo/homie-app`.
3. Tap **Add**, then **Install**.

### Manual download

Download the latest `.apk` from **[Releases](https://github.com/VictorRedondo/homie-app/releases/latest)** and open it on your device.

### First launch

Homie uses an **accessibility service** to catch the Home button and show its menu. A setup wizard guides you through it:

1. Open Homie and follow the wizard.
2. **Android 13+**: sideloaded apps need *restricted settings* allowed. Try to enable Homie in Accessibility once, then go to **App info › ⋮ › Allow restricted settings** and enable it again.
3. Optional: choose a folder for covers and logs, and your screenshots folder.

> Play Protect may warn about apps that use accessibility. Homie is only distributed from this repository, [vredondo.com/homie](https://vredondo.com/homie/) and the official [Discord server](https://discord.gg/AAzMeAFvfw) (#downloads).

**Requirements:** Android 11 or newer.

**Verify the APK:** official builds are signed with this certificate (SHA-256):
`5D:A7:B0:00:F3:49:74:74:27:D0:4B:62:BB:A1:E3:8F:BB:57:32:3C:50:E0:26:BB:79:99:88:0E:34:E0:BA:2C`

## What's new

See the [changelog](CHANGELOG.md) for what changed in each version.

## Status

Homie is in **early development**: expect rough edges. Report bugs and suggestions on [Discord](https://discord.gg/AAzMeAFvfw), or from the app (**Settings › System › Report a bug**).

**Early access builds** (new versions before their public release) are available to monthly [Ko-fi](https://ko-fi.com/vdevaporeta) supporters on Discord. This repository only hosts public releases; the source code is not public.

## Privacy

No analytics, no ads, no account. Your settings, API keys and playtime stay on your device. More on the [website](https://vredondo.com/homie/).

## Disclaimer

Homie is developed by Víctor Redondo with the help of [Claude](https://claude.ai), Anthropic's AI assistant, which was used to write and review much of the code and documentation. Every change is tested on real devices before release.

Homie is not affiliated with any emulator, launcher or device maker mentioned here. All trademarks belong to their owners.
