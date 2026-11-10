Broforce mods load through Unity Mod Manager (UMM). Broforce uses a fork of UMM, which is published on Thunderstore as the [UMM package](https://thunderstore.io/c/broforce/p/UMM/UMM/) and installed through [r2modman](https://thunderstore.io/c/broforce/p/ebkr/r2modman/). Every mod package on Thunderstore depends on it.

The fork's source is at [alexneargarder/unity-mod-manager](https://github.com/alexneargarder/unity-mod-manager). It's based on upstream UMM 0.32.4 from [newman55/unity-mod-manager](https://github.com/newman55/unity-mod-manager), with these changes:

- Works as a standalone install through r2modman, and has no installer program
- Saves mod settings outside the mod folder
- Adds an "Open UMM log" button

The Thunderstore package is version 1.1.0, but UMM reports itself as 0.32.4. You can see this in the `Version:` line at the top of the UMM log (`Version: 0.32.4.0`). It's also the version `ManagerVersion` gets compared against.

The upstream [UMM wiki](https://github.com/newman55/unity-mod-manager/wiki), including [How to create a mod for unity game](https://github.com/newman55/unity-mod-manager/wiki/How-to-create-a-mod-for-unity-game), applies to this fork as far as the API goes. Where it doesn't match this page, this page is describing the fork. The differences are where settings are saved, the `Id` not having to match the folder name, and `GameVersion` and the session callbacks not being used in Broforce. The fork also has no update checking, so the upstream docs' notes on `Version`, `HomePage` and `Repository` being used to check for updates don't apply. If you release on Thunderstore, r2modman shows players when there's a new version.

# Folders

UMM is installed in the `UMM` folder of your r2modman profile. If you're not sure where your profile is, [Finding the Mods Folder](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder) shows how to get to it. It contains these folders:

- `UMM\Core\` contains `UnityModManager.dll`, `Config.xml`, and `Log.txt`. `Config.xml` has Broforce's injection settings, so don't edit it. `Log.txt` is the UMM log, which [Debugging and Logs](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs) goes over.
- `UMM\Mods\` contains your installed mods.
- `UMM\Config\` contains mod settings, which [Settings](https://github.com/alexneargarder/BroforceMods/wiki/Unity-Mod-Manager-Reference#settings) covers. `UMM\Config\UMM\Params.xml` is UMM's own settings (which mods are on or off, hotkeys, and window size).

# How UMM finds mods

At startup UMM goes through each folder directly inside `Mods`. If the folder has its own `Info.json`, UMM uses that. Otherwise it searches all of the folder's subfolders and uses the first `Info.json` it finds. The order of that search isn't defined, so keep one `Info.json` per top-level folder.

So each top-level folder is one mod, and a second `Info.json` deeper in the same folder gets ignored. A folder with no `Info.json` anywhere in it gets skipped, and nothing shows up in the log about it.

The folder that has the `Info.json` UMM picked is the mod's folder (`modEntry.Path`). That's where UMM looks for the DLL named in `AssemblyName`.

For example, r2modman installs BroMaker as `Mods\BroMaker-BroMaker\BroMakerLib\Info.json`. The top-level folder `BroMaker-BroMaker` doesn't have an `Info.json`, so UMM finds the one in `BroMakerLib`. Its `Id` is `BroMaker`, not the folder name.

The folder name doesn't matter, and the `Id` doesn't have to match it. The upstream docs say it should, but the fork doesn't check.

# Info.json fields

| Field | Set it? | What UMM does with it |
| --- | --- | --- |
| `Id` | Required | Can't be empty, and has to be unique among installed mods. |
| `DisplayName` | Recommended | Name shown in UMM's Mods tab. Left out, the mod's row there has no name. |
| `Author` | Optional | UMM doesn't use it. |
| `Version` | Required | Numbers separated by dots (`1.0.0`). Compared against the minimum versions in other mods' `Requirements`. |
| `ManagerVersion` | Optional | Minimum UMM version, compared against 0.32.4. |
| `GameVersion` | Optional | No effect in Broforce. UMM's Broforce config doesn't define how to read the game's version. |
| `Requirements` | Recommended if your mod uses another mod | Array of mod Ids the mod needs, optionally with a minimum version. See [Load order](https://github.com/alexneargarder/BroforceMods/wiki/Unity-Mod-Manager-Reference#load-order) for why. |
| `LoadAfter` | Recommended if your mod uses another mod | Array of mod Ids to load before this one when they're present. See [Load order](https://github.com/alexneargarder/BroforceMods/wiki/Unity-Mod-Manager-Reference#load-order) for why. |
| `AssemblyName` | Recommended | File name of the mod's DLL in the mod folder. If you leave it out and there's a `<Id>.dll` there, UMM uses that. If there isn't one either, a mod with an `EntryMethod` fails to load with the error `AssemblyName is null.` |
| `EntryMethod` | Required for a mod with code | Static method UMM calls to start the mod, written as `Namespace.Class.Method`. |
| `HomePage` | Optional | A URL. UMM shows a web button next to the mod's name in the Mods tab that opens it. |
| `Repository` | Optional | Not used by this fork. Upstream uses it for update checks. |
| `ContentType` | Optional | Not used in Broforce. |

## Id

UMM uses the `Id` for:

- The mod's settings folder, `Config\<Id>`
- The `[Id]` prefix on the mod's log lines
- Matching in other mods' `Requirements` and `LoadAfter`, which is exact and case-sensitive
- UMM's saved on/off state

When two mods have the same `Id`, UMM loads the first one it reaches and skips the other with the error `Id 'X' already uses another mod.`

## Version and ManagerVersion

A mod without a `Version` fails to load with `Error parsing file` in the log. So does a version where one of the dot-separated parts has no digits at all, like `1.0.a`. Other letters just get stripped, so `v1.0.0` and `1.0.0-beta` both load as 1.0.0.

`ManagerVersion` is compared against 0.32.4, not the Thunderstore version. A value above 0.32.4, like `1.1.0`, stops the mod from loading with the error `Mod Manager must be version '1.1.0' or higher.` I'd leave it out unless you need it.

## Example

The example mod on [Creating a Unity Mod Manager Mod for Broforce](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce) has a basic `Info.json`. This one is for a mod that uses RocketLib:

```json
{
  "Id": "My Mod",
  "DisplayName": "My Mod",
  "Author": "YourName",
  "Version": "1.0.0",
  "Requirements": [ "RocketLib" ],
  "LoadAfter": [ "RocketLib" ],
  "AssemblyName": "My Mod.dll",
  "EntryMethod": "My_Mod.Main.Load"
}
```

Released mods do it the same way. Utility Mod and DresserMod on Thunderstore both list `"Requirements": [ "RocketLib" ]` and `"LoadAfter": [ "RocketLib" ]`.

# Entry method

`EntryMethod` is written as `Namespace.Class.Method`, using the full class name including the namespace. The method has to be static, but it can be private. It takes either one `UnityModManager.ModEntry` parameter or no parameters, and returns `bool` or `void`.

Returning `false` tells UMM the mod failed. The log says `Not loaded.` and the mod is marked as failed.

If the method throws an exception, the mod doesn't load and the log shows three lines. For a mod whose `Id` is `My Mod` and whose `EntryMethod` is `My_Mod.Main.Load`, they look like this:

```text
[My Mod] [Error] Error trying to call 'My_Mod.Main.Load'.
[My Mod] [Exception] TargetInvocationException - Exception has been thrown by the target of an invocation.
[My Mod] Not loaded.
```

The `[Exception]` line only has the type and message of the outer exception, which wraps the one your method threw, so it doesn't tell you what went wrong. [Getting the stack trace into the UMM log](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs#getting-the-stack-trace-into-the-umm-log) shows how to log the actual exception.

`AssemblyName` and `EntryMethod` go together. Setting one without the other is an error, and the mod doesn't load. The `<Id>.dll` default counts as setting `AssemblyName`. A mod with neither loads no code.

# Load order

Without `Requirements` or `LoadAfter`, UMM has nothing to order mods by, so a mod that uses RocketLib can end up loading before RocketLib.

[broforce-tools](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script) (`bt`) never writes `Requirements` or `LoadAfter`. The `Info.json` that `bt create` makes has neither, even when it adds a RocketLib reference to the project. You'll need to add them by hand for RocketLib, BroMakerLib (Id `BroMaker`), or any other mod your code calls.

The dependencies you set on your package when [releasing on Thunderstore](https://github.com/alexneargarder/BroforceMods/wiki/Releasing-on-Thunderstore) are separate. They make r2modman download [RocketLib](https://thunderstore.io/c/broforce/p/RocketLib/RocketLib/), but UMM never reads them, so they don't change load order.

## Requirements

Each entry is an `Id`, or `Id-X.Y.Z` for a minimum version, like `"RocketLib-2.4.3"`. The version part needs all three numbers. If you write `"RocketLib-2.4"`, it's read as a mod named `RocketLib-2.4`, which doesn't exist.

Required mods load first. When a required mod isn't installed, your mod doesn't load and the log shows `Required mod 'RocketLib' missing.` When it's older than the minimum, your mod doesn't load either, and the log shows `Required mod 'RocketLib' must be version '2.4.3' or higher.` If it's turned off in UMM, UMM turns it back on and loads it.

## LoadAfter

`LoadAfter` is a list of Ids, without versions. Mods in the list that are installed and turned on load first. If one of them is missing, UMM just logs `Optional mod 'X' not found.` and loads your mod anyway. So this is the one to use for optional integrations. For example, Control Enemies Mod has `"LoadAfter": [ "RocketLib", "BroMaker", "Swap Bros Mod" ]` and only requires RocketLib.

# Settings

If you subclass `UnityModManager.ModSettings`, calling `Save` saves it to `UMM\Config\<Id>\Settings.xml`, and you load it with `ModSettings.Load<T>(modEntry)`. The example mod on the [Creating a Unity Mod Manager Mod for Broforce](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce) page does it this way. The upstream docs say settings are saved in the mod folder, but the fork saves them in the `Config` folder so updating a mod doesn't delete its settings.

`modEntry.ConfigPath` is that `Config\<Id>` folder. Use it for any other files your mod saves:

```csharp
string statsPath = Path.Combine(modEntry.ConfigPath, "Stats.json");
```

UMM only creates the folder when `ModSettings.Save` runs. If your mod writes its own file there first, or doesn't use `ModSettings` at all, call `Directory.CreateDirectory(modEntry.ConfigPath)` before writing, or you'll get a `DirectoryNotFoundException`.

You can draw settings with attributes, which the upstream page [How to render mod options](https://github.com/newman55/unity-mod-manager/wiki/How-to-render-mod-options) explains.

# ModEntry

UMM passes a `UnityModManager.ModEntry` to the entry method. Keep it in a static field so you can log and read paths later.

| Member | What it is |
| --- | --- |
| `Info` | The parsed `Info.json` |
| `Path` | The mod folder |
| `ConfigPath` | The settings folder |
| `Logger` | Writes to the UMM log, covered in [Debugging and Logs](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs) |
| `Active` | Whether the mod is running |
| `Enabled` | The on/off switch in UMM's Mods tab |

# Callbacks

You set callbacks in the entry method. UMM only calls the GUI and update callbacks while the mod is active. `OnToggle` gets called while the mod is still inactive, since UMM switches the mod on by calling it, and `OnUnload` runs after the mod is switched off for a reload. When one throws, UMM catches it and writes one line to the [UMM log](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs) with the exception type and message.

| Callback | Type | When UMM calls it |
| --- | --- | --- |
| `OnToggle` | `Func<ModEntry, bool, bool>` | Once with `true` right after the entry method returns, then whenever the player switches the mod on or off in the Mods tab. Return `true` to accept. Without `OnToggle`, switching a mod off only takes effect after a restart. |
| `OnGUI` | `Action<ModEntry>` | Every GUI frame while the mod's options are open in the UMM window. Draw settings with `GUILayout` here. Clicking the mod's name only opens options when `OnGUI` is set. |
| `OnShowGUI` / `OnHideGUI` | `Action<ModEntry>` | When the mod's options open / close. |
| `OnFixedGUI` | `Action<ModEntry>` | Every GUI frame, whether the UMM window is open or not. |
| `OnSaveGUI` | `Action<ModEntry>` | When the player clicks Save in the UMM window, and when the game exits. Save settings here. |
| `OnUpdate`, `OnLateUpdate`, `OnFixedUpdate` | `Action<ModEntry, float>` | `OnUpdate` and `OnLateUpdate` run every frame, from Unity's `Update` and `LateUpdate`, with `Time.deltaTime`. `OnFixedUpdate` runs from `FixedUpdate` once per physics step, which can be zero or several times a frame, with `Time.fixedDeltaTime`. |
| `OnUnload` | `Func<ModEntry, bool>` | Before UMM reloads the mod's DLL from the Reload button. |

`OnSessionStart` and `OnSessionStop` are never called in Broforce. UMM's Broforce config doesn't define any session points, and on Linux the player log shows `IsSupportOnSessionStart: False`.

Reloading with the Reload button needs `[EnableReloading]` on a class in the mod and a `ManagerVersion` of `0.13.0` or higher in `Info.json`. The upstream page [How to reload mod at runtime](https://github.com/newman55/unity-mod-manager/wiki/How-to-reload-mod-at-runtime) goes over it.

Here's an entry method that registers `OnToggle` and `OnUpdate`:

```csharp
using UnityModManagerNet;

namespace My_Mod
{
    static class Main
    {
        public static UnityModManager.ModEntry mod;
        public static bool enabled;

        static bool Load(UnityModManager.ModEntry modEntry)
        {
            mod = modEntry;
            modEntry.OnToggle = OnToggle;
            modEntry.OnUpdate = OnUpdate;
            return true;
        }

        static bool OnToggle(UnityModManager.ModEntry modEntry, bool value)
        {
            enabled = value;
            return true;
        }

        static void OnUpdate(UnityModManager.ModEntry modEntry, float dt)
        {
            if (!enabled)
            {
                return;
            }
        }
    }
}
```

# UMM window

Ctrl+F10 opens the UMM window. Its Settings tab lets you set another hotkey, but Ctrl+F10 keeps working whatever you pick. It has Mods, Logs, and Settings tabs.

The Mods tab shows each mod's name, version, requirements, on/off switch, and status. A mod that failed to load has `!!!` next to its status. If you turn off "Show this window on startup", UMM still opens the window at startup when a mod fails to load.

UMM's on/off switch and r2modman's enable/disable are separate. A mod switched off in UMM still shows as on in r2modman. r2modman disables a mod by renaming its files (`Info.json` becomes `Info.json.old`), so UMM doesn't find it and it's missing from the Mods tab. UMM shows a warning about this the first time you switch a mod off. I'd pick one of them and only manage mods from there. Turning a mod off in UMM is saved in `Config\UMM\Params.xml` when you click Save or the game closes normally, and the mod is skipped the next time you launch the game. If the game crashes before that, the change is lost. A mod that another enabled mod lists in `Requirements` still loads, because UMM turns it back on. To keep it off, switch off the mods that require it too.
