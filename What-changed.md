Version 2 made a number of changes to the way Quick Configuration works.

The following goes into detail over the changes if you're curious.

**Table of Contents**

- [Mod manager](#mod-manager)
  - [Resource list overwritten](#resource-list-overwritten)
  - [Configuration files overwritten](#configuration-files-overwritten)
  - [Installation options](#installation-options)
  - [Multiple \*.ba2 archives for a single mod](#multiple-ba2-archives-for-a-single-mod)
  - [Bundled archives](#bundled-archives)
  - [Frozen archives](#frozen-archives)
  - [Drag and drop requires a window now](#drag-and-drop-requires-a-window-now)
  - [Conflicting archives](#conflicting-archives)
- [\*.ini files and tweaks](#ini-files-and-tweaks)
  - [Backups](#backups)
  - [Custom tweaks](#custom-tweaks)
- [Gallery](#gallery)
- [Configuration files](#configuration-files)
  - [Translations](#translations)
- [Old Windows versions](#old-windows-versions)

## Mod manager

### Resource list overwritten

In v1, the contents of the resource list was saved to a `resources.txt` file in the `Mods` folder.
When running the app, it overwrote the resource list if it was manually edited in `Fallout76Custom.ini`.

v2 tries to rectify this by treating the resource list in the `Fallout76Custom.ini` (or `Project76Custom.ini` depending on the profile) as the "ground truth".
It will always load the resource list from there, so your manual changes should not be overwritten anymore.

### Configuration files overwritten

In v1, *all* files from the mod folder were copied and overwritten on each deployment. This included configuration files for mods.
This let to user's mod configuration getting overwritten by the mod manager.

To mitigate this, v2 copies configuration files only once. If a configuration file (ending with \*.ini, \*.json, \*.xml, etc.) is found in the game's folder or "Data" folder, it will no longer be overwritten.
This should preserve your configuration.

### Installation options

If you've used the v1 before, you might remember that it came with different installation options, such as:

- "Bundle into \*.ba2 archives with other mods"
- "Create separate \*.ba2 archive"
- "Copy loose files"

These options were removed in v2. There is only a single "installation option" going forward and it's mostly equivalent to the old "Copy loose files".
Except that it actually adds `*.ba2` archives to the selected resource list automatically (defaults to `sResourceArchive2List`).

That means, if a mod comes with "loose" files that need to be added to one or more ba2 archives, you need to create them manually.
You can read through the [Archive2 page](Archive2) for more info.

### Multiple \*.ba2 archives for a single mod

It's now possible to manage multiple \*.ba2 archives for a single mod.
They will automatically be added to the resource list.

### Bundled archives

In v1, bundled archives were archives that bundled resources from multiple mods into individual archives such as `Bundled.ba2`, `Bundled - Textures.ba2`, etc.

In v2, this option was deliberately removed. As it stands, the mod manager was breaking mods this way.
Usually, mod authors already create ba2 archives for you. So the mod manager makes no attempt at changing them anymore.

You can still use the algorithm from v1 to package your own bundles from "loose" files if you desire, but you'll have to do so manually.
There's a button under "Archive2" in the mod manager's tool row. See [Archive2](Archive2) for more info.

### Frozen archives

In v1, archives were rebuilt everytime mods were deployed. For large mods such as high resolution texture replacers, this could take a long time.
To speed up the deployment process, I introduced the concept of "Frozen archives". This would bundle the files into a BA2 archive only once.

However v2 isn't extracting and packing BA2 archives anymore. It just copies them as is. Therefore this option has become obsolete, because the
archives are already bundled as is (i.e. you could say frozen archives are already the default in v2).

If you found that frozen archives sped up deployment a lot, this is likely because the frozen archives were stored in the game's installation folder.
The mod manager could therefore hard link the file from the "FrozenData" folder to the "Data" folder which contributed to it being so fast.
If you moved the mods folder to a different hard drive, then v2 is forced to copy the files instead.

Therefore I recommend you move the mods folder into the game folder (or at least onto the same hard drive where the game lives).
For large archives, if the mods are installed on the same hard drive as the game and the "Make hard links" option is selected in the settings tab, then it should link them pretty quickly.

Due to the hard links, it will actually not occupy more disk space.

### Drag and drop requires a window now

Dragging and dropping files into the mod manager requires you to open a separate window.
This is explained in detail in the [Troubleshooting](Troubleshooting) article.

Unfortunately, this is an upstream issue with Microsoft Edge WebView2, see [tauri-apps/tauri#14373](https://github.com/tauri-apps/tauri/issues/14373).

### Conflicting archives

In v1, the deployment process would abort with an error message when archives with the same name were found:
![](images/legacy-conflicting-archives-error.png)

The deployment process does no longer abort when it finds conflicting archives.
Instead it will deploy the files of the *last* mod in the list (so mods below will overwrite mods above in the list).
You can manually check for conflicts by selecting "More" → "Show conflicting files" in the tool row.

## \*.ini files and tweaks

### Backups

v1 created a "Backups" folder next to the ini files automatically.
This was done originally so users could restore their ini files in case the app overwrote something they needed.

In v2, this was removed because it let to a ton of duplicated files and storage was wasted.
If you find a configuration that well works for you, please create your own backups of the ini files.

### Custom tweaks

The custom tweaks view was removed. Please use a code editor to edit the ini files directly.
You can open them through the app: "Explore" → "Fallout76.ini" (etc.)

<img src="images/explore-ini-files.png" alt="Screenshot of 'Explore' dropdown menu" width="256">

Also, the extra files it added (e.g. `Fallout76Prefs.add.ini`) are no longer merged in. You can delete them safely.

Note that the app needs to be restarted after making changes to the ini files directly to make sure that the app loads the changes.
The app *doesn't watch* for external changes while it runs.

I recommend using [Visual Studio Code](https://code.visualstudio.com/download) to edit the ini files, but you can also open them in any program you want (Windows Notepad, Notepad++, etc.).

## Gallery

The gallery exists in v2, but it's half-baked at the moment.
It only supports viewing screenshots / photos from a couple predefined folders such as the game's installation directory, the game's photos folder and the Steam screenshots folder.
Other features from v1 have not been reimplemented yet.

## Configuration files

v2 reuses the same directory structure and paths that v1 used.
However, instead of `xml` and `ini`, it primarily uses `json` files now:
- `config.ini` -> `config.json`
- `profiles.xml` -> `profiles.json`

The log files (`archive2.log.txt`, `modmanager.log.txt`, `update.log.txt`) are replaced by just an app-wide log file: `Fallout 76 Quick Configuration.log`

The only thing that is still reused are the `*.xml` files in the nexusmods folder and the thumbnails.

### Translations

In v2, translations are now saved as `*.json` files.
If you're interested in translating, see: [Translations](Translations)

## Old Windows versions

v2 dropped support of Windows 7 and it will no longer run on it. Windows 10 isn't tested, but it may run on it.
Please upgrade to Windows 11 or stick with v1 of Quick Configuration.

Alternatively, if you PC does not support Windows 11: Fallout 76 runs well on Linux using Proton and Quick Configuration now runs on Linux natively.
