# Changelog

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

