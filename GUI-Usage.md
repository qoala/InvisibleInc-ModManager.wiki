
# First Time Setup

1. Open "File" > "Preferences" and verify that "Invisible Inc Install Path" points to your Invisible Inc install.
    * The default path for a Steam install of the game is selected by default.
    * If you update the install path, also update the "Mod-Cache Path" to a new "mods-cache" folder within the install path.
2. "Cache" > "Import Installed Mods" to populate the download cache with all currently installed mods.
    * Steam workshop mods will be automatically selected, once the manager has confirmed the workshop ID.
    * Non-steam mods can be manually selected for import with their current folder name.

# Common Tasks

## Updating Mods

1. "Cache" > "Download Updates" to check for and download any available updates from the Steam Workshop.
2. "Cache" > "Mark Updates For Installation" to select all downloaded updates for currently installed mods.
3. Click "Apply Changes" (bottom corner of the "Mods" page) to install the selected updates.

## Installing/Removing Mods

1. Search for mods by typing a name into the search box at the top of the "Mods" page.
2. Check or uncheck the mods, as desired.
3. Click "Apply Changes" (bottom corner of the page) to install/remove the selected mods.

## Download New Mods

1. "Cache" > "Add Workshop Mod"
2. Paste in the steam workshop URL (Example: https://steamcommunity.com/sharedfiles/filedetails/?id=2660875942) for any number of mods, one per line.
3. Click "Ok" to download the mods.
4. Returning to the main "Mods" page, search for the newly downloaded mods and click the checkbox to mark them for installation.
5. Click "Apply Changes" (bottom corner of the page) to install the selected mods.

# Configuration

## Invisible Inc Install Path

The folder containing your Invisible Inc installation. This folder should contain the `InvisibleInc` executable, a `main.lua` and most importantly, the `mods/` folder where the game looks for installed mods.

## Mod-Cache Path

The folder used by the mod manager to hold all downloaded mods.

`mods-cache/` within the install path is usually a reasonable choice.
