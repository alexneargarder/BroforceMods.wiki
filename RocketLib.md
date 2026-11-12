> This page describes RocketLib 2.4.4, which isn't released yet.

Gorzontrok made RocketLib as a library for other Broforce mods. The source is on [GitHub](https://github.com/Gorzontrok/RocketLib), and the package is on [Thunderstore](https://thunderstore.io/c/broforce/p/RocketLib/RocketLib/) as `RocketLib-RocketLib`.

These parts of RocketLib have their own pages:
- [Keybindings](RocketLib-Keybindings) - keybindings that each player can rebind, for keyboard, mouse and controller
- [Mod Settings](RocketLib-Mod-Settings) - settings files with versions and migration, JSON converters for Unity types, and helpers for the settings window

# Adding RocketLib to a project

If you're creating the project with `bt create` from the [broforce-tools script](Using-the-broforce-tools-Script), pass `--with-rocketlib` and it'll put a RocketLib reference in the project's `.csproj`.

If your project already uses the build system, add this reference to the `.csproj` yourself:

```xml
<Reference Include="RocketLib">
  <HintPath>$(RocketLibPath)</HintPath>
</Reference>
```

`RocketLibPath` is a build property, you can find where it points and how to change it under [RocketLibPath and BroMakerLibPath](The-Build-System#rocketlibpath-and-bromakerlibpath) on The Build System page.

If you set up your project [by hand in Visual Studio](Creating-a-Unity-Mod-Manager-Mod-for-Broforce), add `RocketLib.dll` as a reference. You can find it in RocketLib's folder in the [Mods folder](Finding-the-Mods-Folder) of your r2modman profile.

You'll also need RocketLib installed in the r2modman profile you test with.

If you're [releasing on Thunderstore](Releasing-on-Thunderstore) and packaging with the [broforce-tools script](Using-the-broforce-tools-Script), `bt init-thunderstore` and `bt package` see the RocketLib reference in your `.csproj` and add `RocketLib-RocketLib-<version>` to the package's dependencies.

# Info.json

List RocketLib in both `Requirements` and `LoadAfter` in your mod's `Info.json`. RocketLib's entry is just its Id, `"RocketLib"`:

```json
{
  "Requirements": ["RocketLib"],
  "LoadAfter": ["RocketLib"]
}
```

The general rules for these fields are on the [Unity Mod Manager Reference](Unity-Mod-Manager-Reference) page, which also has a [complete `Info.json` for a mod that uses RocketLib](Unity-Mod-Manager-Reference#example).

# Namespaces

Here's which namespace each of these parts is in:

| Namespace | What's in it | Page |
| --- | --- | --- |
| `RocketLib` | `AllModKeyBindings`, `KeyBindingForPlayers`, `KeyBinding`, `RGUI`, extension methods for `GameObject`, `Component`, `Unit` and other game types | [Keybindings](RocketLib-Keybindings), [Mod Settings](RocketLib-Mod-Settings) |
| `RocketLib.Settings` | `JsonModSettings`, `XmlModSettings`, `SettingsRecovery` | [Mod Settings](RocketLib-Mod-Settings) |
| `RocketLib.JsonConverters` | Converters for `Color`, `Vector2`, `Vector3`, `Rect` | [Mod Settings](RocketLib-Mod-Settings) |
| `RocketLib.UMM` | `WindowScaling` | [Mod Settings](RocketLib-Mod-Settings) |

# What RocketLib fixes for players

Everyone who has RocketLib installed gets these:
- RocketLib keeps Unity Mod Manager's window and [RuntimeUnityEditor's](Debugging-and-Logs#runtime-unity-editor) window open while the game is paused.
- At startup it checks the DLL of every mod switched on in UMM against the installed RocketLib and BroMaker. If a mod uses something they don't have, RocketLib puts a warning in the log and shows a notification with that mod's name.
- Levels and campaigns that use custom triggers from a mod that isn't installed still load, and those actions do nothing.

# Logging

RocketLib's own lines in the log start with `[RocketLib]`. [Debugging and Logs](Debugging-and-Logs) explains where the log is and how to read it.
