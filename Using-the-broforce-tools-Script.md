The [Broforce-Templates](https://github.com/alexneargarder/Broforce-Templates) repo provides the broforce-tools (`bt`) command line tool for creating new projects, managing Thunderstore metadata, and packaging releases. It also provides the `BroforceModBuild.targets` MSBuild system that automatically installs your compiled mod into the game every time you build.

## Installation

**Windows / Linux:**
```bash
pipx install path/to/Broforce-Templates/Scripts
```

**NixOS:**

If you're using the Broforce-Templates flake, enable it in your NixOS config:
```nix
programs.broforce-tools.enable = true;
```

## Configuration

Run `bt config init` for an interactive setup that walks you through the main settings. The config file is written to:

* **Windows:** `%APPDATA%\broforce-tools\config.json`
* **Linux:** `~/.config/broforce-tools/config.json`

You can also edit the file by hand. A minimal config looks like this:

```json
{
  "repos": ["BroforceMods"],
  "defaults": {
    "namespace": "YourName",
    "website_url": "https://github.com/yourname/repo"
  }
}
```

## Creating a New Mod Project

You can run `bt create` interactively and it'll walk you through the options, or you can provide them on the command line:

```bash
bt create -t mod -n "Your Mod Name" -a "Your Name"
```

If you want the project created in a different repository than the one you're currently in, use `-o`:
```bash
bt create -t mod -n "Your Mod Name" -a "Your Name" -o "BroforceMods"
```

This will:
1. Copy the mod template files into your repo
2. Rename all files and references to your mod's name
3. Create a `Changelog.md` in the release folder
4. Copy the `BroforceModBuild.targets` file to your repo if needed
5. Optionally set up Thunderstore metadata

`bt create` can also create custom bros (`-t bro`) and wardrobe projects (`-t wardrobe`).

## Build System

When `bt create` sets up your project it includes `BroforceModBuild.targets`, which compiles your project, copies the `.dll` into your mod's content folder, and installs the result into your Broforce mods directory every time you build. You don't need to copy files over by hand or use `mklink`.

### LocalBroforcePath.props

This is the one file you set up yourself. `bt create` doesn't generate it because the Broforce install path is machine-specific. Copy the example from [`Broforce-Templates/Scripts/LocalBroforcePath.example.props`](https://github.com/alexneargarder/Broforce-Templates/blob/master/Scripts/LocalBroforcePath.example.props) into your repo root as `LocalBroforcePath.props` and edit `BroforcePath` to match your install:

```xml
<Project>
  <PropertyGroup>

    <!-- REQUIRED: Path to your r2modman Broforce profile UMM folder -->
    <BroforcePath>C:\Users\YourName\AppData\Roaming\r2modmanPlus-local\Broforce\profiles\Default\UMM</BroforcePath>

    <!-- Path to reference DLLs (default points to BroforceMods/libs) -->
    <!-- <LibPath>path/to/libs</LibPath> -->

    <!-- Path to RocketLib (only needed if your mod depends on it) -->
    <!-- Defaults to looking in the game's Mods folder (Thunderstore structure) -->
    <!-- <RocketLibPath>$(BroforcePath)\Mods\RocketLib-RocketLib\RocketLib\RocketLib.dll</RocketLibPath> -->
    <!-- If building from source: -->
    <!-- <RocketLibPath>path/to/RocketLib/RocketLib/_ModContent/RocketLib.dll</RocketLibPath> -->

    <!-- Build Options -->
    <!-- <CloseBroforceOnBuild>true</CloseBroforceOnBuild> -->
    <!-- <LaunchBroforceOnBuild>false</LaunchBroforceOnBuild> -->
    <!-- <UseHardLinksForInstall>false</UseHardLinksForInstall> -->
    <!-- <VerboseBuildOutput>false</VerboseBuildOutput> -->

  </PropertyGroup>
</Project>
```

See [[Finding the Mods Folder]] for where this folder is located.

If you have multiple repos, you can also set up a `BroforceGlobal.props` file in the parent directory of all your repos to share settings across them. Each repo's `LocalBroforcePath.props` will automatically import it if it exists, and can override any settings from it.

### Optional: Makefile Wrapper

If you're using Visual Studio, you don't need this. Building the solution invokes the MSBuild targets directly, so `Build > Build Solution` already compiles and installs your mod.

If you're working from VS Code or another editor without a `.sln`-based build UI, the [Broforce-Templates](https://github.com/alexneargarder/Broforce-Templates) repo includes a shared `Makefile.common` that wraps the MSBuild targets with `make build`, `make clean`, and `make rebuild` commands. You'll need a small `Makefile` in your repo root that imports it; the [BroforceMods Makefile](https://github.com/alexneargarder/BroforceMods/blob/master/Makefile) is a working example.

## Loading your Mod In-Game

After building, your mod's files will be installed directly to the game's `Mods\` folder by the build system, so you can start up Broforce and see your mod listed in the UMM menu.

## Thunderstore

### Setting Up Thunderstore Metadata

If you skipped the Thunderstore setup during project creation, you can set it up later:
```bash
bt init-thunderstore "Your Mod Name"
```

This creates a `manifest.json`, `README.md`, and placeholder `icon.png` in your release folder. It auto-detects dependencies from your `.csproj` references (UMM is always included; RocketLib and BroMakerLib are detected automatically).

### Packaging a Release

When you're ready to publish on Thunderstore:
```bash
bt package "Your Mod Name"
```

This syncs the version from your `Changelog.md` into `manifest.json`, validates your files and dependencies, and creates a Thunderstore-ready `.zip` file.

### Version Management

Versions are managed through your `Changelog.md`. Add entries under the `(unreleased)` section as you work, and `bt package` will use that version when creating the package. You can edit the file directly, or use the `bt changelog add` command as a shortcut:
```bash
bt changelog add "Your Mod Name" "Fixed button not showing up"
```

You can also see which projects have unreleased changes:
```bash
bt unreleased
```

## Other Project Types

`bt create` can also create custom bros and wardrobe projects:

```bash
bt create -t bro -n "My Bro" -a "Your Name"
bt create -t wardrobe -n "My Wardrobe" -a "Your Name"
```
