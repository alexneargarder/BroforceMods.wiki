Your installed mods, custom bros, DresserMod wardrobes, mod settings and UMM's log file are all in the `UMM` folder inside your r2modman profile. Broforce mods are loaded by [Unity Mod Manager](https://thunderstore.io/c/broforce/p/UMM/UMM/) (UMM), which you install through [r2modman](https://thunderstore.io/c/broforce/p/ebkr/r2modman/) from [Thunderstore](https://thunderstore.io/c/broforce/). If you're making mods, [bt install](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#bt-install) can also install UMM, BroMaker or RocketLib into your profile.

# Profile Folder Path

* **Windows:** `%APPDATA%\r2modmanPlus-local\Broforce\profiles\Default\UMM\`
* **Linux:** `~/.config/r2modmanPlus-local/Broforce/profiles/Default/UMM/`

`Default` is the name of r2modman's default profile. If you're using a different profile, replace `Default` with the profile's name. If you changed r2modman's data folder in its settings, that folder replaces `r2modmanPlus-local` in the path.

You can also get there from r2modman itself. Go to **Settings** in the left-hand menu under Other, and in the **Directories** section find **Data and profile folders**. Click **Browse** on the **Profile folder** row, then open the `UMM` folder inside. This works no matter which profile or data folder you're using.

# What's Inside

* `Mods\` is where UMM loads mods from. Each folder directly inside `Mods\` is loaded as one mod. r2modman installs a Thunderstore package into `Mods\<Author>-<PackageName>\`, and inside that is whatever folder the package contains, so the inner folder's name is up to the package. For example, `RocketLib.dll` is at `Mods\RocketLib-RocketLib\RocketLib\RocketLib.dll`, and BroMaker's DLL is in an inner folder called `BroMakerLib`, at `Mods\BroMaker-BroMaker\BroMakerLib\BroMakerLib.dll`. A mod you build or copy in yourself goes in its own folder directly inside `Mods\`, with any name, as described in [Loading Your Mod](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce#loading-your-mod).
* `BroMaker_Storage\` contains custom bros, which BroMaker loads. A bro from Thunderstore is in `BroMaker_Storage\<Author>-<PackageName>\<BroName>\`, for example `BroMaker_Storage\AlexN-Furibrosa\Furibrosa\`. That folder has the bro's `.mod.json`, its `.json`, its sprites, and its `.dll` if the bro is written in C#. The bro's package also gets a folder in `Mods\` that only has the package's own files, like its manifest, README, icon and changelog. There's no DLL or `Info.json` in it, so UMM doesn't load anything from it.
* `DM_Wardrobes\` has your wardrobes for DresserMod, which is covered in [Reskinning with DresserMod](https://github.com/alexneargarder/BroforceMods/wiki/Reskinning-with-DresserMod). A wardrobe from Thunderstore is in `DM_Wardrobes\<Author>-<PackageName>\`.
* `Config\<Id>\` contains a mod's saved settings, as described under [Settings](https://github.com/alexneargarder/BroforceMods/wiki/Unity-Mod-Manager-Reference#settings) on the Unity Mod Manager Reference.
* `Core\` is UMM itself. `Core\Log.txt` is UMM's log file, and [Debugging and Logs](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs) goes over reading it.

# Making a Custom Bro

If you're making your own bro, its files go in a folder in `BroMaker_Storage\`. The Bro-Maker wiki's [Creating a New Custom Bro](https://github.com/Gorzontrok/Bro-Maker/wiki/Creating-a-New-Custom-Bro) page covers setting up a bro project.
