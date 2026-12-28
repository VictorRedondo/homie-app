# Changelog

## Homie 0.2.0

The biggest public update so far. Most of what early access supporters have been testing is now for everyone.

**Two screens (AYN Thor)**
- The menu now uses both screens: icons on one; game logo, screenshots and achievements on the other.
- Select shows the game info, X moves the icons to the other screen and L1 puts everything on one.

**Make it yours**
- Paused game effects: Zoom or 3D, with parallax.
- Backgrounds with your own color or image, three layouts and several icon styles.
- Panel look: opacity, blur and a halo in the color you choose.

**Games**
- Tap the cover to pick another one, and edit a game's name and system.
- With no game running, many emulators show their own icon and name.
- Gallery: swipe from one screenshot to the next, and delete several at once.

**And also**
- Volume and brightness bars on the sides of the menu.
- Sleep button: turns the screen off with the game paused.
- Reorganized settings, easier to use with the gamepad, with a live preview of the menu.
- "Set up RetroArch" on AYN consoles: sets RetroArch's menu button for you.
- Homie shows you what's new before you update.

**Fixes**
- The menu no longer opens over the lock screen.
- RetroArch: Continue takes you back to your game and no longer leaves RetroArch's own menu open.
- ARMSX1 and PPSSPP: the menu no longer shows the wrong game.
- Reading a ROM folder no longer counts as opening a game.
- WatermelonU games now show as Wii U.
- Importing your settings merges your play time instead of replacing it.
- Writing text opens your Android keyboard.

Thanks to everyone who tested it and sent reports!


## Homie 0.1.3 hotfix 4 (0.1.3.4)

**Fixes**
- DroidDeck and Peanuts: Homie now shows the game you are actually playing. DroidDeck needs AYN system access, Shizuku or root.
- AYN consoles: more reliable game detection in GameNative, Eden, PokeDaisy and RetroArch.
- Cocoon: its suspend screen no longer flashes when you press Continue.
- Dolphin: Continue takes you back to your game instead of Dolphin's game list. This needs AYN system access, Shizuku or root.
- RetroArch: Homie picks up changes to its hotkeys right away, without restarting.
- Long game names now slide from side to side, so you can read them in full.

**New**
- Choose the region and language for covers and game names, in Settings > Integrations. If a game had its own edition in your country, you get that cover and name.

Thanks to everyone who reported issues on Discord, Ko-fi and Reddit!


## Homie 0.1.3 hotfix 3 (0.1.3.3)

**Fixes**
- RetroArch on AYN consoles: "Emulator settings" now opens RetroArch's quick menu. Before, RetroArch could show a "Virtual (0/0) not configured" message instead. If you have just opened the game, RetroArch may need you to press a button or move the stick once first.

Thanks to everyone who reported issues on Discord, Ko-fi and Reddit!


## Homie 0.1.3 hotfix 2 (0.1.3.2)

**Fixes**
- Game detection: after updating Homie or restarting the device, games could stop being recognized in every emulator, and the menu showed only the emulator's name and icon. Homie now recovers on its own.
- RetroArch, Eden and other emulators: more ways to know which game is open when the usual one fails (some of them need AYN, Shizuku or root access).

Thanks to everyone who reported issues on Discord and Reddit!


## Homie 0.1.3 hotfix (0.1.3.1)

**Fixes**
- Closing a game: the closing screen no longer freezes on a black box for a few seconds (seen with Eden Duo).
- RetroArch: the game shown in the menu no longer changes to another one when a different app opens a ROM while you play.
- Gallery: the screenshots card no longer flickers behind it when you switch views or scroll.

Thanks to everyone who reported issues on Discord and Reddit!


## Homie 0.1.3

**New**
- Update Homie from the app: Settings > About > Updates checks the latest public version, shows what's new and installs it when you tap Update. Nothing is downloaded or installed on its own; the daily check only tells you there is a new version, and you can turn it off.
- About now shows the version and build at a glance.

