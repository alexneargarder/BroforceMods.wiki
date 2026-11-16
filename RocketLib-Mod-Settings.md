> This page describes RocketLib 2.4.4, which isn't released yet.

RocketLib has two base classes for your mod's settings, both in `RocketLib.Settings`. `JsonModSettings` saves to a JSON file with a version number, and migrates the file when you raise its version. `XmlModSettings` uses Unity Mod Manager's own XML settings and can recover a damaged file.

I'd use `JsonModSettings` for a new mod, since it can save a `Dictionary` and migrate players' files when you change the layout of your settings. If your mod already uses Unity Mod Manager's `ModSettings`, make your class inherit from `XmlModSettings` instead. That's a small change since it inherits from `ModSettings` itself, and when the settings file doesn't load, your mod keeps the settings that still parse, where `ModSettings` alone gives it the defaults for all of them. `ModSettings` on its own, which [Settings](Unity-Mod-Manager-Reference#settings) covers, is enough if your mod doesn't use RocketLib.

There are also JSON converters for Unity types, and `RGUI` and `WindowScaling` for the settings window. Your project needs a [reference to RocketLib](RocketLib) for any of these.

# Where the files are

Settings files go in your mod's settings folder, `modEntry.ConfigPath`, which [Settings](Unity-Mod-Manager-Reference#settings) on the Unity Mod Manager Reference covers.

`JsonModSettings` writes `Settings.json` by default, you can override `FileName` to change it. `XmlModSettings` writes `Settings.xml`.

# JsonModSettings

Make a class that inherits from `JsonModSettings`, and its public fields and properties become your settings. Put `[JsonIgnore]` on one if you want to leave it out.

Load it with `JsonModSettings.Load<T>(modEntry)` in your mod's `Load`. If there isn't a file you get the defaults. If the file can't be read, it logs `Can't read` with the path and the exception, copies the file to `Settings.json.bak` and returns the defaults. A setting whose value can't be converted to its type gets its default and the others still load, with a `Can't read setting` warning in the log and a copy of the file in `Settings.json.bak`. If an item in a list, set or dictionary can't be converted, it's left out and the collection loads its other items, with the same warning and copy of the file.

