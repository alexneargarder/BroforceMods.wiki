Every C# mod and bro project that [bt create](Using-the-broforce-tools-Script#bt-create) makes imports `Scripts/BroforceModBuild.targets` from its repo. With it, building a project also installs it into your game, so you never have to copy the DLL into the mods folder yourself. A `json-bro` project has no `.csproj`, so it isn't built at all. To try one in the game, copy its folder into the `BroMaker_Storage` folder next to your `Mods` folder.

# Overview

When you [build a project](#what-a-build-does), the build compiles it, closes Broforce if it's running, and installs it into `Mods/<Name>/` if it's a mod or `BroMaker_Storage/<Name>/` if it's a bro. It can also [start the game](#build-options) once it's installed, with your r2modman profile's mods if you use r2modman.

The one file you set up is [LocalBroforcePath.props](#localbroforcepathprops), which tells the build where your game is. [bt init-repo](Using-the-broforce-tools-Script#bt-init-repo) writes it for you.

It works the same whichever way you build. On Windows that's [Visual Studio](#visual-studio-2022), [msbuild](#msbuild-on-windows) or [dotnet build](#only-the-net-sdk). On Linux you run `make <target>` from the [Makefile wrapper](#makefile-wrapper), or [Mono's msbuild](#linux).

# What a build does

When you build a project, these steps run in order:

1. The project compiles. If that fails, nothing else happens.
2. On Windows, the build closes Broforce if it's running.
3. The DLL is copied into the project's `_ModContent` folder.
4. Everything in `_ModContent` is installed into the game. A project whose `_ModContent` has an `Info.json` is a mod and goes in `<BroforcePath>/Mods/<Name>/`. One with a `.mod.json` is a bro and goes in `<BroforcePath>/BroMaker_Storage/<Name>/`.
5. On Linux, the build closes Broforce if it's running.
6. If you've turned on `LaunchBroforceOnBuild`, the build starts Broforce through Steam. If `BroforcePath` is in an r2modman profile, the game starts with that profile's mods, the same as it does from r2modman's Start modded button.

`<Name>` is the project name, unless the `.csproj` sets `InstallFolderName`. `BroforcePath` is the folder your mods install into, which you set in [LocalBroforcePath.props](#localbroforcepathprops). A `_ModContent` folder with neither file fails the build with "Could not determine project type". The build looks for the folder named `_ModContent`. If your project's metadata folder has another name, such as `_Mod`, set `<ModContentFolder>` to it in the `.csproj`. bt itself works with any name, since it finds the folder by looking for `Info.json` or a `.mod.json`.

Closing the game is on by default (`CloseBroforceOnBuild`), since a running game keeps using the old DLL. If you turn it off and Broforce is running, the build tells you the game still has the previous build until you restart it. The build looks for `Broforce_beta.exe` on Windows, and on Linux for the native game or `Broforce_beta.exe` running under Proton. When the build runs inside a Claude Code session (the `CLAUDECODE` environment variable is set), it never closes or launches the game, and `make LAUNCH=yes` doesn't change that.

To start the game with an r2modman profile's mods, the build first copies the profile's loader files into the game folder. That's everything in the profile folder except `mods.yml`, `UMM` and `_state`. Then it launches the game through Steam with the arguments that make it load the profile's Unity Mod Manager, and adds your `LaunchArgs` after them. Under Proton it also sets the `winhttp` DLL override in the game's Proton prefix. Any other `BroforcePath` gets a plain Steam launch with `LaunchArgs` as the game's arguments.

On Linux the build goes by Broforce's Steam launch options when it launches a profile, like r2modman does. If they run the Flatpak r2modman's `web_start_wrapper.sh`, the build writes its arguments to the `wrapper_args.txt` next to that wrapper, which is where the wrapper reads them from, and then starts the game through Steam. If they run r2modman's `linux_wrapper.sh`, the build passes the arguments on Steam's command line. Under Proton the game still launches with neither of them. The native game needs one of them to load the profile's mods, so without one the build warns `BRO0016` and doesn't launch anything. To fix that, set Broforce's launch options in Steam to the line r2modman's Linux setup page gives, which the warning also names. That's `"<folder>/linux_wrapper.sh" %command%`, with `<folder>` the full path of the folder your `profiles` folder is in, which is `~/.config/r2modmanPlus-local/Broforce` by default. The Flatpak r2modman's line runs its `web_start_wrapper.sh` instead.

When the build installs over an earlier build, it removes the files the earlier build installed that aren't in `_ModContent` any more. Files it didn't install, like a settings file your mod saves in its folder, are left alone.

The same mod or bro can also be installed in another folder. For a mod that means another folder in `Mods` with the same `Id` in its `Info.json`. UMM only loads the first of those it reads and skips the other with `Id '<Id>' already uses another mod.` in the log, so the game might be running the Thunderstore copy instead of your build. For a bro it means another folder in `BroMaker_Storage` with the same `.mod.json` file name, and BroMaker loads both of them. The build removes that folder when the build system installed it. Otherwise it leaves it and warns `BRO0014`. You'll see that warning if the Thunderstore release of your mod is also installed through r2modman. Uninstall it in r2modman while you work on the mod.

When a project references RocketLib or BroMakerLib and the build can't find the DLL, you get warning `BRO0002` or `BRO0001`, and `BRO0003` when `LibPath` doesn't exist. The compile usually fails after them with missing references, so fix the path the warning names first. If the build installs your project but can't launch a profile, it warns `BRO0016` and the build still succeeds. You get that when it can't find or start Steam, can't find the game folder, or can't copy the profile's files into the game folder, which can happen while Broforce is running. On Linux it also warns when the profile doesn't have Unity Mod Manager installed, or when the native game's Steam launch options don't run one of r2modman's wrappers or the build can't read them. You get it too when the wrapper is from a different r2modman install than your profile, because the wrapper would run that install's profile with the same name. The build checks that for `linux_wrapper.sh`, and for `web_start_wrapper.sh` with the native game. A space in the profile's path only gets the warning when the build passes the arguments on Steam's command line, which it does with `linux_wrapper.sh` or under Proton with no wrapper. Steam splits those arguments at spaces. The message says what to fix, which is usually setting `SteamPath`, `BroforceGamePath` or Broforce's launch options in Steam.

Before a build installs into `BroforcePath`, it warns `BRO0020` when:

* no props file, command line setting or environment variable sets `BroforcePath`, so it installs into the [Steam default](#broforcepath)
* the `BroforcePath` you set doesn't exist, so the install creates it
* `BroforcePath` is an r2modman profile's `UMM` folder (`.../profiles/<name>/UMM`) without Unity Mod Manager (`Core/UnityModManager.dll` is missing), so the game won't load your build from it

The `BRO0001`, `BRO0002`, `BRO0003` and `BRO0020` warnings, and the error `make` prints when it can't find MSBuild, end with a link to the [setup guide](https://github.com/alexneargarder/Broforce-Templates/blob/master/ONBOARDING.md).

To build without installing, closing or launching anything, pass `-p:SkipInstall=true` to `msbuild`, or use `INSTALL=no` with the [Makefile wrapper](#makefile-wrapper).

# LocalBroforcePath.props

`LocalBroforcePath.props` is at the root of your repo and tells the build where your game is. It's different on every machine, so `.gitignore` leaves it out of git.

[bt init-repo](Using-the-broforce-tools-Script#bt-init-repo) writes it, and [bt create](Using-the-broforce-tools-Script#bt-create) can too. To write it yourself, copy `LocalBroforcePath.example.props` from the root of your repo to `LocalBroforcePath.props` and change `BroforcePath`. You can also see the example in Broforce-Templates, at [Scripts/LocalBroforcePath.example.props](https://github.com/Broforce-Modding/Broforce-Templates/blob/master/Scripts/LocalBroforcePath.example.props). It has the other settings commented out, and the sections below explain what each one means. Every build option is in it with its default value, and the `BroMakerLibPath` and `RocketLibPath` lines show a path to a DLL you built yourself, not the default.

## BroforcePath

`BroforcePath` is the folder your game's `Mods` folder is in. If you use r2modman, that's the `UMM` folder of the profile you test in:

* **Windows:** `C:/Users/YourName/AppData/Roaming/r2modmanPlus-local/Broforce/profiles/Default/UMM`
* **Linux:** `$(HOME)/.config/r2modmanPlus-local/Broforce/profiles/Default/UMM`

For another profile, replace `Default` with its name. [Finding the Mods Folder](Finding-the-Mods-Folder) shows how to get to it from r2modman.

When `BroforcePath` is a profile's `UMM` folder, [launching from the build](#what-a-build-does) starts the game with that profile's mods. The build treats `BroforcePath` as a profile when the folder above it has a `mods.yml` in it.

If you installed Unity Mod Manager into the game without r2modman, use the game's Steam install folder, such as `C:/Program Files (x86)/Steam/steamapps/common/Broforce`. That's also what the build uses when nothing sets `BroforcePath`, or `$(HOME)/.steam/steam/steamapps/common/Broforce` on Linux. Forward slashes work on Windows too. When the build uses the Steam folder because nothing sets `BroforcePath`, it warns `BRO0020` before installing there, which [What a build does](#what-a-build-does) covers.

## LibPath

`LibPath` is the folder with the game and Unity DLLs your project compiles against, such as `Assembly-CSharp.dll`, `UnityEngine.dll` and `UnityModManager.dll`. Both [BroforceMods](https://github.com/alexneargarder/BroforceMods) and [Broforce-Templates](https://github.com/Broforce-Modding/Broforce-Templates) have them in their `libs` folder, and their own projects compile against that folder.

By default the build uses `BroforceMods/libs` in the folder your repo is in (or in the folder with your `BroforceGlobal.props`, if you have one), so cloning BroforceMods next to your repo is enough. When bt writes `LocalBroforcePath.props` it can also set `LibPath` for you, as [bt init-repo](Using-the-broforce-tools-Script#bt-init-repo) describes.

A Developer PowerShell for Visual Studio sets an environment variable called `LIBPATH`, and MSBuild would read it as `LibPath`. The build ignores a `LibPath` that's the same as that variable, so the default still works there.

## RocketLibPath and BroMakerLibPath

`RocketLibPath` and `BroMakerLibPath` are the DLLs a project that references RocketLib or BroMakerLib compiles against. You don't normally set them, since the build finds them in your game's `Mods` folder. For RocketLib it tries these in order:

1. `<BroforcePath>/Mods/RocketLib/RocketLib.dll`, where a RocketLib you built from source installs itself
2. a `RocketLib.dll` in any folder directly inside `<BroforcePath>/Mods/RocketLib-RocketLib/`, which is where r2modman and `bt install` put the Thunderstore package (`Mods/RocketLib-RocketLib/RocketLib/RocketLib.dll`)

If neither exists, `RocketLibPath` stays at the first path and the build warns `BRO0002`. BroMakerLib works the same way with `Mods/BroMaker/BroMakerLib.dll` and `Mods/BroMaker-BroMaker/<folder>/BroMakerLib.dll`, and warns `BRO0001`. So installing the library into your profile through r2modman is usually all you need.

To build against a specific DLL instead, such as one you built from source in another repo, set the path:

```xml
<RocketLibPath>$(MSBuildThisFileDirectory)../RocketLib/RocketLib/_ModContent/RocketLib.dll</RocketLibPath>
```

## Build options

These go in `LocalBroforcePath.props` or `BroforceGlobal.props` as well:

| Property | Default | What it does |
| --- | --- | --- |
| `CloseBroforceOnBuild` | `true` | Closes the game when a build installs |
| `LaunchBroforceOnBuild` | `false` | Starts the game through Steam after the install. With an r2modman profile, it [starts with that profile's mods](#what-a-build-does) |
| `LaunchArgs` | (empty) | Arguments to start the game with when the build launches it |
| `SteamPath` | (found automatically) | The Steam folder for an r2modman profile launch. Nothing else uses it |
| `BroforceGamePath` | (found automatically) | The game's install folder, which an r2modman profile launch copies the profile's loader files into. Only that launch uses it |
| `UseHardLinksForInstall` | `false` | Windows only. Hard-links the files into the install folder |
| `VerboseBuildOutput` | `false` | Prints the project type, the install folder and what the build did |
| `SkipInstall` | `false` | Builds without installing, closing or launching the game |

## BroforceGlobal.props

If you have several repos, you can put the settings they share in a `BroforceGlobal.props` in the folder that holds them. Start from `Scripts/BroforceGlobal.example.props` in Broforce-Templates. It takes the same settings as `LocalBroforcePath.props`.

The build looks for the nearest `BroforceGlobal.props` and the nearest `LocalBroforcePath.props` above the repo's `Scripts` folder. It imports `BroforceGlobal.props` first and `LocalBroforcePath.props` second, so a setting in a repo's `LocalBroforcePath.props` wins. Don't import `BroforceGlobal.props` from `LocalBroforcePath.props` yourself, since the build already does and a second import warns `MSB4011` on every build.

`bt init-repo` always writes `BroforcePath` into the `LocalBroforcePath.props` it creates. If you set `BroforcePath` in `BroforceGlobal.props`, delete that line from the repo's file or it overrides yours.

You can also put two more files next to `BroforceGlobal.props` for the repos below it. `BroforceGlobal.targets` is imported at the very end of `BroforceModBuild.targets`, so it can override properties and replace targets. `BroforceGlobal.mk` is included by `Makefile.common` after it sets its flags, so it can add to them and add make targets. bt's own commands don't read `BroforceGlobal.targets`, as [How bt reads your props files](Using-the-broforce-tools-Script#how-bt-reads-your-props-files) explains.

# Building on Windows and Linux

## Visual Studio 2022

Open `<Name>/<Name>.sln` and use **Build > Build Solution**. You'll need the .NET desktop development workload and .NET Framework 3.5 installed, which [Setting Up a Development Environment](Setting-Up-a-Development-Environment) covers. Without .NET Framework 3.5, Visual Studio won't load the project and offers to retarget it to a newer framework instead. The project also gets the .NET Framework 3.5 reference assemblies from the `Microsoft.NETFramework.ReferenceAssemblies.net35` NuGet package, and that package lets `dotnet build` and `msbuild -restore` build it without .NET Framework 3.5 installed.

## msbuild on Windows

MSBuild doesn't restore NuGet packages unless you tell it to, so pass `-restore`:

```bash
msbuild -restore "My Mod/My Mod/My Mod.csproj"
```

Without it the build fails with `MSB3644` and `MSB3645`, because the .NET Framework 3.5 reference assemblies were never downloaded. Visual Studio's `msbuild` isn't on your PATH in a normal terminal, so run it from a Developer PowerShell for VS, or add its folder to PATH. Visual Studio's Build Tools work too.

## Only the .NET SDK

If you have the .NET SDK and no Visual Studio, use `dotnet build`, which restores on its own:

```bash
dotnet build "My Mod/My Mod/My Mod.csproj"
```

For the Makefile wrapper, pass `MSBUILD="dotnet msbuild -restore"`, as in `make my-mod MSBUILD="dotnet msbuild -restore"`.

## Linux

On Linux you build with Mono's `msbuild`, which compiles against Mono's own .NET 2.0 reference assemblies, so there's nothing to restore:

```bash
make my-mod
msbuild "My Mod/My Mod/My Mod.csproj"
```

## WSL

`make` in WSL builds with Visual Studio's MSBuild on the Windows side, and adds `-restore` for you. It uses `C:\Program Files\Microsoft Visual Studio\2022\Community\MSBuild\Current\Bin\MSBuild.exe`. If you have another edition, set `MSBUILD` to your `MSBuild.exe` as WSL sees it.

# Makefile wrapper

If you use Visual Studio you don't need this. It's for building from a terminal, or from an editor without a solution build like VS Code. `bt init-repo` writes a `Makefile` like this in your repo:

```makefile
PROJECT_NAME := MyMods
AUTO_DISCOVER := 1

include Scripts/Makefile.common
```

You need `make` and a POSIX shell. On Windows, run it from Git Bash or MSYS2, with `msbuild` on your PATH. Every build is a Release build, and on Windows and WSL `make` adds `-restore`.

These are the targets:

| Target | What it does |
| --- | --- |
| `make` or `make help` | Lists the targets, the projects and the options |
| `make build` | Builds every project |
| `make <project>` | Builds one project. The target is the project name in lowercase with spaces turned into `-`, so `My Mod` is `make my-mod` |
| `make build-no-launch` | Builds every project without closing or launching the game |
| `make clean` | Deletes the build output |
| `make rebuild` | Runs `clean`, then `build` |
| `make cleanup` | Runs ReSharper's code cleanup on the code, with the settings in `Scripts/BroforceMods.DotSettings` and `.editorconfig`. It needs `PROJECT=<target>`, such as `PROJECT=my-mod`, or `ALL=1` |
| `make cleanup-changed` | Runs the cleanup on the lines you've changed and haven't committed |

The cleanup splits a C# line longer than 180 columns, joins a line you split early when it fits on one, rewraps doc comment text to that width as measured on a member of a top-level type, and moves a `///` line that's indented differently from the code to the code's level. Lines you start with `- ` in a doc comment are joined into one paragraph, so write a list as `<list type="bullet">` with an `<item><description>` for each entry. `make cleanup-changed` keeps only its changes to your changed lines, but when one of them is in a doc comment, it keeps the cleanup's changes to that whole doc comment.

The two cleanup targets need JetBrains' `jb` tool, which you install with `dotnet tool install -g JetBrains.ReSharper.GlobalTools`. On WSL, run that in PowerShell or cmd, not inside WSL, and WSL finds `jb.exe` on the Windows PATH. When you build several projects at once, like `make build` or `make my-mod my-bro`, the game is launched once at the end.

These are the options you can add to a target:

| Option | What it does |
| --- | --- |
| `LAUNCH=yes` | Closes the game and launches it after the install |
| `LAUNCH=no` | Doesn't close or launch the game |
| `INSTALL=no` | Builds without installing, closing or launching the game |
| `LAUNCH_ARGS="..."` | Arguments to start the game with |
| `MSBUILD=...` | The MSBuild to use, as a path or a command such as `MSBUILD="dotnet msbuild -restore"` |
| `EXCLUDE=<project>` | Skips a project |
| `PROJECT=<target>` | The project for `make cleanup` and `make cleanup-changed` |
| `ALL=1` | Lets `make cleanup` run on every project |
| `BASE=<branch>` | Makes `make cleanup-changed` take every change since your branch left `<branch>`, committed ones too |

Without `LAUNCH`, the `CloseBroforceOnBuild` and `LaunchBroforceOnBuild` settings from your props files decide.

`AUTO_DISCOVER := 1` builds every project at `<Name>/<Name>/<Name>.csproj` or `<Name>/<Name>.csproj`. To leave projects out, add `override EXCLUDE += <project>` before the `include` line. A `Makefile` can set one of these in its place:

* `SOLUTION := <path>` builds one `.sln` or `.csproj`. A library repo with one solution can also set `COMPAT_PROJECT` to get a `make compat-check` target that runs [bt compat-check](Using-the-broforce-tools-Script#bt-compat-check)
* `PROJECTS := <target>=<path> ...` lists the projects and their make targets yourself
* `CUSTOM_BUILD := 1` lets you write your own `build`, `clean` and `rebuild` targets

`make compat-check` builds the library without installing, closing or launching anything, then runs [bt compat-check](Using-the-broforce-tools-Script#bt-compat-check). `CORPUS=`, `WITH=` and `LIBS=` are passed through as bt's `--corpus`, `--with` and `--libs`, which that section explains. `CORPUS` and `WITH` take several paths separated by commas, as in `make compat-check WITH=path/to/RocketLib.dll,path/to/dnlib.dll`.

The [BroforceMods Makefile](https://github.com/alexneargarder/BroforceMods/blob/master/Makefile) is a working example.

# Build file revisions

These files in your repo come from Broforce-Templates:

* `Scripts/BroforceModBuild.targets`
* `Scripts/Makefile.common`
* `Scripts/BroforceMods.DotSettings`
* `LocalBroforcePath.example.props`
* `.editorconfig`

Each one has a `Revision:` comment near the top, like `<!-- Revision: 1 -->` or `# Revision: 1`, and the number goes up whenever the file changes in Broforce-Templates. [bt doctor](Using-the-broforce-tools-Script#bt-doctor) tells you when your copy differs from bt's, and [bt update-build-files](Using-the-broforce-tools-Script#bt-update-build-files) updates it by the revision rules described there.

Updating a file you've edited throws your edit away. So leave these files as they are, and put a repo's settings in its `LocalBroforcePath.props` or `Makefile`, and your machine's in `BroforceGlobal.props`, `BroforceGlobal.targets` or `BroforceGlobal.mk`.
