**Table of Contents**

- [Where do I report issues?](#where-do-i-report-issues)
- [Where does the app store it's config, log, and language files?](#where-does-the-app-store-its-config-log-and-language-files)
  - [Does this app work on 🐧 Linux and SteamOS? Is it possible to use this on the Steam Deck?](#does-this-app-work-on--linux-and-steamos-is-it-possible-to-use-this-on-the-steam-deck)
  - [Does this app work on older Windows versions such as Windows 7 or 10?](#does-this-app-work-on-older-windows-versions-such-as-windows-7-or-10)
- [Mod manager](#mod-manager)
  - [Where is the Fallout76.exe located?](#where-is-the-fallout76exe-located)
  - [How to completely disable mods?](#how-to-completely-disable-mods)
  - [What happens to mods I've installed manually?](#what-happens-to-mods-ive-installed-manually)
  - [Does the mod manager work with other mod managers?](#does-the-mod-manager-work-with-other-mod-managers)

## Where do I report issues?

Preferably here on GitHub if you have an account: [Issues](https://github.com/FelisDiligens/Fallout76-QuickConfiguration/issues)

Or on NexusMods, you can [write a comment](https://www.nexusmods.com/fallout76/mods/546?tab=posts) or [create a bug post](https://www.nexusmods.com/fallout76/mods/546?tab=bugs).

If you are writing about a bug on NexusMods, please specify the version of the app and provide log files. You can use the "Open the log file" button in the settings:  
<img src="images/settings-open-logs-button.png" alt="Screenshot of the 'Open the log file' button">

If the app doesn't start or you cannot find a way to open the log file, see below to see where log files are stored.

## Where does the app store it's config, log, and language files?

The app stores it's configuration and log files under:

- Windows: `C:\Users\<your name>\AppData\Local\Fallout 76 Quick Configuration`
- Linux: `/home/<your name>/.config/Fallout 76 Quick Configuration`

You can access this folder from the app by clicking "Explore" → "App configuration folder".

- The configuration file is called `config.json`.
- The language files are stored in the `languages` sub-folder.
- The log files are called `Fallout 76 Quick Configuration.log` and `Fallout 76 Quick Configuration_2026-06-08_17-34-50.log` (with a timestamp).

Mod files are stored in the game's directory under `Mods` by default.

### Does this app work on 🐧 Linux and SteamOS? Is it possible to use this on the Steam Deck?

Yes, you can download the AppImage and run it natively. It has full feature parity with the Windows build.

If you want to use Archive2 to work with \*.ba2 files (create, extract, etc.), you need to install `wine` using your distro's package manager.

### Does this app work on older Windows versions such as Windows 7 or 10?

No. Windows 10 might work, but older Windows versions are no longer supported.

If you cannot upgrade your Windows version to Windows 11, you could use version 1 of the app instead.

## Mod manager

### Where is the Fallout76.exe located?

**For Steam, look under**

- `C:\Program Files (x86)\Steam\steamapps\common\Fallout76\`
- or `X:\SteamLibrary\steamapps\common\Fallout76\`

_(`X:\` being whatever drive you added to Steam)_

or on Linux:

- `~/.steam/steam/steamapps/common/Fallout76` (usually points to `~/.local/share/Steam/steamapps/common/Fallout76`)
- or `~/.var/app/com.valvesoftware.Steam/data/Steam` (for Flatpak)
- or `~/snap/steam` (for Snap, e.g. on Ubuntu)

If you can't find it, you can also open the folder via Steam:

- Right-click the game in the Steam library and select "Manage" → "Browse local files".

<img src="images/steam-browse-local-files.png" alt="Screenshot of Steam">

**For Microsoft Store / Xbox Game Pass, look under**

- `X:\XboxGames\Fallout 76\Content`
- or `X:\Program Files\ModifiableWindowsApps\Fallout 76\`

_(`X:\` being the drive you installed the game to)_

### How to completely disable mods?

Click "Disable mods" in the mod manager's tool row to toggle it and then click on "Deploy mods". All mods will be removed.

<img src="images/mods-disable-mods.png" width="358" alt="Screenshot">

### What happens to mods I've installed manually?

The app shouldn't touch these mods. You can change the load order from the "Resource List" tab in the mod manager.

If you want to manage \*.ba2 archives as a mod, you can also import them: More → Import installed archives

<img src="images/mods-import-installed-archives.png" width="350" alt="Screenshot">

### Does the mod manager work with other mod managers?

The app is designed to be used standalone. Using it in combination with other mod managers might not work well.

You can import existing archives into the mod manager. See also: [What happens to mods I've installed manually?](#what-happens-to-mods-ive-installed-manually)