A list, set or dictionary in the file replaces the items your class gives it by default, and a collection the file doesn't have keeps its default items. A player's file holds a collection the way your mod saved it, so an item you add to a default in a later version goes in [`MigrateJson`](#changing-your-settings-between-versions).

`settings.Save(modEntry)` writes the file. Your changes don't get saved automatically, so call it from `OnSaveGUI`.

```csharp
using RocketLib.Settings;
using UnityModManagerNet;

public class Settings : JsonModSettings
{
    public bool showTimer = true;
    public float timerScale = 1f;
}

static class Main
{
    public static Settings settings;

    static bool Load(UnityModManager.ModEntry modEntry)
    {
        settings = JsonModSettings.Load<Settings>(modEntry);
        modEntry.OnSaveGUI = OnSaveGUI;
        return true;
    }

    static void OnSaveGUI(UnityModManager.ModEntry modEntry)
    {
        settings.Save(modEntry);
    }
}
```

A basic subclass like this compiles without a reference to `Newtonsoft.Json.dll`, but `[JsonIgnore]`, overriding `MigrateJson` and the converters all need one. A mod project made with `bt create` doesn't have that reference. The DLL is already in the `libs` folder your [LibPath](The-Build-System#libpath) points to, so you can add it to your `.csproj` with the other references:

```xml
<Reference Include="Newtonsoft.Json">
  <HintPath>$(LibPath)\Newtonsoft.Json.dll</HintPath>
</Reference>
```

For a project you set up by hand, you can get `Newtonsoft.Json.dll` from the [libs folder](https://github.com/alexneargarder/BroforceMods/tree/master/libs) of the BroforceMods repo. RocketLib loads its own copy in game, so don't include it in your mod.

# Changing your settings between versions

Every settings file stores a `SettingsVersion`. `CurrentVersion` on your class is the version your code expects. It's 1 by default, and you override it to change it.

On load, if the file's `SettingsVersion` is lower than `CurrentVersion`, RocketLib logs a line like `Migrating settings from v1 to v2` and calls `MigrateJson(JObject json, int fromVersion)` with the file's JSON. Then it saves the migrated file straight away.

In `MigrateJson` you edit `json` to turn the old data into your current layout, like copying a renamed field over or filling in a field that wasn't there before.

Use separate `if (fromVersion < 2)` and `if (fromVersion < 3)` blocks, not `else if`, so that a file that's several versions old goes through every step.

If `MigrateJson` throws, the log shows `Migration failed:` and the exception's message. The old file gets copied to `Settings.json.bak` (the file name plus `.bak`), and your mod gets the defaults.

Fields your class doesn't have get dropped the next time the file is saved.

In this example version 2 renames `timerScale` to `timerSize`:

```csharp
using Newtonsoft.Json.Linq;
using RocketLib.Settings;

public class Settings : JsonModSettings
{
    protected override int CurrentVersion => 2;

    public bool showTimer = true;
    public float timerSize = 1f;

    protected override void MigrateJson(JObject json, int fromVersion)
    {
        if (fromVersion < 2)
        {
            JToken oldScale = json["timerScale"];
            if (oldScale != null)
            {
                json["timerSize"] = oldScale;
            }
        }
    }
}
```

# XmlModSettings and SettingsRecovery

`XmlModSettings` inherits from Unity Mod Manager's `ModSettings`, so it uses the same XML file and saves with the inherited `Save(modEntry)`.

```csharp
using RocketLib.Settings;

public class Settings : XmlModSettings
{
    public bool showTimer = true;
    public float timerScale = 1f;
}
```

Then load it in `Load`:

```csharp
settings = XmlModSettings.Load<Settings>(modEntry);
```

When the file loads, each list gets the file's items added after its default items. Your mod saved those default items in the file too, so a list that starts with items gets another copy of them each time the settings are loaded and saved. Give a list no default items, or use an array, which loads only the file's items.

If the file is there but doesn't load, for example when a field's type changed and its old value doesn't parse, `XmlModSettings.Load` logs a warning and runs `SettingsRecovery`. It keeps every setting that still parses, and the rest get their default values, with a copy of the file in `Settings.xml.bak`. A list it recovers holds only the file's items. The warning is logged under RocketLib's name:

```
[RocketLib] [Warning] Couldn't read <path> (<error>), recovering what it still holds and using defaults for the rest.
```

# Unity types in JSON

`RocketLib.JsonConverters` has converters for a few Unity types:
- `ColorJsonConverter` writes `r`, `g`, `b`, `a`
- `Vector2Converter` writes `x`, `y`
- `Vector3Converter` writes `x`, `y`, `z`
- `RectConverter` writes `x`, `y`, `width`, `height`

`JsonModSettings` doesn't apply them itself, you have to put `[JsonConverter(typeof(...))]` on the field.

```csharp
using Newtonsoft.Json;
using RocketLib.JsonConverters;
using RocketLib.Settings;
using UnityEngine;

public class Settings : JsonModSettings
{
    [JsonConverter(typeof(ColorJsonConverter))]
    public Color timerColor = Color.white;

    [JsonConverter(typeof(Vector2Converter))]
    public Vector2 timerPosition = new Vector2(20f, 20f);
}
```

# The settings window

`RGUI`, which is in the `RocketLib` namespace, has helpers for Unity Mod Manager `OnGUI` code. `ArrowList`, `Tab` and the sliders return the value after the player's input, so assign it back to your setting.
- `ArrowList(string[] StringsArray, int selected)` draws a label between `<` and `>` buttons and returns the selected index. There's also an overload with a `float` width.
- `Tab(string[] Strings, int Number, int Space, int TabWidth, bool scaleWithWindow = false)` draws a row of tab buttons and returns the selected tab.
- `HorizontalSlider(string text, float value, float minValue, float maxValue, float sliderWidth = 500f)` draws a label, the current value and a slider. `HorizontalSliderInt(...)` takes the same arguments for an `int`.
- `LabelCenteredHorizontally(GUIContent content, GUIStyle style = null, params GUILayoutOption[] options)` draws a label centered in its row.
- `Unexpanded` is a `GUILayoutOption[]` that stops a control from expanding in width or height.

`WindowScaling` is in `RocketLib.UMM`. It sizes controls relative to a Unity Mod Manager window that's 1200 pixels wide.
- Call `TryCaptureWidth()` at the top of `OnGUI` and return if it's false. It measures the window on the first frame and returns false for that frame, then true after that.
- `ScaledWidth(float width)` returns a `GUILayoutOption` width scaled by `ScaleFactor`, which is the window width divided by 1200. `ScaledSpace(float width)` adds scaled space.
- `Enabled` turns scaling with the window width on and off, and it's true by default. It's shared by every mod, and RocketLib sets it from its own "Scale UI with window width" option whenever its settings are drawn. So if your mod has its own option for this, set `Enabled` at the top of your `OnGUI`.

Here's an example `OnGUI`, with `showTimer`, `timerSize` and `corner` fields on the settings class:

```csharp
static readonly string[] corners = { "Top Left", "Top Right", "Bottom Left", "Bottom Right" };

static void OnGUI(UnityModManager.ModEntry modEntry)
{
    if (!WindowScaling.TryCaptureWidth())
    {
        return;
    }

    settings.showTimer = GUILayout.Toggle(settings.showTimer, "Show timer");
    settings.timerSize = RGUI.HorizontalSlider("Timer size", settings.timerSize, 0.5f, 3f);
    settings.corner = RGUI.ArrowList(corners, settings.corner, 200f);
    if (GUILayout.Button("Reset", WindowScaling.ScaledWidth(150)))
    {
        settings = new Settings();
    }
}
```
