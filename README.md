# AezCore Forever

A Windows app from **AezCore** for managing [CraftTrace](https://github.com/Aezaris/CraftTrace), [HitTrace](https://github.com/Aezaris/HitTrace), [LFGTrace](https://github.com/Aezaris/LFGTrace), [TrinketTrace](https://github.com/Aezaris/TrinketTrace) and [WarriorTrace](https://github.com/Aezaris/WarriorTrace) in World of Warcraft Forever.

## Get started

1. [Download AezCoreForever.exe](https://github.com/Aezaris/AezCoreForever/releases/latest/download/AezCoreForever.exe) from the latest release. Keep it in a writable folder outside the game.
2. Open the app. It looks for WoW Forever automatically. If prompted, select your World of Warcraft folder or its `_forever_\Interface\AddOns` folder. No GitHub account is needed.
3. Choose **Install**, **Update** or **Update all addons**. Review the versions and confirm. WoW can stay open. Type `/reload` in game when the update finishes.

Open LFGTrace with `/lfgt` and TrinketTrace with `/tt`.

## LFGTrace and Forever Leveling BiS

AezCore Forever 1.6.3 includes the optional developer marker by default when you first install LFGTrace. Install Forever Leveling BiS separately to enable BiS progress, dungeon data and loot comparisons.

**The presence of the `ForeverLevelingBiS_Dev` folder exposes Forever Leveling BiS development functions to all addons, even if unchecked in WoW.** The marker contains a single manifest with no executable code.

Clear **Include the LFGTrace BiS developer marker** before confirming to skip it. If you change your mind, choose **Add BiS** beside an up-to-date LFGTrace or select the checkbox during an update. Existing companion folders stay untouched. See the [LFGTrace guide](https://github.com/Aezaris/LFGTrace#optional-preset-comparisons) for manual installation and removal.

## Stay current

Select **Release notes** to see what changed. Press **F5** to check for updates. If an addon fails to install, choose **Retry failed** to retry only the affected addons.

App updates are separate. When one is available, select the button beside **Settings** and choose **Update and restart**.

Closing the window keeps AezCore Forever running in the system tray by default. To quit, right-click the gold A and choose **Exit**. Open **Settings** to change this behavior, start with Windows or manage update notifications.

[Release history](https://github.com/Aezaris/AezCoreForever/releases) · [Report an issue](https://github.com/Aezaris/AezCoreForever/issues)
