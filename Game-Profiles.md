Game profiles allow you to manage multiple game installations more easily and tailor settings to your needs.

**Game profiles determine...**

- which \*.ini files are edited,
- where mods are installed,
- and how the game is launched.

## How to switch profiles?

To edit or select a different profile, click on the game edition in the lower left corner:  
<img src="images/profiles-button.png" width="218" alt="Screenshot of the profile button">

Then you'll see this:  
<img src="images/profiles-view.png" width="745" alt="Screenshot of the profiles view">

From here, you can click on a profile to select it.

After selecting it, you can edit or delete the profile.

You may also rearrange the profiles as you see fit.

## How to configure profiles?

Select a profile and click the pen button ("Edit profile").  
<img src="images/profiles-edit-button.png" width="139" alt="Screenshot of pen button titled 'Edit profile'">

Then you'll see this:  
<img src="images/profiles-edit-modal.png" width="714" alt="Screenshot of profile edit dialog">

Here, you can make any changes you need.

Click on the "Save" at the bottom to save any changes and reload the profile.
<img src="images/profiles-save-button.png" width="714" alt="Screenshot of the big 'Save' button">

Note that closing the dialog without clicking "Save" will revoke any changes.

If you check `Advanced options`, then...  
<img src="images/profiles-advanced-options.png" width="714" alt="Screenshot of the Advanced options expanded">

you expand them and get more options tailor the profile to your needs. Here's a detailed explanation of every option:

- **Game edition:** This is essentially a preset. It changes the icon that's displayed, the \*.ini prefix, executable, and launch URL.
- **Game path:** Points to where the game is installed (same folder where the \*.exe file is). Required if you want to start the \*.exe or install mods.
- **Mods path:** Points to where the mods will be stored. Defaults to the game path + `\Mods`. See also: [How to change where mods are stored?](Mod-Manager-Guide#how-to-change-where-mods-are-stored)
- **Launch options:**
  - Launch via Steam / Xbox: This will start the game as if you click on "Play" in Steam or the Xbox app.
  - Run executable directly: This will start the game as if you double-click the Fallout76.exe. Doesn't work with the Xbox edition or on Linux.
- **Advanced options:**
  - **\*.ini prefix:** Prefix of the \*.ini files. Default would be "Fallout76" or "Project76".<br>The tool uses this to locate the \*.ini files: "{prefix}.ini", "{prefix}Prefs.ini", and "{prefix}Custom.ini"
  - **\*.ini path:** The location at which the \*.ini files are stored. Default is `%UserProfile%\Documents\My Games\Fallout 76`
  - **Executable:** The name of the executable. Default would be "Fallout76.exe" or "Project76_GamePass.exe".
  - **Parameters:** When you set the launch option to run the executable directly, it will pass these parameters to it. Default: Empty
  - **Launch URL:** When you set the launch option to use Steam / Xbox, it will open this link. Example: "steam://run/1151340"
