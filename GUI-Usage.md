![image](https://user-images.githubusercontent.com/512290/204663857-9a0c2331-0dee-430a-96fe-d77293033cf7.png)

# First Time Setup

The mod manager automatically checks for the following steps on startup.

1. Find your installation of "Invisible, Inc."
    * The mod manager initially checks the default Steam install location, opening the Preferences dialog if that fails.
    * See [Configuration: Invisible Inc Install Path](#invisible-inc-install-path)
2. Import your currently installed mods to the mod manager's download cache.
    * Later, accessible as "Cache" > "Import Installed Mods".
    * If you manually installed mods with folder names that don't match the default Steam folder names, you may need to specify the corresponding Steam workshop URLs (Example: https://steamcommunity.com/sharedfiles/filedetails/?id=2660875942).
    * Steam workshop mods will be automatically selected, once the mod manager has confirmed the workshop ID.
    * Non-Steam mods can be manually selected for import with their current folder name.

# Common Tasks

## Updating Mods

1. "Cache" > "Download Updates" to check for and download any available updates from the Steam Workshop.
2. "Cache" > "Mark Updates For Installation" to select all downloaded updates for currently installed mods.
3. Click "Apply Changes" (bottom corner of the "Mods" page) to install the selected updates.

## Installing/Removing Mods

1. Search for mods by typing a name into the search box at the top of the "Mods" page.
2. Check or uncheck the mods, as desired.
3. Edit the "Target Alias" column as necessary, if customizing the installed folder names. (Example: Installing Programs Extended as `pe` instead of `workshop-555765765`, as in the screenshot)
4. Click "Apply Changes" (bottom corner of the page) to install/remove the selected mods.

## Download New Mods

1. "Cache" > "Add Workshop Mod"
2. Paste in the Steam workshop URL (Example: https://steamcommunity.com/sharedfiles/filedetails/?id=2660875942) for any number of mods, one per line.
3. Click "Ok" to download the mods.
4. Returning to the main "Mods" page, search for the newly downloaded mods and click the checkbox to mark them for installation.
5. Click "Apply Changes" (bottom corner of the page) to install the selected mods.

# Configuration

## Invisible Inc Install Path

The folder containing your Invisible Inc installation. This folder should contain the `InvisibleInc` executable, a `main.lua` and most importantly, the `mods/` folder where the game looks for installed mods.

## Mod-Cache Path

The folder used by the mod manager to hold all downloaded mods.

`mods-cache/` within the install path is the default.
