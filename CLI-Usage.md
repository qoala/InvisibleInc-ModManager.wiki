# Configuration

Verify that the default configs make sense for your system.

```
iimodman-cli config list
```

* `core.installPath`: The location of the Invisible Inc installation. This should be the folder containing the
  executable and a `mods/` folder.
* `core.localPath`: The location of Invisible Inc save and log files.
* `core.cachePath`: The location where II Mod Manager will store downloaded mods.
  (default: `${core.installPath}/mods-cache`)

These can be updated as follows

```
iimodman-cli config set core.installPath '/path/to/InvisibleInc'
```

# Downloading Mods

If your mods are currently managed automatically by Invisible Inc's built-in "Refresh Mods" button, the following command will import all currently installed mods into the cache.

```
iimodman-cli cache add-installed
```

Otherwise, the following will register and download the specified mods into the cache. This example adds both [Sim Constructor (`id=580661011`)](https://steamcommunity.com/sharedfiles/filedetails/?id=580661011) and [Generation Options + (`id=588953061`)](https://steamcommunity.com/sharedfiles/filedetails/?id=588953061)

```
iimodman-cli cache add -m workshop-580661011 -m workshop-588953061
iimodman-cli cache update -m workshop-580661011 -m workshop-588953061
```

# Updating Mods

Download updates for all currently downloaded mods, only updating the cache.
```
iimodman-cli cache update
```

Download updates for all currently installed mods, then update the installed mods.
```
iimodman-cli cache update --installed
iimodman-cli mods sync
```

# Installing Mods

Mods can be individually installed or removed with the following:
```
iimodman-cli mods add -m workshop-580661011
iimodman-cli mods remove -m workshop-580661011
```

Use `iimodman-cli cache list` and `iimodman-cli mods list` to check currently downloaded and currently installed mods, respectively.

## Mod-Spec Files

More convenient is to maintain a mod-spec file describing the set of mods to install.


If the following lines were in `mods-core.txt`,
```
# Core functional mods
workshop-1199082324::::Items Evacuation
workshop-1307993605::::Escorts Fixed
workshop-1631664146::::Mod Preset Saver
workshop-1726256652::::Disguise Fix
workshop-1745350836::::Function Library
workshop-2125542146::::Tactical Lamp View
workshop-2151835746::::Community Bug Fixes
workshop-580661011::::Sim Constructor
workshop-581951281::::UI Tweaks
workshop-588953061::::Generation Options+

# Core cosmetic mods
workshop-606780411::::Archived portraits
workshop-1257292211::::Tactical View Toggle
workshop-1354192567::::+ Loading Screens
workshop-1410214921::::Additional Banter
workshop-1568558050::::Tweaked Portraits
workshop-1658929029::::Talkative Agents
workshop-1936023785::::More Menu Art
workshop-2178857927::::Scrolling Daemons
```

Then the following command will install all mods declared by the file, while removing any other mods that weren't declared.
```
iimodman-cli mods sync -s mods-core.txt
```

### Mod-Spec Format

Blank lines and comments (lines starting with `#`) are ignored.

* The first part of each line is the mod ID as registered to the cache.
* The last part of each line is the name of the mod. This is only for human-readability when modifying mod-spec files. It is not used when II Mod Manager reads a mod-spec file.

### Create Mod-Spec Files

Generate a file with mod-spec lines for all currently downloaded mods
```
iimodman-cli cache list --spec >mods-all.txt
```

Generate a file with mod-spec lines for the currently installed mods.
```
iimodman-cli cache list --spec >mods-installed.txt
```

Generate a file with mod-spec lines for the currently installed mods, including the currently installed versions.
Can be used to reinstall exactly the same version of mods, as long as those versions remain in the cache. (TODO: when cache cleaning is implemented, also implement a way to pin versions)
```
iimodman-cli cache list --spec-full >mods-installed-versions.txt
```