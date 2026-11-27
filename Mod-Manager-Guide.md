Hello there!

If you have little time, read the "The Basics" chapter to get started. Otherwise, grab a cup of your favorite hot drink and read through it.

If you're coming from v1, it might also be helpful to read the [What changed?](What-changed) page.
There is also an extra migration chapter in this guide to help you transition to v2: [Migration from v1](#migration-from-v1)

**Table of Contents**

- [The Basics](#the-basics)
  - [1. Before we start](#1-before-we-start)
  - [2. Import a mod](#2-import-a-mod)
  - [3. Install a mod](#3-install-a-mod)
  - [4. Configure a mod](#4-configure-a-mod)
  - [5. Deploy mods](#5-deploy-mods)
- [Editing the resource list](#editing-the-resource-list)
- [Migration from v1](#migration-from-v1)
- [How-Tos](#how-tos)
  - [How to manually create \*.ba2 archives?](#how-to-manually-create-ba2-archives)
  - [How to download mods with the "Mod manager download" buttons in NexusMods?](#how-to-download-mods-with-the-mod-manager-download-buttons-in-nexusmods)
  - [How to get the thumbnails and additional information in the side panel?](#how-to-get-the-thumbnails-and-additional-information-in-the-side-panel)
  - [How to check for updates?](#how-to-check-for-updates)
  - [How to update a mod?](#how-to-update-a-mod)
    - [For free users](#for-free-users)
    - [For premium users](#for-premium-users)
  - [How to change where mods are stored?](#how-to-change-where-mods-are-stored)
- [More information](#more-information)
  - [Settings](#settings)
    - [Changing the file copy methods](#changing-the-file-copy-methods)
    - [Choosing a resource list](#choosing-a-resource-list)

# The Basics

## 1. Before we start

Before you can use the mod manager, you first need to pick the game path, if you haven't already.

To do so, click on the game edition in the lower left corner:  
<img src="images/profiles-button.png" width="218" alt="Screenshot of the profile button">

Select the correct profile and click the pen button ("Edit profile").  
<img src="images/profiles-edit-button.png" width="139" alt="Screenshot of pen button titled 'Edit profile'">

Here you can enter the game path:  
<img src="images/profiles-game-path.png" width="700" alt="Screenshot of game path text field">

Press the button with the folder icon to pick a folder in a dialog.

If the path is invalid, it will show a red border around the text field with an exclamation mark.

If you're unsure, click on the button with the search glass icon ("Attempt auto-detect") next to it:  
<img src="images/profiles-auto-detect-game-path.png" width="205" alt="Screenshot of the 'Attempt auto-detect' button next to the game path text field">

This will search your computer to find where Fallout 76 is installed automatically. If it finds something, it will let you pick and confirm the location.

Also make sure that the mods path is set correctly under the Advanced options:  
<img src="images/profiles-mods-path.png" width="672" alt="Screenshot of mods path text field">

This is the folder where mod files will be stored. This folder can grow large as you install mods.
It defaults to putting it into the game's folder under "Mods".

Again you can press the button with the folder icon to pick a folder in a dialog.

To restore the default, simply press the button with the two arrows ("Reset"):  
<img src="images/profiles-reset-mods-path.png" width="186" alt="Screenshot of the 'Reset' button next to the mods path text field">

[Read more about profiles here.](Game-Profiles)

If you have trouble finding the game location, see: [FAQ: Where is the Fallout76.exe located?](<Frequently-Asked-Questions-(FAQ)#where-is-the-fallout76exe-located>)

---

When you first navigate to "Mods", you'll be greeted with this view:  
<img src="images/mods-first-view.png" width="971" alt="Screenshot of mod manager">

At the top, you can see the tabs for "Mod order", "Resource list", and "Settings". For now, we'll stick with the "Mod order" tab.

Underneath that is the tool row which contains all control elements you'll need.

As you can see, the mod list is currently empty.

At the bottom is the status row showing you how many mods are installed and enabled as well as whether mods are globally disabled or enabled.

Ready to mod the game now? Good! Let's continue:

## 2. Import a mod

Have you already modded Fallout 76 before trying out the mod manager?
If not, skip to the next chapter (3. Install a mod).

You might want to import mods you've already installed.  
You can do this by clicking on "More → Import installed archives":  
<img src="images/mods-import-installed-archives.png" width="350" alt="Screenshot 'File -> Import installed mods'">

This will allow you to select specific archives and create a new mod with a name of your choice:  
<img src="images/mods-import-installed-archives-modal.png" width="506" alt="Screenshot of the 'Import installed archives' dialog">

Repeat this for every mod you want the manage.

## 3. Install a mod

To install a mod, click on "Install mod" and pick "Install from file" or "Install from folder":  
<img src="images/mods-install-mod-buttons.png" width="211" alt="Screenshot of 'Install mod' dropdown">

Or open the drag and drop window, to drag and drop files (see also [Troubleshooting](Troubleshooting)):  
<img src="images/mods-show-dnd-window.png" width="278" alt="Screenshot of a 'Show drag and drop window' button" />

After you selected a file or folder to install and everything has been copied, a dialog will present ifself:

<img src="images/mods-create-mod-modal.png" width="709" alt="Screenshot of 'Create new mod' dialog">

From here, you can change...

- the mod details:
  - "Mod name": The name you want to give the mod
  - "Version": The version of the mod you downloaded (optional)
  - "URL": The url (web link) from where you downloaded the mod (optional). You need this if you want to use the NexusMods integration, otherwise the app doesn't know which mod it is.
- the installation options:
  - "Install into": The so called root folder where mod files are copied to. A simple dot `.` means that files will be copied into the Fallout 76 folder itself. `Data` means that files will be copied into the Fallout 76\Data folder, and so.
  - "Mod folder name": The name of the mod folder, usually inside of the "Mods" folder. This is where all of the mod's files will be stored.
    - The mod manager trys to auto-detect the correct root folder where the mod needs to be copied to. But it might be wrong.
- the folder contents:
  - Here you can sort out any files that aren't needed, such as readmes, etc.
  - If a mod comes with multiple ba2 files to choose from, here you can pick from those

Besides that the app will try to detect if a mod isn't setup correctly and display a warning at the top.  
However, it doesn't pick up on everything that could go wrong, so you have to make sure, you read the mod author's instructions carefully.

Here's an example of how the warning might look like:  
<img src="images/mod-install-warning-file-types.png" width="680" alt="Screenshot of a warning alert at the top of the dialog">

If you ever need to correct anything, you can go into the temporary folder and move files around before installation. Simply click the button with the folder icon ("Open mod folder") in "Folder contents" to open it:  
<img src="images/mods-install-open-tmp-folder.png" width="687" alt="Screenshot of the 'Open mod folder' button">

Once you're done moving files around, renaming folders, etc., click on the reload button next to it:
<img src="images/mods-install-reload-tmp-folder.png" width="687" alt="Screenshot of the 'Reload' button">

Then you can pick the files you want to move again. At the end, you may have filled it out like this:  
<img src="images/mods-create-mod-modal-edited.png" width="709" alt="Screenshot of filled out 'Create new mod' dialog">

Once you're satisfied with the configuration, click the "Install" button at the bottom:  
<img src="images/mods-install-modal-install-button.png" width="205" alt="Screenshot of the 'Install' button">

## 4. Configure a mod

Once you installed a mod, you can select it from the list:  
<img src="images/mods-list.png" width="748" alt="">

This will open the side panel on the right:  
<img src="images/mods-side-panel.png" width="464" alt="">

This exposes the same options as you had in the installation dialog before.
But there's also an extra "Notes" text field where you can, well, takes notes.

## 5. Deploy mods

The final step is to deploy mods. The mod manager will makes this obvious to you by highlighting the "Deploy mods" button and "Deployment necessary" showing up in the status row below:  
<img src="images/mods-deploy-necessary-status-row.png" width="517" alt="">

Click on "Deploy mods" in the tool row:  
<img src="images/mods-deploy-necessary-button.png" width="276" alt="">

The mod manager then starts to go through the list, from top-to-bottom, to install every mod you enabled.  
It will also write all ba2 archive names into Fallout76Custom.ini's "sResourceArchive2List" by default. (You can configure it to use a different archive list.)

That's it, you successfully modded Fallout 76 and finished the chapter "The Basics".

Read on to learn more about the mod manager, or simply enjoy the mods.

# Editing the resource list

Apart from editing the `sResourceIndexFileList` or `sResourceArchive2List` in the \*.ini file manually,
you can also manage it directly from the mod manager.
Select the "Resource list" tab:  
<img src="images/mods-resource-list-tab.png" width="748" alt="">

The archives will be listed in the order from least to highest precedence. The list also shows to which mod the file belongs (or "-/-" if not belonging to a mod), the file size and whether the file even exists.

None of the archives have to belong to any mod. In fact, you may just use the "Resource list" tab and ignore the rest of the mod manager entirely if you so desire.
And different from v1, the mod manager will not overwrite your changes in the ini file (as long as you do the changes while the mod manager is closed that is).

From here, you can simply rearrange the archives by dragging them from the left-most drag handles (the six dots).
The "Remove" button will remove the archive from the list but it will not delete the file from the "Data" folder.

The tool row also features these buttons:

- "Add archive name" let's you add additional archives to the resource list.
- "Add unlisted archives" will search the game's "Data" folder and add all missing archive names that do not belong to the game (aka. starting with "SeventySix -")
- "Remove non-existant archives" will remove non-existing files from the list, effectively cleaning up left-overs.
- "Remove game's archives" will remove any archive starting with "SeventySix - " from the list. This is to remove archives that should be loaded by the game either way.

Any changes you make will be saved automatically. It usually takes 5 seconds to do so or immediately when closing the window.

# Migration from v1

If you're coming from v1, you cannot use the mod manager before migrating old mods.
When the mod manager sees the old files, it will show this view:  
<img src="images/mods-migration-view.png" width="750" alt="Screenshot of the 'Migrate mods' view">

It gives you two options:

- "Migrate old mods to the new v2 format", or
- "Delete old mods and start fresh"

When you click on one of the buttons, it will tell you exactly what it will do. For example, when clicking on the first option:  
<img src="images/mods-migrate-confirmation.png" width="514" alt="Screenshot of the migration confirmation dialog">

After deciding on an option and confirming it with "Yes", it might take a while to reformat all mods.

If it fails, you can always go for the "nuclear" option. For that, open the game's folder and delete the "Mods" and "FrozenData" folders.
After that, the mod manager shouldn't bother you about migrating anymore. However you'll need to reinstall all mods, or at least import them.
Note that removing the "Mods" and "FrozenData" folders **do not** remove mods from the game. They remove the tracking done by the mod manager.

# How-Tos

## How to manually create \*.ba2 archives?

See [Archive2](Archive2).

## How to download mods with the "Mod manager download" buttons in NexusMods?

If you wish to use these buttons on NexusMods:  
<img src="images/nxm-mod-manager-download-button.png" width="456" alt="Screenshot of a 'Mod manager download' button on NexusMods">

1. You have to be logged in to NexusMods. See [NexusMods Integration](NexusMods-Integration)
2. Go to the "Settings" tab in the "Mods" view:  
   <img src="images/mods-settings-tab.png" width="748" alt="Screenshot of selected 'Settings' tab">
3. Scroll down and tick the 'Open "Mod Manager Download" links with this app' switch:  
   <img src="images/nxm-enable-setting.png" alt="Screenshot of the 'Open Mod Manager Download links with this app' switch">

That's it. This should register the app as an `nxm` protocol handler globally.

## How to get the thumbnails and additional information in the side panel?

Example:  
<img src="images/mods-thumbnail.png" width="416" alt="Screenshot of thumbnail in side panel">

1. You have to be logged in to NexusMods. See [NexusMods Integration](NexusMods-Integration)
2. Copy and paste the link of each mod into the "Webpage (URL)" textbox of the side panel  
   *(otherwise the tool doesn't know what to do with it)*  
   <img src="images/mods-url-textfield.png" width="396" alt="Screenshot of the 'Webpage (URL)' textbox">
3. Click on "NexusMods Integration → Download mod info and thumbnails"  
   <img src="images/mods-download-mod-info.png" width="341" alt="Screenshot of the 'Download mod info and thumbnails' button">

## How to check for updates?

Same as [above](#how-to-get-the-thumbnails-and-additional-information-in-the-side-panel), but you click on "NexusMods Integration → Check for updates".

You have to do so manually. It will not automatically check for updates because that uses up your rate limit (See [What is the rate limit?](NexusMods-Integration#what-is-the-rate-limit)).

## How to update a mod?

When an update is available *(and you use the NexusMods API)*, the version of the mod in the list is shown underneath in red and an "Update" button appears:  
<img src="images/mods-update-available.png" alt="Screenshot of a mod with current version in red and in parentheses">

When you click on the update button, it will do one of these things:
- If your NexusMods account is "Basic" then it will open the mod link in your browser.
- If your NexusMods account is "Premium" then it will download the latest mod file directly.

This is because only premium subscribers can download files via the API directly. Free users have to download mods by clicking the "Mod manager download" button on their website.

### For free users

1. Click on the update button:  
   <img src="images/mods-update-available.png" alt="Screenshot of a mod with current version in red and in parentheses">
2. Pick the file you want to download and click the "Mod manager download" button in your web browser:  
   <img src="images/nxm-mod-manager-download-button.png" width="456" alt="Screenshot of a 'Mod manager download' button on NexusMods">  
   Make sure you've registered the app as a handler for nxm links. See [above](#how-to-download-mods-with-the-mod-manager-download-buttons-in-nexusmods).
3. The mod manager will download the file to your downloads folder (usually `C:\Users\<your-name>\Downloads` or `/home/<your-name>/Downloads`).
4. After the download, it will show the regular installation dialog. If it didn't already detect that the mod had already been installed, pick "Update existing mod" at the top:  
   <img src="images/mods-update-existing-mod-tabs.png" alt="Screenshot of the 'Create new mod' and 'Update existing mod' button group">  
   And pick the mod you want to update:  
   <img src="images/mods-update-existing-mod-zfe-picked.png" alt="Screenshot of the 'Pick a mod' select dropdown">  
   Although it should usually do that on its own.
5. Once a mod is picked (or has been automatically selected for you), you'll find that the "Details" and "Installation" sections are updated:  
   <img src="images/mods-update-existing-mod-version-field.png" alt="Screenshot of the top of the details group with mod name and version filled in">
6. When you're happy with the changes, click on the "Install" button below:  
   <img src="images/mods-install-modal-install-button.png" width="205" alt="Screenshot of the 'Install' button at the bottom of the installation dialog">  
   The mod will be updated (replacing its files) and remain in the same position in the mod order.
7. Afterwards, click "Deploy mods":  
   <img src="images/mods-deploy-necessary-button.png" width="276" alt="">

### For premium users


1. Click on the update button:  
   <img src="images/mods-update-available.png" alt="Screenshot of a mod with current version in red and in parentheses">
2. If the file ID is not being tracked yet, it will show you a dialog where you can select a file to download:  
   <img src="images/mods-download-a-file-dialog.png" alt="Screenshot of a dialog asking 'Which file of ZFE do you want to download?' with a table showing three files with download buttons and a cancel button at the bottom">  
   Otherwise it will automatically select the latest update file for you.
3. Next, you can pick a CDN server. Pick one that is closest to you:  
   <img src="images/mods-download-pick-cdn.png" alt="Screenshot of dialog titled 'Pick a CDN server to download the mod' with multiple cities to choose from, for example Amsterdam and Prague">
4. The mod manager will download the file to your downloads folder (usually `C:\Users\<your-name>\Downloads` or `/home/<your-name>/Downloads`).
5. After the download, it will show the regular installation dialog. If it didn't already detect that the mod had already been installed, pick "Update existing mod" at the top:  
   <img src="images/mods-update-existing-mod-tabs.png" alt="Screenshot of the 'Create new mod' and 'Update existing mod' button group">  
   And pick the mod you want to update:  
   <img src="images/mods-update-existing-mod-zfe-picked.png" alt="Screenshot of the 'Pick a mod' select dropdown">  
   Although it should usually do that on its own.
6. Once a mod is picked (or has been automatically selected for you), you'll find that the "Details" and "Installation" sections are updated:  
   <img src="images/mods-update-existing-mod-version-field.png" alt="Screenshot of the top of the details group with mod name and version filled in">
6. When you're happy with the changes, click on the "Install" button below:  
   <img src="images/mods-install-modal-install-button.png" width="205" alt="Screenshot of the 'Install' button at the bottom of the installation dialog">  
   The mod will be updated (replacing its files) and remain in the same position in the mod order.
8. Afterwards, click "Deploy mods":  
   <img src="images/mods-deploy-necessary-button.png" width="276" alt="">

## How to change where mods are stored?

You can pick where to store mods in the [profile options](Game-Profiles).  
<img src="images/profiles-mods-path.png" width="672" alt="Screenshot of mods path text field">

If you already have mods installed, you'll have to move the folders to the new location.  
By default, it stores mods in the game installation path under "Mods".

For instance, let's say you set the profile up like so:  
Game path: `C:\Program Files (x86)\Steam\steamapps\common\Fallout76`  
Mods path: `D:\My mods\Fallout 76\Mods`

Then, you'll have to move the "Mods" folder from:
`C:\Program Files (x86)\Steam\steamapps\common\Fallout76\Mods`  
into that new path:  
`D:\My mods\Fallout 76\Mods`

Be aware that moving the mods folder to a different hard drive will likely make deployment much slower.
The mod manager will not be able to make hard links, so it will fallback to copying files. This wastes up to twice the disk space (if you enabled all mods) and take longer to do.

# More information

## Settings

<img src="images/mods-settings.png" alt="Screenshot of the 'Settings' tab in the mod manager">

### Changing the file copy methods

You can pick how the mod manager copies the mod's files.

I recommend leaving the option on hard links which is the default.
Hard links are like copies of a file that share the same contents. You cannot tell the difference between copies and hard links just by looking at the files in the file explorer,
but they waste less space and are quicker to deploy.
However this only works if (and only if) the mod files are on the same hard drive / partition as the game. This is generally the case if you haven't changed the default mods path.

Symbolic links are another option to waste less space, however, I haven't tested them yet. I do not recommend using them on Windows, as you'll have to either run the app as an administrator or turn on Developer Mode in Windows. Otherwise it will fail.

Lastly, "Copy files" is just that: Copying files. If all else fails, this is the old reliable option. Pick that if you have issues deploying mods.
Although "Make hard links" will fallback to copying files if an error occurs.

### Choosing a resource list

You can pick whether the mod manager uses `sResourceIndexFileList` or `sResourceArchive2List`:

![](images/mods-settings-resource-list-2.png)

It should automatically transfer the resources from one list to another.
If you happen to have both in your Fallout76Custom.ini, they will be merged.

If you play Fallout 76 in a language other than English and the voice over changes to English,
then you may try switchting to `sResourceIndexFileList`.