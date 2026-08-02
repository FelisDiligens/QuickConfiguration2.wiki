**Table of Contents**

- [After installing mods, my game's voice over switched to English.](#after-installing-mods-my-games-voice-over-switched-to-english)
- [I cannot drag-and-drop files into the mod manager.](#i-cannot-drag-and-drop-files-into-the-mod-manager)
  - [Run as administrator](#run-as-administrator)
- [RAR archive cannot be extracted](#rar-archive-cannot-be-extracted)
- [Couldn't load/parse \*.ini files - What to do?](#couldnt-loadparse-ini-files---what-to-do)
- [Login with NexusMods failed](#login-with-nexusmods-failed)

## After installing mods, my game's voice over switched to English.

In the mod manager under the "Settings" tab, switch the resource list from `sResourceArchive2List` to `sResourceIndexFileList`:  
![](images/mods-settings-resource-list-2.png)

## I cannot drag-and-drop files into the mod manager.

If you try to drag and drop files into the mod manager, it displays this message:  
<img src="images/mods-dnd-warning.png" width="381" alt="Screenshot of a warning toast message" />

Click "Install mod" and then select "Show drag and drop window" from the options:  
<img src="images/mods-show-dnd-window.png" width="278" alt="Screenshot of a 'Show drag and drop window' button" />

This will open the "Drag and drop window":  
<img src="images/mods-dnd-window.png" alt="Screenshot of the 'Drag and drop window'" />

When you drag files into this window, it will show the mod installation dialog.

Unfortunately, there isn't much I can do to make drag and drop work in the main window due to an issue in Tauri, see [tauri-apps/tauri#14373](https://github.com/tauri-apps/tauri/issues/14373).

### Run as administrator

If you're running the mod manager with administrator privileges, Windows will block drag-and-drop for security reasons. (Read more in [this archived blog post](https://web.archive.org/web/20110220151412/http://blogs.msdn.com/b/patricka/archive/2010/01/28/q-why-doesn-t-drag-and-drop-work-when-my-application-is-running-elevated-a-mandatory-integrity-control-and-uipi.aspx))

If possible, try running the mod manager without admin rights. Otherwise use the install buttons. They should always work.

## RAR archive cannot be extracted

<img src="images/mods-rar-error.png" alt="Screenshot of the 'An error occurred - RAR archives cannot be extracted.' error popup." />

If this error shows up while trying to install a mod from a RAR archive:

* On Windows: This usually shouldn't happen, but if it does, you could download and install either [7-Zip](https://www.7-zip.org) or [WinRAR](https://www.rarlab.com/download.htm).
* On Linux: Install either `unrar` or `7zip-rar` from your distribution's package repositories:
  ```bash
  # On Debian/Ubuntu:
  sudo apt install 7zip-rar # or
  sudo apt install unrar
  # On Fedora:
  sudo dnf install unrar
  # On Arch Linux:
  sudo pacman -S unrar
  # On openSUSE:
  sudo zypper in unrar
  ```

Then restart the app and try again. If it still doesn't work, you may have to extract the RAR archive manually and import the mod folder instead.

## Couldn't load/parse \*.ini files - What to do?

See: [Troubleshooting: \*.ini files](https://github.com/FelisDiligens/QuickConfiguration2/wiki/Troubleshooting:-*.ini-files)

## Login with NexusMods failed

See: [Troubleshooting: Login with NexusMods failed](https://github.com/FelisDiligens/QuickConfiguration2/wiki/Troubleshooting:-Login-with-NexusMods-failed)
