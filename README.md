# AezCore Forever

A Windows app from **AezCore** for managing [Alt Trace](https://github.com/Aezaris/AltTrace), [Hit Trace](https://github.com/Aezaris/HitTrace), [Dungeon Trace](https://github.com/Aezaris/DungeonTrace) and [Trinket Trace](https://github.com/Aezaris/TrinketTrace) in World of Warcraft Forever.

## Get started

1. [Download AezCoreForever.exe](https://github.com/Aezaris/AezCoreForever/releases/latest/download/AezCoreForever.exe) from the latest release. Keep it in a writable folder outside the game.
2. Open the app. It looks for WoW Forever automatically. If prompted, select your World of Warcraft folder or its `_forever_\Interface\AddOns` folder. No GitHub account is needed.
3. Choose **Install**, **Update** or **Update all addons**. Review the versions and confirm. WoW can stay open. Type `/reload` in game when the update finishes.

Open Hit Trace with `/ht`, Alt Trace with `/at` or `/alttrace`, Dungeon Trace with `/dt` and Trinket Trace with `/tt`. Alt Trace uses one package for installs and updates. Existing Alt Trace settings carry over.

For Dungeon Trace, update AezCore Forever to **2.2.0** or later first. **Dungeon Trace 1.3.0** includes **Aez BiS 1.0** in the `DungeonTrace` folder. Party inspections and loot comparisons work in-game even when the app is closed.

## Optional Dungeon Trace gear reports

On the app dashboard, look for **Aez BiS 1.0 · Desktop scoring ready** under Dungeon Trace. Hover over that line for the verification details. You can view published equipment, talents and profile age beside the player list. Both options below start off and work independently.

- **One-click overlay** — Enable **One-click Gear report overlay** in the app and **One-click Gear report** in Dungeon Trace Settings. Leave the app in the tray and run WoW in windowed or borderless mode. Choose a player in Finder or Whispers and click **Gear report**. Close the report before changing players or tabs.
- **Clipboard import** — Enable **Dungeon Trace Armory clipboard import** in the app. Shift-click **Gear report** and press Ctrl+C. When the report is ready, press Ctrl+V in the same WoW field to import it for Compare. Clipboard history or sync may retain the copied data.

**Each overlay request saves a full screenshot, including visible chat, in your Forever Screenshots folder.** The overlay requires JPEG screenshots. The app checks new screenshots locally for requests. Screenshots stay on your PC. The app sends the requested character name and region to Blizzard’s public Forever Armory and retrieves icons for the overlay.

[Aez BiS](BiS.md) provides item levels and benchmark estimates from base gear. The app estimates a player’s role from published talent points. Published gear can be outdated. Check live gear in Party after inviting.

## Stay current

If an earlier version keeps showing **Update checks paused**, exit from the system tray. [Download the latest app](https://github.com/Aezaris/AezCoreForever/releases/latest/download/AezCoreForever.exe), replace the executable in its existing location and reopen it. Your addons and settings stay in place.

AezCore Forever checks the app and all four addons together using one public file. No GitHub account is required. If checks pause, the dashboard shows the last saved versions and release notes when available. Leave the app running in the tray and it will check again at the end of the countdown. Installation waits for a fresh check.

Select **Release notes** to see what changed. Press **F5** to check for updates. If an addon fails to install, choose **Retry failed** to retry only the affected addons.

App updates are separate. When one is available, select the button beside **Settings** and choose **Update and restart**.

Closing the window keeps AezCore Forever running in the system tray by default. To quit, right-click the ivory A with the red crystal and choose **Exit**. Open **Settings** to change this behavior, start with Windows or manage update notifications.

[Release history](https://github.com/Aezaris/AezCoreForever/releases) · [Report an issue](https://github.com/Aezaris/AezCoreForever/issues)
