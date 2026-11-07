# Tools
### Required Tools
* [A copy of Broforce](https://store.steampowered.com/app/274190/Broforce/)
* [Unity Mod Manager](https://thunderstore.io/c/broforce/p/UMM/UMM/) (install via [r2modman](https://thunderstore.io/c/broforce/p/ebkr/r2modman/))
  * This is used for loading and managing the mods. Other Unity mod-loaders such as BepInEx would also probably work, but all Broforce mods have been made with UMM so far, so I wouldn't recommend using anything else. See [this guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447) if you have trouble installing it.
* [Visual Studio 2022](https://visualstudio.microsoft.com/vs/)
  * Visual Studio 2019 or other IDEs would also work, but this wiki will assume you're using Visual Studio 2022
* [.NET Framework 3.5 SP1](https://dotnet.microsoft.com/en-us/download/visual-studio-sdks)
* [dnSpy](https://github.com/dnSpy/dnSpy)

### Optional (but recommended) Tools
* [RuntimeUnityEditor](https://github.com/ManlyMarco/RuntimeUnityEditor)
  * This is a very useful tool for debugging Unity game objects in game. It is installed the same way [normal mods for Broforce are installed](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447). See [this wiki page](https://github.com/Gorzontrok/Bro-Maker/wiki/Debugging) to see how to use it in-game.
* [GitHub](https://github.com/)
  * I would recommend using Git or at least form of source control.
* [Asset Studio](https://github.com/Perfare/AssetStudio)
  * This tool can help with extracting assets such as sprites or sounds from the game.
* [Broforce-Templates](https://github.com/alexneargarder/Broforce-Templates)
  * Provides the `bt` CLI for creating new mod projects and packaging for Thunderstore, plus the `BroforceModBuild.targets` build system that compiles your mod and installs it to the game on every build. See [[Using the broforce-tools Script]] for setup and usage, and [The Build System](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System) for how a build works.

# Installation
When installing Visual Studio 2022, be sure to check the .NET desktop development option under the Desktop & Mobile section.

The other tools should be self-explanatory to install. If you have trouble installing Unity Mod Manager or RuntimeUnityEditor, you can look at [this guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447) for detailed installation instructions.

### After installing at least the Required tools, you can move on to [Creating a Unity Mod Manager mod](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce)