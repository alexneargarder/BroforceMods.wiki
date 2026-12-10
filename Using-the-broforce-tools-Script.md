> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

The [Broforce-Templates](https://github.com/alexneargarder/Broforce-Templates) repo provides the broforce-tools command line tool, `bt`. The overview below covers what you use it for, and the rest of the page goes through each command and its options.

# Overview

This is the order you'll usually use it in:

1. Set up your repo once with [bt init-repo](#bt-init-repo), then run [bt doctor](#bt-doctor) to check that it's set up to build.
2. Create a mod or bro project from a template with [bt create](#bt-create).
3. Build it, which [The Build System](The-Build-System) page covers. bt doesn't build anything itself.
4. While you test, [bt log](#bt-log) prints the Unity Mod Manager log.
5. To release it on Thunderstore, [bt init-thunderstore](#bt-init-thunderstore) sets up the project's Thunderstore files and [bt package](#bt-package) makes the zip you upload.

The other commands find and install mods from Thunderstore ([bt search](#bt-search), [bt install](#bt-install)), keep track of your releases ([bt changelog](#bt-changelog), [bt unreleased](#bt-unreleased), [bt list](#bt-list), [bt deps](#bt-deps)), and check which published mods a change to RocketLib or BroMakerLib would break ([bt compat-check](#bt-compat-check)). For scripts, several commands can print JSON with `--json`, which [Scripting with bt](#scripting-with-bt) covers.

# Installing bt

The Broforce-Templates README covers [installing bt](https://github.com/Broforce-Modding/Broforce-Templates#installation) with pipx or on NixOS, updating it, and tab completion.

Running `bt` with no command opens a menu with the most common commands. `bt --help` lists all of them, and `bt <command> --help` lists a command's options. `bt --version` prints the version.

# Configuration

bt keeps its settings in a JSON file:

* **Windows:** `%APPDATA%\broforce-tools\config.json`
* **Linux:** `~/.config/broforce-tools/config.json`

You usually don't need to set anything before your first `bt init-repo`, since it sets `repos_parent` and registers the repo for you. If you want to set things up first, `bt config init` asks for each setting in turn:

```bash
bt config init
```

Or set values one at a time:

```bash
bt config set repos_parent D:/GitHub
bt config add-repo BroforceMods
bt config set defaults.namespace YourName
bt config set defaults.website_url https://github.com/yourname/your-repo
```

These are the config commands:

| Command | What it does |
| --- | --- |
| `bt config show` | Prints the config file's path and contents |
| `bt config path` | Prints the config file's path |
| `bt config edit` | Opens the config file in `$EDITOR` |
| `bt config set <key> <value>` | Sets a value. An empty string clears it |
| `bt config add-repo [name or path]` | Registers a repo. With no argument it uses the repo you're in |
| `bt config remove-repo <name or path>` | Unregisters a repo |
| `bt config init` | Asks for each setting and writes a new config |

These are the keys `bt config set` accepts:

* `repos_parent`: the folder that holds your repos.
* `release_dir`: a folder that `bt package` copies every new zip into, as well as leaving it in the project's release folder. It deletes the older zips of that package there first, so the folder only has the latest zip of each package.
* `templates_dir`: your Broforce-Templates checkout, if bt can't find it on its own.
* `defaults.namespace`: your Thunderstore namespace. `bt create` uses it as the author and `bt init-thunderstore` uses it as the namespace when you don't pass one.
* `defaults.website_url`: the website URL `bt init-thunderstore` puts in `manifest.json` when you don't pass one.

On WSL, a Windows path you give one of the path keys, like `C:/GitHub`, is saved as `/mnt/c/GitHub`.

The file also holds `repos`, the list of registered repos, and `ignore`, which maps a repo name to a list of project names bt should skip. `bt config add-repo` and `bt config remove-repo` change `repos`, and you edit `ignore` by hand. A config looks like this:

```json
{
  "repos_parent": "D:/GitHub",
  "repos": ["BroforceMods", "C:/Users/YourName/OtherMods"],
  "defaults": {
    "namespace": "YourName",
    "website_url": "https://github.com/yourname/your-repo"
  }
}
```

A repo directly under `repos_parent` is stored by name, and any other repo by its full path. Most commands look at the repo you're in, and those with `--all-repos` look at every registered repo instead. Run outside any repo, they look at every registered repo. A project you give by name is found in any registered repo, with the repo you're in checked first, even if it isn't registered.

If you haven't set `repos_parent`, bt uses the folder your Broforce-Templates checkout is in. That only works when bt takes its templates from a checkout, either because it's running from one or because `templates_dir` points to one. A plain pipx install takes them from the install, so it needs `repos_parent`, which `bt init-repo` sets for you.

If you installed bt through the NixOS module, the settings you set there (`reposParent`, `repos`, `releaseDir`, `ignore` and `defaults`) can't be changed with `bt config`. Change them in your NixOS configuration.

## How bt reads your props files

`bt doctor`, `bt install` and `bt log` read `BroforcePath` and the other build settings from `BroforceGlobal.props` and `LocalBroforcePath.props`, the nearest of each at or above the folder you run them in, as the build does. They don't read `BroforceGlobal.targets`, so they won't see a path you only set in there. A setting with a `Condition` bt can't work out is skipped, and `bt doctor` warns you about it.

On WSL, `make` builds with the Windows MSBuild, and bt reads the props files the same way it does. It reads a Windows path like `C:/Games/Broforce` through `/mnt/c`, and if nothing sets `BroforcePath`, `bt doctor` checks the Windows [Steam default](The-Build-System#broforcepath).

# Setting up a repo

A repo needs a few shared files before its projects can build. `bt init-repo` writes them, `bt doctor` checks that the setup works, and `bt update-build-files` keeps the shared files current. What those files do is covered on [The Build System](The-Build-System) page.

## bt init-repo

```bash
bt init-repo
bt init-repo ../MyMods --game-path "C:/Users/YourName/AppData/Roaming/r2modmanPlus-local/Broforce/profiles/Default/UMM"
```

`bt init-repo` sets up the repo in the current folder, or in the folder you give it, which it creates if it doesn't exist. It writes:

* the [shared build files](The-Build-System#build-file-revisions) from Broforce-Templates, `Scripts/BroforceModBuild.targets` among them
* a `Makefile` that builds every project it finds
* a `.gitignore`, or the lines a `.gitignore` you already have is missing (`LocalBroforcePath.props`, `bin/`, `obj/` and `**/_ModContent/*.dll`)
* `LocalBroforcePath.props`, with `BroforcePath` set to the folder your mods install into
* a `LICENSE` with the GPL-3.0 text, when the repo doesn't have a license file or commits by anyone else

It never overwrites a file that's already there, and at the end it prints what it wrote and what it left alone.

The repo counts as having a license file when a file or folder at its root has a name starting with `LICENSE`, `LICENCE`, `COPYING` or `UNLICENSE`, in any case. Pass `--no-license` to skip the license. If you want a different license, the permission at the end of Broforce-Templates' [`LICENSE`](https://github.com/alexneargarder/Broforce-Templates/blob/master/LICENSE) lets you use any license for the files bt adds to your repo, apart from the parts it names, so pass `--no-license` and add your own. bt leaves the `LICENSE` out by itself in a repo with commits by anyone else, such as a fork, and says whose: a commit is yours when its author name matches your git `user.name` or its email your `user.email`.

For `BroforcePath` it takes `--game-path`, otherwise the `UMM` folder of r2modman's Default profile if that exists, otherwise it asks you. If you don't have an r2modman profile yet, `bt install UMM-UMM` creates the Default profile with Unity Mod Manager in it. When a `BroforceMods` or `Broforce-Templates` clone with a `libs` folder is next to the repo, it also sets `LibPath` to that folder. If neither is there you'll get a warning, since the build needs those DLLs.

If `repos_parent` isn't set yet, it sets it to the folder the repo is in. Then it registers the repo.

When it's done, run `bt doctor` in the repo.

## bt doctor

```bash
bt doctor
bt doctor --json
```

`bt doctor` checks that the repo you're in is set up to build, and prints the fix under each problem it finds. It doesn't change anything. It checks:

* the config file, and that `repos_parent` is an existing folder
* that the repo is registered
* that `LibPath` is an existing folder
* that `BroforcePath` is an existing folder with a `Mods` folder in it (a missing `Mods` folder is only a warning), and, if it's an r2modman profile's `UMM` folder (`.../profiles/<name>/UMM`), that Unity Mod Manager is installed there (`Core/UnityModManager.dll` exists)
* that the props files parse
* RocketLib and BroMakerLib, when a project in the repo references them: that the DLL is there and the `Info.json` next to it has a `Version`. For BroMakerLib the version also has to be at least the lowest the templates build against
* that a build tool is installed
* that each shared build file matches bt's copy

For the build tool, Linux needs `msbuild` on your PATH, or the command in the `MSBUILD` environment variable. Unless that command is `dotnet` or a Windows `.exe`, `bt doctor` also fails when the `mono` on your PATH has no .NET 2.0 reference assemblies, which the build compiles against. They're in `lib/mono/2.0-api` in Mono's install folder. On WSL it checks for the Visual Studio MSBuild that `Makefile.common` uses. On Windows any of these passes: `msbuild` on your PATH, a Visual Studio MSBuild that `vswhere` can find, or the .NET SDK.

It exits with 1 when a check fails and 0 otherwise, warnings included. It reads the props files the way [the other commands do](#how-bt-reads-your-props-files), so it won't see paths you set in `BroforceGlobal.targets`.

Each check prints one line, and a failed check prints its fix on the line under it. Here's part of the output for a repo with no `BroforceMods` clone next to it, where `<repos>` is your `repos_parent`:

```
✓ repo: <repos>/MyMods is registered as MyMods
✗ LibPath: <repos>/BroforceMods/libs is not an existing folder
    → LibPath does not exist: <repos>/BroforceMods/libs. Clone BroforceMods beside this repo, or set LibPath in LocalBroforcePath.props to the libs folder of a BroforceMods or Broforce-Templates clone.
```

## bt update-build-files

```bash
bt update-build-files --dry-run
bt update-build-files
```

`bt update-build-files` updates the shared build files in the repo you're in. bt's copy comes from your Broforce-Templates checkout if there's one in `repos_parent`, and otherwise from the templates installed with bt. So pull Broforce-Templates first, or reinstall bt if you don't have a checkout there.

Each of these files has a `Revision:` comment near the top, and a file only gets replaced when bt's copy has a higher revision. A file at the same revision but with different content is left alone, and so is one at a higher revision. A file the repo doesn't have isn't created.

* `--dry-run`: print what would change, with a diff for each file, and write nothing
* `--overwrite`: also replace a file that's at the same revision as bt's copy but has different content
* `--force`: write even when a file it would replace has uncommitted changes

Without `--force` it refuses to write anything when a file it would replace has uncommitted changes in git, and exits with 1. The [Build file revisions](The-Build-System#build-file-revisions) section has more on these files.

# Mods from Thunderstore

## bt search

```bash
bt search
bt search rocketlib
bt search rocketlib --json
```

`bt search` lists the Broforce packages on Thunderstore, which it reads from <https://thunderstore.io/c/broforce/api/v1/package/>, one per line, with the latest version, the description and the dependencies. Give it some text and it only lists the packages whose name or description contains it, ignoring case. Deprecated packages aren't listed.

```
RocketLib-RocketLib	2.4.3	A Broforce modding library with a variety of useful tools.	deps=UMM-UMM-1.1.0
```

## bt install

```bash
bt install RocketLib-RocketLib
bt install BroMaker-BroMaker --profile Testing
bt install UMM-UMM --version 1.1.0
```

`bt install` installs a Thunderstore package, by its `Owner-Name`, into an r2modman profile the same way r2modman does. It installs the dependencies first, skipping any that are already in the profile, and records everything in the profile's `mods.yml`, so r2modman can update or uninstall them later. If r2modman is open, it shows the new mods after you switch to another profile and back, or after its next install.

* `--version VERSION`: install this version instead of the latest. Dependencies always get their latest version, as in r2modman.
* `--profile NAME`: install into this profile

Without `--profile` it installs into the profile that `BroforcePath` points to, read from [your props files](#how-bt-reads-your-props-files). If no props file sets `BroforcePath` it uses `Default`. If your `BroforcePath` points to the Steam game folder instead of a profile, you have to pass `--profile`.

The profiles are in r2modman's own folder:

* **Windows:** `%APPDATA%\r2modmanPlus-local\Broforce`
* **Linux:** `~/.config/r2modmanPlus-local/Broforce`
* **WSL:** Windows r2modman's folder, the same as on Windows
* **Linux, Flatpak r2modman:** `~/.var/app/io.github.ebkr.r2modman/config/r2modmanPlus-local/Broforce`, which bt uses when `~/.var/app/io.github.ebkr.r2modman` exists and `~/.config/r2modmanPlus-local` doesn't

A profile in that folder is created if it doesn't exist yet. If you've moved r2modman's data folder somewhere else, bt can only reach it through `BroforcePath`. When `BroforcePath` is a profile's `UMM` folder in that data folder, `bt install` installs there, and `--profile` picks another profile in the same data folder. A profile there has to exist already. Otherwise bt always uses the folder above.

# Creating projects

## bt create

```bash
bt create
bt create -t mod -n "My Mod" -a "YourName"
bt create -t mod -n "My Mod" -a "YourName" -r
bt create -t bro -n "My Bro" -a "YourName" -o BroforceMods
bt create -t wardrobe -n "My Outfit" -a "YourName"
bt create -t json-bro -n "My JSON Bro" -a "YourName"
```

Run it with no options and it asks for everything. These are the options:

* `-t, --type`: `mod`, `bro`, `wardrobe` or `json-bro`
* `-n, --name`: the project name. It can have letters, digits, spaces, `.`, `_` and `-`
* `-a, --author`: the author name. Defaults to `defaults.namespace`
* `-o, --output-repo`: the repo to create it in, as a name under `repos_parent` or a path. Defaults to the repo you're in
* `-r, --with-rocketlib`: add a RocketLib reference. Only `mod` and `bro` have code, so the other types ignore it
* `--no-thunderstore`: don't offer to set up Thunderstore metadata
* `-y, --non-interactive`: don't ask anything. A value you didn't pass comes from your config or makes the command fail
* `--game-path PATH`: the `BroforcePath` to write when the repo is new to the build system
* `--no-license`: don't write a `LICENSE` in a repo without a license file

These are the project types:

| Type | What you get | Built? | Installs into |
| --- | --- | --- | --- |
| `mod` | Unity Mod Manager mod with a `Main.cs` and an `Info.json` | Yes | `UMM/Mods` |
| `bro` | BroMaker bro in C#, with placeholder sprites | Yes | `UMM/BroMaker_Storage` |
| `wardrobe` | DresserMod outfit, a `.fa.json` and a `placeholder.png` | No | `UMM/DM_Wardrobes` |
| `json-bro` | BroMaker bro defined in JSON, with placeholder sprites | No | `UMM/BroMaker_Storage` |

A `mod` or `bro` goes in `<repo>/<Name>/`, with the solution there and the project in `<Name>/<Name>/`. Its `_ModContent` folder holds the files that get installed into the game. A `wardrobe` or `json-bro` has no code, so its files go straight in `<repo>/<Name>/`. Their JSON files are named after the project name with spaces and other characters C# names can't have taken out, so a JSON bro called `My JSON Bro` gets `MyJSONBro.json` and `MyJSONBro.mod.json`.

Every type also gets a `Changelog.md` in `Releases/<Name>/` (or `Release/<Name>/` if the repo only has a `Release` folder). That's the project's release folder, where the Thunderstore files go.

When you create a `mod` or `bro` in a repo without `Scripts/BroforceModBuild.targets`, `bt create` writes the same files [bt init-repo](#bt-init-repo) does, each only if it's missing, `LibPath` included. It only writes `LocalBroforcePath.props` when it has a path to put in it, from `--game-path` or r2modman's Default profile, and it doesn't ask. When it can't, the next steps tell you to run `bt init-repo` with `--game-path`. It also doesn't register the repo, it prints the `bt config add-repo` command for that instead. In a repo that's already set up, `--game-path` isn't used, and bt warns you about any shared build file that differs from its copy.

For every type, `bt create` also writes the same `LICENSE` as bt init-repo when the repo doesn't have a license file or commits by anyone else, even in a repo that's already set up, unless you pass `--no-license`.

Unless you pass `--no-thunderstore` or `-y`, it asks whether to set up the Thunderstore files now. Saying yes runs [bt init-thunderstore](#bt-init-thunderstore) on the new project.

For a `mod` or `bro`, it checks the installed version of each library the new project references (RocketLib only with `-r`) against the minimum the template builds against. When one is older, it warns with the version, the DLL's path and the minimum. When one is older or isn't installed, the next steps say which library and version to install, with the `bt install` command for it, or to enable it in r2modman if its package is disabled there.

At the end it prints the next steps for that type, such as installing a library that's missing or too old, the command that builds it on your OS, and `bt init-thunderstore` if you didn't set up the Thunderstore files. For a `json-bro` it tells you there's nothing to build.

## Custom bro projects

`bt create -t bro` makes a bro in C#, built against BroMakerLib. `bt create -t json-bro` makes a bro defined only in JSON, with nothing to build. You write the JSON file as the Bro-Maker wiki's [Creating a Bro Via a JSON File](https://github.com/Broforce-Modding/Bro-Maker/wiki/Creating-a-Bro-Via-a-JSON-File) page describes. In the folder your mods install into, a C# bro installs into `BroMaker_Storage/<Name>/` when you build it. A JSON bro installed from its Thunderstore package lands in `BroMaker_Storage/<Namespace>-<PackageName>/<Name>/`, because the package manager puts the package's files in a folder named after the package.

A C# bro needs BroMakerLib 2.7.0 or later in your profile before it builds. How the build finds it, and how to point it at a BroMakerLib you built yourself, is under [RocketLibPath and BroMakerLibPath](The-Build-System#rocketlibpath-and-bromakerlibpath). [Bro-Maker's Makefile](https://github.com/Broforce-Modding/Bro-Maker/blob/main/Makefile) is a working example of a [Makefile wrapper](The-Build-System#makefile-wrapper) for a repo that builds one solution.

A new JSON bro starts with the template's placeholder sprites (`sprite.png`, `gunSprite.png`, `special.png`, `avatar.png` and `cutscene.png`). Replace them with your own and edit the bro's `.json` before you package it. `bt package` warns while the sprites are unchanged.

Packaging works the same as for a mod, with the BroMaker rules [bt package](#bt-package) lists. The [Bro-Maker wiki](https://github.com/Broforce-Modding/Bro-Maker/wiki) covers making the bro itself.

# Building

bt doesn't build projects itself. You build with Visual Studio, `msbuild`, `dotnet build` or `make`, and `BroforceModBuild.targets` copies the DLL into `_ModContent` and installs the project into your game every time. [The Build System](The-Build-System) page covers what a build does, [LocalBroforcePath.props](The-Build-System#localbroforcepathprops), building on Windows and Linux, and the [Makefile wrapper](The-Build-System#makefile-wrapper).

# Reading the log

## bt log

```bash
bt log
bt log --tail 50
bt log --mod "My Mod" -f
```

`bt log` prints Unity Mod Manager's `Log.txt`. It reads `Core/Log.txt` in the folder your `BroforcePath` points to, read from [your props files](#how-bt-reads-your-props-files), or in the profile you pass with `--profile`. If your `BroforcePath` is the game folder, with Unity Mod Manager installed there by its own installer, `bt log` reads `Log.txt` in `Broforce_beta_Data/Managed/UnityModManager` instead (`Broforce_Data` for the native Linux game). If no props file sets `BroforcePath` it reads the Default profile's log. It also prints where Unity's player log is, on stderr, so piping the output only gets the UMM log. On WSL that's the Windows game's player log.

* `--tail N`: print only the last N lines
* `--mod ID`: print only the lines the mod with this UMM `Id` logged, with the stack traces under them
* `-f, --follow`: keep printing new lines until you press Ctrl+C. UMM empties the log when the game starts, and `-f` keeps following it across restarts
* `--profile NAME`: read this r2modman profile's log instead

The [Debugging and Logs](Debugging-and-Logs) page explains what's in the log.

# Releasing on Thunderstore

The release commands work on a project's release folder, `Releases/<Name>/`. bt also looks in `Release/<Name>/`, and still reads a flat layout with `manifest.json` directly in `Releases` or `Release`, for the one project in the repo that has no folder of its own. When you don't give a project name they show a menu of the projects in the repo you're in, and `--all-repos` shows projects from every registered repo instead. Run outside any repo, the menu already has every registered repo's projects. If the repos it looks in hold only one project between them, bt uses it without asking.

## bt init-thunderstore

```bash
bt init-thunderstore
bt init-thunderstore "My Mod"
bt init-thunderstore "My Mod" -y -n YourName -d "What the mod does" -w https://github.com/yourname/your-repo
```

`bt init-thunderstore` sets up a project for Thunderstore. It creates these in the release folder:

* `manifest.json`, with the dependencies filled in
* `README.md`, from a template with placeholder text for you to replace
* `icon.png`, a placeholder you need to replace with [your own icon](Releasing-on-Thunderstore#icon)
* `Changelog.md`, if the project doesn't have one

Every project depends on UMM. bt adds RocketLib and BroMaker when the project's `.csproj` references them, DresserMod for a wardrobe, and BroMaker for a JSON bro. The versions are the latest ones on Thunderstore.

* `-n, --namespace`: your Thunderstore namespace. Defaults to `defaults.namespace`
* `-p, --package-name`: the package name. Defaults to the project name with spaces turned into `_` and any other character that isn't a letter, digit or `_` removed, so `My-Mod.v2` becomes `MyModv2`
* `-d, --description`: the package description, cut to 250 characters
* `-w, --website-url`: the website URL, which has to be empty or an `http`, `https`, `mailto` or `ipfs` URL. Defaults to `defaults.website_url`
* `-y, --non-interactive`: don't ask anything. You need to pass the project name and `-d`, and `-n` if you haven't set `defaults.namespace`
* `--all-repos`: show projects from every registered repo in the menu

The namespace and package name can only have letters, digits and `_`. It refuses a project that already has a `manifest.json`.

## bt changelog

```bash
bt changelog add "Fixed the spawn bug"
bt changelog add "My Mod" "Fixed the spawn bug"
bt changelog show "My Mod"
bt changelog edit "My Mod"
```

The version you're working on is the top header of `Changelog.md`, marked `(unreleased)`:

```markdown
## v1.0.1 (unreleased)
- Fixed the spawn bug

## v1.0.0
- Initial release
```

`bt changelog add` adds a line under that header. With one argument it's the message and bt asks which project, and with two it's the project and the message. If the top header isn't marked `(unreleased)` it fails and prints the header to add, such as `## v1.0.1 (unreleased)`.

`bt changelog show` prints the latest version's entries, and `bt changelog edit` opens the changelog in `$EDITOR`, or `$VISUAL` if that isn't set, and Notepad or nano if neither is. All three take `--all-repos` and `-y`.

## bt package

```bash
bt package
bt package "My Mod"
bt package "My Mod" --version 2.0.0
bt package "My Mod" --check
bt package --check --all-repos
```

`bt package` makes the zip you upload to Thunderstore. For a `mod` or `bro`, build it first, since the zip takes the DLL from `_ModContent`.

The version is the highest of these three:

* the top header of `Changelog.md`
* `version_number` in `manifest.json`
* `Version` in `Info.json` or the `.mod.json`

`manifest.json` and `Info.json` or the `.mod.json` get updated to that version, and the changelog header is never changed (apart from `(unreleased)`, below). If the changelog is behind, bt asks before it packages, and with `-y` that's an error unless you pass `--allow-outdated-changelog`. `--version` sets the version yourself, as `Major.Minor.Patch`, and skips the changelog check.

The checks that fail the command, before anything is written, are:

* `icon.png` isn't a 256x256 PNG
* `manifest.json` breaks Thunderstore's rules: a package name with characters other than letters, digits and `_`, a description over 250 characters, or a dependency that isn't `Namespace-Name-x.y.z`
* `manifest.json` has no author, when you run with `-y` or `--check`. In an interactive run bt offers to set one instead, and if you say no it packages with `Unknown` as the author
* `README.md` isn't UTF-8
* `website_url` isn't empty and isn't an `http`, `https`, `mailto` or `ipfs` URL
* the project's DLL isn't in `_ModContent`
* a wardrobe's `Wearer` is empty

These only print a warning:

* `icon.png` is still the placeholder
* `README.md` still has the template's placeholder text
* `manifest.json` has an empty `website_url`
* for a `wardrobe` or `json-bro`, one of its images is still the template's placeholder. A C# bro's template sprites don't get this warning
* the DLL in `_ModContent` is older than your build output or your source files
* `manifest.json` pins RocketLib, BroMaker, UMM or DresserMod at a version newer than the latest on Thunderstore. Thunderstore refuses the upload until that version is published, so run [`bt deps --refresh`](#bt-deps) if it just came out

bt also checks the dependencies in `manifest.json`. It offers to update any that are behind the latest version, and to add ones the project needs that are missing. When the DLL was built against a newer RocketLib or BroMakerLib than the manifest asks for, it raises that dependency to match, as long as that version is published on Thunderstore. If it isn't, bt warns and leaves the dependency as it is. If that version came out in the last 24 hours, run [`bt deps --refresh`](#bt-deps) first so bt sees it. This raise happens even with `--no-update-deps`.

The zip is `<Namespace>-<PackageName>-<Version>.zip` in the release folder. Older zips there get moved into a `Previous Versions` folder. Inside the zip, the files from `_ModContent` (or the project folder for a wardrobe or JSON bro) are under `UMM/Mods/<Name>/`, `UMM/BroMaker_Storage/<Name>/` or `UMM/DM_Wardrobes/<Name>/`, depending on the type. `<Name>` is the project name, or `InstallFolderName` if the `.csproj` sets it. If you set `release_dir` in your config, the zip is copied there too, replacing the package's older zips there. Last, bt removes `(unreleased)` from the header in `Changelog.md`.

These are the options:

* `--version VERSION`: package as this version
* `--check`: run the checks without packaging. It writes nothing, never asks and exits with 1 when a check fails. It needs a project name or `--all-repos`
* `--json`: print one JSON document on stdout, listing the zips written, or with `--check` each project's failures and warnings
* `-y, --non-interactive`: don't ask anything. You need to pass the project name
* `--allow-outdated-changelog`: package even when the changelog's version is behind
* `--overwrite`: replace a zip that already has this name
* `--update-deps` / `--no-update-deps`: update dependencies that are behind, or keep them. With `-y` the default is to update
* `--add-missing-deps` / `--no-add-missing-deps`: add the dependencies the project needs that `manifest.json` is missing, or don't. With `-y` the default is to add them
* `--keep-unreleased`: leave `(unreleased)` in `Changelog.md`, for a test package
* `--all-repos`: show projects from every registered repo in the menu

## bt unreleased

```bash
bt unreleased
bt unreleased --all-repos
bt unreleased --package "My Mod" --package "My Bro"
bt unreleased --package-all
```

`bt unreleased` lists the projects whose changelog has an `(unreleased)` version, then lets you package some or all of them. It only lists projects that already have a `manifest.json`, so a project without Thunderstore files doesn't show up until you run [bt init-thunderstore](#bt-init-thunderstore) on it. These are its options:

* `--package NAME`: package this project without asking. You can pass it more than once
* `--package-all`: package every unreleased project without asking
* `--allow-outdated-changelog`, `--overwrite`, `--update-deps` / `--no-update-deps`, `--add-missing-deps` / `--no-add-missing-deps` and `--keep-unreleased`: the same as on `bt package`
* `--all-repos`: list projects from every registered repo
* `-y, --non-interactive`: only print the list
* `--json`: print the list as JSON, with each project's version and entries. It can't be combined with `--package` or `--package-all`

## bt list

```bash
bt list
bt list --all-repos --json
```

`bt list` prints every project in the repo you're in, or in every registered repo when you run it outside one, whether it has Thunderstore files or not. Each line has the project's type, its `.csproj`, its metadata folder, its release folder, its version in `Changelog.md`, `manifest.json` and `Info.json` or `.mod.json`, and which release files it has. The fields are separated by tabs.

## bt deps

```bash
bt deps
bt deps --refresh
```

`bt deps` prints the latest Thunderstore versions of UMM, RocketLib, BroMaker and DresserMod. These are the versions bt puts in `manifest.json`. bt keeps them for 24 hours, and if it can't reach Thunderstore it uses the last versions it got. `-r, --refresh` fetches them now. `bt --clear-cache` deletes the saved versions, so commands that need them fail until bt reaches Thunderstore again.

## bt compat-check

```bash
bt compat-check RocketLib
bt compat-check BroMakerLib --with path/to/RocketLib.dll
```

This one is for working on RocketLib or BroMakerLib. It checks which published mods your build of the library would break, by looking for the parts of the library each mod's DLL uses that your build no longer has. It does the same check against the published library, so the report keeps mods your build breaks apart from mods that were already broken. That comparison uses the published BroMakerLib and RocketLib. A BroMakerLib build that needs a newer RocketLib than the published one stops unless you pass the `RocketLib.dll` it was built against with `--with`. It exits with 1 when your build breaks something new. On Linux it needs `mono` and either `mcs` or `csc`.

* `--corpus DIR`: check the mods in this folder instead of downloading them from Thunderstore. It uses r2modman's cache layout, and you can pass it more than once. For each mod it uses the newest version in the folder that Thunderstore lists, so it still needs Thunderstore's package list, or bt's saved copy of it. It stops when RocketLib or BroMakerLib has no published copy in the folder, or when the published copy of the library you're checking is newer than your build, unless `--with` gives the copy to use.
* `--with PATH`: use this `RocketLib.dll`, `BroMakerLib.dll` or `dnlib.dll` instead of the published one. You can pass it more than once
* `--libs DIR`: the folder with the game's DLLs. Defaults to the [LibPath](The-Build-System#libpath) your build uses

The [Makefile wrapper](The-Build-System#makefile-wrapper) has a `make compat-check` target for library repos.

# Scripting with bt

bt only asks questions when it's running in a terminal. When it isn't (stdin is a pipe or a file), a command that would ask exits with 1 and prints the option or argument that answers the question:

```
Error: the prompt "Continue packaging with version 1.0.0" needs a terminal. Pass --allow-outdated-changelog to package anyway.
```

So in a script you pass the project name, `-y` and whatever options the command names. `bt changelog edit`, `bt config edit` and `bt` with no command don't work without a terminal either, so use `bt changelog add` and `bt config set` instead. Colors are off when stdout isn't a terminal or when `NO_COLOR` is set.

`--json` works on `list`, `search`, `doctor`, `deps`, `unreleased` and `package`. The command prints one JSON document on stdout, sends everything else to stderr, and never asks anything. `bt package "My Mod" --check --json` prints something like this:

```json
{
  "projects": [
    {
      "project": "My Mod",
      "failures": [],
      "warnings": [
        "Using placeholder icon",
        "manifest.json has an empty website_url"
      ]
    }
  ]
}
```

When a `--json` command fails without printing its document, it prints the error instead:

```json
{
  "error": "--check needs a project name argument (bt package \"<name>\" --check), or --all-repos to check every project with Thunderstore metadata"
}
```
