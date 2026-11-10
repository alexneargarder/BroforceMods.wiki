# Tools

### Required Tools

* [Broforce](https://store.steampowered.com/app/274190/Broforce/)
* [r2modman](https://thunderstore.io/c/broforce/p/ebkr/r2modman/) and [Unity Mod Manager](https://thunderstore.io/c/broforce/p/UMM/UMM/) (UMM)
  * r2modman installs and manages your mods and profiles from Thunderstore, and UMM loads the mods into the game.
  * The Steam guide [How to Install Mods for Broforce](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447) goes over installing both of them.
  * r2modman only supports UMM as Broforce's mod loader, and all Broforce mods have been made with UMM so far.
* A decompiler, for reading the game's code
  * Broforce doesn't have a modding API, so you'll need to look through its code to figure out what to change.
  * [dnSpyEx](https://github.com/dnSpyEx/dnSpy) only runs on Windows. [ILSpy](https://github.com/icsharpcode/ILSpy) runs on Windows, Linux and macOS.
  * Using them is covered in [Decompiling and Searching the Game's Code](https://github.com/alexneargarder/BroforceMods/wiki/Viewing-Broforce's-Code).
* Build tools
  * **Windows:** [Visual Studio 2022 Community](https://aka.ms/vs/17/release/vs_community.exe) and [.NET Framework 3.5](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net35-sp1)
    * The Visual Studio link downloads the Visual Studio 2022 installer directly, since Microsoft's main Visual Studio page offers a newer version.
    * Microsoft's .NET Framework 3.5 page has the download, or for most Windows versions, the steps to turn it on as a Windows feature.
    * Other IDEs would also work, but this wiki will assume you're using Visual Studio 2022.
    * If you'd rather not install Visual Studio, the [.NET SDK](https://dotnet.microsoft.com/en-us/download) on its own is enough to build your mod with `dotnet build "<project>.csproj"`, and `bt doctor` accepts it as your build tool. [Building on Windows and Linux](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System#building-on-windows-and-linux) covers building outside Visual Studio with `msbuild`, `dotnet build` or `make`.
  * **Linux:** [Mono](https://www.mono-project.com/download/stable/) with its `msbuild` package, and `make`
    * The Mono page has you install `mono-devel`, which doesn't include `msbuild`. Install `mono-complete` or the separate `msbuild` package from Mono's repository as well, or `mono-msbuild` on Arch.
    * If you want an IDE, [JetBrains Rider](https://www.jetbrains.com/rider/download/) runs on Linux and is free for non-commercial use. Install the [.NET SDK](https://dotnet.microsoft.com/en-us/download) as well, since Rider builds with it.

### Optional Tools

* [Broforce-Templates](https://github.com/alexneargarder/Broforce-Templates)
  * This provides the `bt` (broforce-tools) command line tool, which sets up your repo, creates mod projects, packages them for Thunderstore and installs other mods from Thunderstore. It also provides the build targets that compile your mod and install it into your r2modman profile.
  * You don't need it to make a mod, but it's recommended, since it does most of the setup for you. You can set it up by following [Using the broforce-tools Script](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script), and [The Build System](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System) explains how a build works. [Creating a Unity Mod Manager Mod for Broforce](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce) walks through setting up a mod by hand without either of them.
  * To use it you'll also need [Git](https://git-scm.com/downloads) to clone it, and [Python](https://www.python.org/downloads/) 3.9 or newer with [pipx](https://pipx.pypa.io/stable/) to install `bt`. After installing pipx, run `pipx ensurepath` to add pipx's bin folder to your `PATH`, then open a new terminal.
* [RuntimeUnityEditor](https://thunderstore.io/c/broforce/p/AlexN/Runtime_Unity_Editor/)
  * It lets you look through the scene's GameObjects and their components in game, and change their values while the game is running. You can install it through r2modman like any other mod.
  * [Debugging and Logs](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs) has more info on using it.
* [GIMP](https://www.gimp.org/)
  * For editing sprite sheets. Sprite art is covered in [Extracting Sprites and Sounds](https://github.com/alexneargarder/BroforceMods/wiki/Extracting-Sprites-and-Sounds).
* [AssetStudioMod](https://github.com/aelurum/AssetStudioMod)
  * Extracts the game's sprites and sounds, which is also covered in [Extracting Sprites and Sounds](https://github.com/alexneargarder/BroforceMods/wiki/Extracting-Sprites-and-Sounds).

# Installing Visual Studio

When installing Visual Studio 2022, be sure to check the .NET desktop development option under the Desktop & Mobile section.

![Visual Studio Installer with the .NET desktop development workload checked](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-dotnet-desktop-workload.png)

After that, install [.NET Framework 3.5](https://dotnet.microsoft.com/en-us/download/dotnet-framework/net35-sp1). Without it, .NET Framework 3.5 won't be in Visual Studio's framework list when you create your project.

The other tools should be self-explanatory to install. If you have trouble installing r2modman, Unity Mod Manager or RuntimeUnityEditor, you can look at [this guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447) for detailed installation instructions.

# Setting Up Your Profile and Repo

Install Unity Mod Manager into r2modman's Default profile if you haven't already, which the [Steam guide](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447) walks through. If your mod uses BroMaker or RocketLib, install those into the profile through r2modman as well.

If you'd rather stay in the terminal, bt can install Thunderstore packages too, which is covered under [bt install](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#bt-install).

If you're using bt, create the repo you'll keep your mods in as a new folder in the same folder as your Broforce-Templates clone. bt takes the game's DLLs for the build from a `libs` folder next to your repo, and Broforce-Templates has one. If your repo has to go somewhere else, clone [BroforceMods](https://github.com/alexneargarder/BroforceMods) next to it instead.

Then run `bt init-repo` in the repo. It writes the shared build files and `LocalBroforcePath.props`, with `BroforcePath` set to the Default profile's `UMM` folder. After that, `bt doctor` checks that everything's set up to build:

```bash
bt init-repo
bt doctor
```

[bt init-repo](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#bt-init-repo) and [bt doctor](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#bt-doctor) on the `bt` page go over what they write and check.

# Building on Linux

Visual Studio isn't available on Linux, so you build your mod from a terminal with `make`, which runs `msbuild` from Mono's `msbuild` package (`mono-msbuild` on Arch). The [Makefile wrapper](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System#makefile-wrapper) section of The Build System page goes over the details.

You can also open your mod's `.sln` in Rider and build there. A build in Rider compiles the mod and installs it into your profile the same way `make` does.

# What the Game Runs On

Broforce uses Unity 2017.4, version 2017.4.7f1 for both the Windows and Linux builds. It runs on the Mono runtime with the .NET Framework 3.5 class library (its `mscorlib` is version 2.0), so mods target .NET Framework 3.5.

A project targeting .NET Framework compiles as C# 7.3 by default. Any C# feature that needs types .NET Framework 3.5 doesn't have won't compile. For example, tuples like `(int, int)` need `System.ValueTuple`, so they don't compile on their own, and you can't use `async` / `await` either. To use two-element tuples anyway, declare a `System.ValueTuple<T1, T2>` struct in your mod with public `Item1` and `Item2` fields and a constructor that sets them. A tuple with element names, like `(int min, int max)`, also needs an attribute class called `System.Runtime.CompilerServices.TupleElementNamesAttribute` with a constructor that takes a `string[]`, and both can be `internal` as long as no public method uses a tuple. Instead of `async`, use a coroutine (`StartCoroutine` with a method that returns `IEnumerator`) for work that runs over several frames, the way the game does.

For the Unity API, you can only use what Unity 2017.4 has, which is in the [Unity 2017.4 Scripting Reference](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/). The game's own classes are covered in [Game Code Structure](https://github.com/alexneargarder/BroforceMods/wiki/Game-Code-Structure).

# IntelliSense Descriptions

Visual Studio shows a method's or field's description when you hover over it and in autocomplete, as long as the DLL you're referencing has an `.xml` documentation file with the same name next to it.

![Visual Studio tooltip showing a method's description](https://raw.githubusercontent.com/Gorzontrok/Bro-Maker/main/images/wiki/vs-intellisense-tooltip.png)

The `.xml` file needs to be next to the same copy of the DLL your project references, since you might have copies of a DLL in more than one place.

The [`libs`](https://github.com/alexneargarder/BroforceMods/tree/master/libs) folder in BroforceMods contains `.xml` files for these:
* Harmony (`0Harmony.xml`)
* `UnityModManager`
* The `UnityEngine` modules
* `Newtonsoft.Json`
* The game's own classes (`Assembly-CSharp.xml`, from Broforce-Docs)

If your project references the DLLs in `libs`, you'll get those descriptions already. If you download DLLs from `libs` by hand, download the matching `.xml` files with them.

BroMaker's and RocketLib's Thunderstore packages install `BroMakerLib.xml` and `RocketLib.xml` next to `BroMakerLib.dll` and `RocketLib.dll`. They're in `Mods\BroMaker-BroMaker\BroMakerLib\` and `Mods\RocketLib-RocketLib\RocketLib\` in your [r2modman profile](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder).

The copy in `libs` can be behind the latest one. To get the newest descriptions, or if you're referencing a different `Assembly-CSharp.dll`, like the game's own copy, download [`Assembly-CSharp.xml`](https://github.com/alexneargarder/Broforce-Docs/blob/master/Assembly-CSharp.xml) from [Broforce-Docs](https://github.com/alexneargarder/Broforce-Docs) and put it next to the DLL your project references. Broforce-Docs only covers some of the game's classes.

# Making a Custom Bro

You make custom bros with BroMaker, which has its own documentation on the [Bro-Maker wiki](https://github.com/Gorzontrok/Bro-Maker/wiki). Your bro needs [BroMaker](https://thunderstore.io/c/broforce/p/BroMaker/BroMaker/) installed in your r2modman profile, and r2modman installs RocketLib with it as a dependency. Once you've installed the tools on this page, you can continue on the Bro-Maker wiki's [Creating a New Custom Bro](https://github.com/Gorzontrok/Bro-Maker/wiki/Creating-a-New-Custom-Bro) page.

### After installing at least the Required tools, you can move on to [Creating a Unity Mod Manager mod](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce)
