Broforce mods are loaded by [Unity Mod Manager (UMM)](https://thunderstore.io/c/broforce/p/UMM/UMM/), installed through [r2modman](https://thunderstore.io/c/broforce/p/ebkr/r2modman/) and [Thunderstore](https://thunderstore.io/c/broforce/). Installed mods and UMM's log file are both inside your r2modman profile's `UMM` folder.

# Profile Folder Path

The `UMM` folder is located at:

* **Windows:** `%APPDATA%\r2modmanPlus-local\Broforce\profiles\Default\UMM\`
* **Linux:** `~/.config/r2modmanPlus-local/Broforce/profiles/Default/UMM/`

You can also get there from r2modman itself: open its settings, click the **Browse profile folder** button, and open the `UMM` subfolder inside.

![Browse profile folder button in r2modman settings](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/r2modman-browse-profile-folder.png)

# What's Inside

Inside the `UMM\` folder you'll find:

* `Mods\`: contains one folder per installed mod. Thunderstore namespaces the folder names, so a mod published by `Author` as `MyMod` is installed to `Mods\Author-MyMod\MyMod\`. For example, `RocketLib.dll` is at `Mods\RocketLib-RocketLib\RocketLib\RocketLib.dll`.
* `Core\Log.txt`: the UMM log file.