**Fixes**
- The game is still recognized after the device has been asleep for a while with the emulator open (seen with Eden Duo and RetroArch). Needs AYN, Shizuku or root.
- Sharing the log, email, Discord or a screenshot from the menu no longer resumes the game, and the share window stays open.
- Playtime only counts while you are actually playing: time with the Homie menu open or the screen off no longer adds up.
- With the pause menu open and untouched, the screen now turns off after your usual screen timeout (1 minute at least) instead of staying on forever. When you unlock, the menu is back, and it shows up a little sooner.
- The menu icons and cards no longer show a lighter square inside.
- Closing a game: the emulator is no longer visible for an instant before the launcher appears.
- Opening the gallery: the screenshots now fly smoothly to exactly where they end up, however many there are and in the carousel too, and back again when you close it.
- PokeDaisy: the right game is detected even after it rescans its ROM folders. Needs AYN or root.

Thanks to everyone who reported issues on Discord and Reddit!


## Homie 0.1.2

**Fixes**
- With Cocoon on the AYN Thor, "Continue" could leave the game suspended behind Cocoon's screen. The game now always comes back to the front.
- Closing a game on the AYN Thor no longer leaves the top screen's volume at 0.
- The game cover no longer peeks out at the top of the screen after the menu closes.
- "Report a bug" in the quick settings now opens a popup inside the menu (email, copy, Discord or share), and the apps it opens show up on the game's screen instead of the other screen.
- "App settings" from the menu opens on the game's screen on dual-screen devices.
- Peanuts Native: the game is now detected from its loading screen, and with AYN, Shizuku or root the game really pauses while the menu is open.
- Eden, Peanuts, GameNative and similar: the game resumes faster after closing the menu ("tap to continue" is barely visible).
- PokeDaisy and PPSSPP: the game is detected the first time even when the emulator scans its ROM folder while loading it. PokeDaisy no longer shows "Emulator settings", which could only resume.
- GameNative no longer picks up a game opened earlier in another emulator.
- ARMSX2: the menu's closing animation no longer stutters halfway.
- The screenshot photos no longer look cropped while the menu opens, and the achievements card fades and zooms in instead of popping up.

**Small improvements**
- LaunchBox database download (Integrations) now shows a progress bar with %, time left and MB, and can be cancelled.
- Tap a screenshot in the menu's screenshots card to open it full screen.
- "Close game" now uses an X icon (it looked like a power button). The settings gear next to the Wi-Fi icon is gone: tap "Ⓨ Settings" (or "Ⓑ Back", "Ⓐ Select") in the button guide instead.
- PICO-8: its games show the PICO-8 system logo.
- Emulators and games: new "Reload app list" button, and the list refreshes when you come back to Homie (newly installed apps show up).

Thanks to everyone who reported issues on Discord and Reddit!


## Homie 0.1.1

**Fixes**
- Pressing Home while Homie's own settings were open could show the pause menu on top of them. Homie's screens now never open the pause menu; Home works as usual there.
- Closing a game from that menu could take much longer and leave the Homie app open in the background (same cause, now fixed).
- "Report a bug" only opened the share menu. It now opens your email app with the report attached and our address filled in. You can also copy the report and paste it in the #bugs forum on Discord.

Thanks to everyone who reported issues!


## Homie 0.1.0 — first public release

The unified Home menu for Android handhelds. Press **Home** while you play to pause and open one menu for every emulator and Android game; press Home twice to go to your launcher.

**Highlights**
- One pause menu for RetroArch, PPSSPP, Dolphin, Eden, ARMSX2, melonDS and many more, plus native Android games.
- Game detection with cover, system logo, session time and total playtime.
- Covers from Libretro, SteamGridDB, ScreenScraper and LaunchBox.
- Screenshots with one button and an in-menu gallery.
- RetroAchievements: your latest achievements in the menu.
- Close games properly on AYN devices, or with Shizuku/root.
- System logos (or a text pill, your choice) and real icons for the services Homie works with.
- Dual-screen support (AYN Thor), light and dark themes, accent colours, English and Spanish.

