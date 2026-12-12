> Parts of this page describe Unity Inspector Mod 1.0.0, which isn't released yet.

When a mod isn't working, check Unity Mod Manager's log first, since most mod problems show up there. The native Linux version of the game also writes Unity's player log, which is for crashes and anything the UMM log doesn't explain. Steam's Windows version doesn't write one, but it leaves a crash report when it crashes.

# The UMM log

The UMM log is `Core\Log.txt` in the `UMM` folder of [your r2modman profile](Finding-the-Mods-Folder).

You can also see the most recent lines in game. Open the UMM window (Ctrl+F10 by default) and go to the **Logs** tab. That tab has **Clear**, **Open Unity log**, and **Open UMM log** buttons as well.

UMM clears `Log.txt` each time the game starts. If you need the log from a run where something went wrong, copy it somewhere before you start the game again.

If you have [`bt`](Using-the-broforce-tools-Script#bt-log) installed, `bt log` prints the UMM log in your terminal and can keep following it as the game writes to it.

While the game is running, UMM adds new lines to the file about twice a second. That timer counts game time, so at half speed it's about once a second. While the game is paused with [Runtime Unity Editor](#runtime-unity-editor)'s `||` button, the file doesn't update until 100 new lines have built up or the game closes, but the Logs tab still shows them. If you open it in an editor that reloads files when they change, like Visual Studio Code, you can watch it update live.

UMM only writes the file once the main menu has loaded. So if the game crashes during startup the file can be missing or empty, and a crash later on can cut off the last lines. In either of those cases, check [the player log or the crash report](#the-player-log-and-crash-reports).

## Reading the UMM log

Lines from UMM itself start with `[Manager]`. Lines from a mod start with that mod's `Id` in brackets. Here's part of the log from starting the game:

```
[Manager] Loading mods.
[Swap Bros Mod] Version '2.1.5'. Loading.
[Swap Bros Mod] Active.
[Control Enemies Mod] To skip (disabled).
[Utility Mod] Version '2.4.1'. Loading.
[Utility Mod] Active.
[Manager] FINISH. SUCCESSFUL LOADED 11/11 MODS.
```

The numbers on the last line are how many mods loaded without an error and how many mods UMM found. A mod that's switched off still counts as loaded. If the first number is lower than the second, a mod failed to load, and you'll usually find its `[Error]` lines above. Some failures don't log an `[Error]` line under the mod's `Id`, though. An entry method that returns `false` or can't be found only logs `Not loaded.` (along with `Method '...' not found.` for the second one), so search for `Not loaded.` too. An `Info.json` that can't be read, or a second mod with the same `Id`, shows up as a `[Manager] [Error]` line instead.

These are some of the load errors you can get, for a mod whose `Id` is `My Mod`:

- `[My Mod] [Error] Required mod 'RocketLib' missing.`
- `[My Mod] [Error] File '...\My Mod.dll' not found.`
- `[My Mod] [Error] Error trying to call 'My_Mod.Main.Load'.`, the first of the three lines in [Entry method](Unity-Mod-Manager-Reference#entry-method)

They come from the mod's `Info.json` or its entry method. You can read more about both on the [Unity Mod Manager Reference](Unity-Mod-Manager-Reference) page.

# The player log and crash reports

The native Linux version of the game writes Unity's player log to `~/.config/unity3d/Free Lives/Broforce/Player.log`. The **Open Unity log** button in UMM's Logs tab opens this file too. Unity starts it fresh each time the game launches.

The player log has Unity's own messages and errors, anything logged with Unity's `Debug.Log`, and any exception that nothing caught, along with its stack trace. If the game crashes, the crash is at the end of the file. It also has a copy of each line from the UMM log. You'll want to check it when the game crashes or closes, when the UMM log is missing, or when the UMM log doesn't have anything about the problem.

Steam's Windows version doesn't write a player log, on Windows or through Proton, so Unity's messages, `Debug.Log` output and exceptions that nothing caught aren't written to any file. Log through [your mod's logger](#logging-from-your-mod) and catch exceptions yourself to get [their stack trace into the UMM log](#getting-the-stack-trace-into-the-umm-log).

You can still get all three into the UMM log by installing [Utility Mod](https://thunderstore.io/c/broforce/p/AlexN/Utility_Mod/) and turning on its "Capture Unity Logs" option (off by default). It copies `Debug.Log` output along with Unity's own messages, warnings, errors and exceptions, and each error and exception gets the stack trace Unity gives for it.

When Steam's Windows version crashes, it leaves `error.log` and `crash.dmp` in a `Crash_<start time>` folder inside its `Crashes` folder:

| Platform | Crashes folder |
| --- | --- |
| Windows | `%USERPROFILE%\AppData\LocalLow\Free Lives\Broforce\Crashes\` |
| Linux, Windows version through Proton | `steamapps/compatdata/274190/pfx/drive_c/users/steamuser/AppData/LocalLow/Free Lives/Broforce/Crashes/` in the Steam library Broforce is installed in |

With Proton it's the Windows path, just inside Broforce's Proton prefix. The default Steam library is `~/.local/share/Steam/`.

# Logging from your mod

To log from your mod, use the logger on the `ModEntry` that UMM gives your entry method. If you followed [Creating a Unity Mod Manager Mod for Broforce](Creating-a-Unity-Mod-Manager-Mod-for-Broforce), that's kept in `Main.mod`, and there's a `Main.Log` helper on that page too. With `Main.mod` you can log messages, warnings, and errors like this:

```csharp
Main.mod.Logger.Log("Spawned the bro");
Main.mod.Logger.Warning("No enemies left to target");
Main.mod.Logger.Error("Couldn't load the sprite");
```

Those show up in the UMM log like this, for a mod whose `Id` is `My Mod`:

```
[My Mod] Spawned the bro
[My Mod] [Warning] No enemies left to target
[My Mod] [Error] Couldn't load the sprite
```

UMM doesn't log Unity's `Debug.Log` output, so use your mod's logger instead. [The player log and crash reports](#the-player-log-and-crash-reports) says where you can still find it on each version.

If you're making a custom bro, BroMaker has its own `BMLogger`, which is covered on the [Bro-Maker wiki's Debugging page](https://github.com/Broforce-Modding/Bro-Maker/wiki/Debugging).

## Getting the stack trace into the UMM log

`Logger.LogException(ex)` only writes the exception's type and message to the UMM log, without the stack trace:

```
[My Mod] [Exception] NullReferenceException - Object reference not set to an instance of an object
```

If an exception is thrown inside one of your UMM callbacks, like `OnUpdate` or `OnGUI`, UMM catches it and writes one line with the name of the callback. That doesn't have the stack trace either:

```
[My Mod] [Exception] OnUpdate: NullReferenceException - Object reference not set to an instance of an object
```

UMM doesn't catch exceptions thrown inside Harmony patches, so it doesn't log them. [The player log and crash reports](#the-player-log-and-crash-reports) says where you can still find them, with their stack trace, on each version. And if your entry method throws, the UMM log shows the `Error trying to call` line from above and your mod doesn't load.

To get the whole stack trace into the UMM log, catch the exception yourself and log `ex.ToString()`:

```csharp
static void OnUpdate(UnityModManager.ModEntry modEntry, float dt)
{
    try
    {
        CheckWallBehind(0, 5);
    }
    catch (Exception ex)
    {
        Main.mod.Logger.Log("Error in OnUpdate: " + ex.ToString());
    }
}
```

You can do the same thing in a patch method or in your entry method. If the exception comes from a game method you've patched, a [finalizer](Patching-Functions-Using-Harmony#finalizers) gets it and can log it the same way.

# Reading a stack trace

A catch like that one logged this when it caught an exception in the game:

```
[Example Mod] Error in OnUpdate: System.IndexOutOfRangeException: Array index is out of range.
  at Map.IsBlockInvulnerable (Int32 collumn, Int32 row) [0x00000] in <filename unknown>:0 
  at ExampleMod.Main.CheckWallBehind (Int32 collumn, Int32 row) [0x00000] in <filename unknown>:0 
  at ExampleMod.Main.OnUpdate (UnityModManagerNet.ModEntry modEntry, Single dt) [0x00000] in <filename unknown>:0 
```

The first line after your message is the exception's type and message. A `NullReferenceException` means something you used was null, and an `IndexOutOfRangeException` means an array index was outside of the array.

Each `at` line is a method. The top one is where the exception was thrown, and each line was called by the line under it. The trace stops at the method that caught the exception, which is `OnUpdate` here.

Most of the game's classes don't have a namespace, like `Map.IsBlockInvulnerable`. Your classes will have your mod's namespace, like `ExampleMod.Main`. Some of the game's classes do have one though, like `Networking.Networking` or the ones under `World.Generation` and `Localisation`, so a line with a namespace isn't always from a mod.

In this trace the exception is thrown inside the game's `Map.IsBlockInvulnerable`, but the bug is in the first line from the mod, `CheckWallBehind`, which passed it a column outside the map. You can look up the game's method in the [decompiled code](Viewing-Broforce's-Code) to see what it expects.

Parameter types use their .NET names, so `Int32` is `int` and `Single` is `float`.

There aren't any line numbers. Each line ends with `[0x00000] in <filename unknown>:0`, so the method name is all you have to go by. If it's a long method, you can add some log lines to it to narrow down where it's failing.

When a stack trace goes through a game method you've patched, the patched method shows up as a `(wrapper dynamic-method)` line. For example, with one patch on `Player.GetInput` you'd see this:

```
at (wrapper dynamic-method) MonoMod.Utils.DynamicMethodDefinition.Player.GetInput_Patch1 (...)
```

The number after `_Patch` counts the prefixes, postfixes and finalizers on the method from every mod.

If the exception came from your prefix, postfix or finalizer, or something it called, your patch method is the line above it. If the game method's own code threw, there's no line for it, because Harmony copies the original method's code into that wrapper. The line above is then a game method it called, or nothing if the exception was thrown right in the method.

# Finding the mod causing the problem

If the game breaks with several mods installed and it's not clear which one is doing it, you can narrow it down in r2modman.

In r2modman's Installed list, switch off about half of your mods, then start the game and check if the problem is still there. Keep halving whichever group has the problem until you're down to one mod. UMM itself can't be switched off. To check the game without UMM or any mods, pick **Start vanilla** from the arrow next to r2modman's **Start modded** button.

If you switch off a library like RocketLib or BroMaker, r2modman will offer to switch off the mods that depend on it as well. Pick **Disable all (recommended)**.

r2modman switches a mod off by renaming its files with `.old` on the end, so UMM doesn't find its `Info.json`. UMM also has its own on/off switch for each mod in the **Mods** tab of the UMM window, so check that tab too. [UMM window](Unity-Mod-Manager-Reference#umm-window) covers how it and r2modman's switch relate.

Mods you built and installed yourself aren't r2modman packages, so they won't show up in its list. You can switch those off in UMM's Mods tab, or move their folder out of `Mods`. A mod with an `OnToggle` callback switches off right away, and others the next time you launch the game. The switch is only saved when you click Save or the game closes normally though, and a mod that another enabled mod lists in `Requirements` gets switched back on. Moving the folder out always works.

If the native Linux version freezes when your mods load, with a `malloc()` or `free()` error in the game's output, the likely cause is the game's own Steam library rather than one of your mods. The Linux part of the Steam guide [How to Install Mods for Broforce](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447) covers the ways around it, under "If the Linux version freezes with mods".

If the problem is two mods patching the same game method, [Patching Functions Using Harmony](Patching-Functions-Using-Harmony) has a section on that.

Once you know which mod it is, check its Thunderstore page for who made it or a link to report the problem.

# Asking for help

You can ask for help in the `bf-mods` channel on the [Free Lives Discord](https://discord.gg/freelives). It helps to send:

- The UMM log (`Log.txt`) from the run that had the problem. It gets cleared when the game starts, so copy it before you start the game again.
- On the native Linux version, the player log as well if the game crashed or closed, or if the UMM log doesn't show anything.
- On Steam's Windows version, `error.log` and `crash.dmp` from the crash's folder if the game crashed.
- Your mod list. In r2modman, click **Export profile** and then **Export to code**, which gives you a code someone else can import to get the same mods.
- What you did and what happened.
- If it's your own mod, the code for the method the stack trace points to.

# Runtime Unity Editor

If you want to look at or change the game's objects while it's running, without adding a bunch of log lines, you can use Runtime Unity Editor. You can install the Runtime Unity Editor package from [Thunderstore](https://thunderstore.io/c/broforce/p/AlexN/Runtime_Unity_Editor/) through r2modman like any other mod.

It opens with F12 by default. I'd recommend changing that to F11, because F12 is also Steam's default screenshot key. You can change it in Runtime Unity Editor's options in the UMM window, under the "Open/close runtime editor" setting.

The first time you open it there are several windows. You can close most of them, but keep the object browser on the right.

![Runtime Unity Editor the first time it's opened](https://raw.githubusercontent.com/Broforce-Modding/Bro-Maker/main/images/wiki/rue-initial-window.png)

## Object browser

The object browser lists the GameObjects in the scene and their components. With **Mouse inspect** turned on in the bar at the bottom, you can middle-click something in the game to select it in the object browser. Middle-clicking again cycles between that object and any UI elements under the cursor. It only picks the nearest object with a collider, so you can't get to objects behind it this way. To get to one of those, type its name, or the name of one of its components, into the **Search** box at the top of the object browser. Here a bro is selected:

![The object browser with a bro selected and its components listed](https://raw.githubusercontent.com/Broforce-Modding/Bro-Maker/main/images/wiki/rue-object-browser.png)

The components listed (`Transform`, `MeshFilter`, `MeshRenderer`, `SpriteSM`, `Rambro`) are the ones on the bro's GameObject. The one named after the bro's class has the bro's logic. That's `Rambro` here, or your class name if it's a custom bro.

## Inspector

Click on a component to open it in the inspector. It shows the component's fields and methods, and you can change the fields and call the methods while the game is running.

![The inspector showing the Rambro component](https://raw.githubusercontent.com/Broforce-Modding/Bro-Maker/main/images/wiki/rue-component-inspector.png)

For example, if you want to try a different fire rate without restarting the game, you can type the field name into the filter at the top, or just scroll to it, and set a new value.

![The inspector filtered down to one field with a new value set](https://raw.githubusercontent.com/Broforce-Modding/Bro-Maker/main/images/wiki/rue-inspector-filter.png)

## Time controls

The bar at the bottom also has time controls. `>` resumes the game, `||` pauses it, and the number is the game speed, so 0.5 is half speed and 2 is double speed.

![The time controls in the bar at the bottom](https://raw.githubusercontent.com/Broforce-Modding/Bro-Maker/main/images/wiki/rue-time-controls.png)

Slowing the game down is useful for watching fast projectiles, or for checking that each frame of an animation is playing. You can also pause the game and middle-click a projectile to select it, then change its values and resume to see what that does. That only works for projectiles with a collider. Grenades and Rambro's bullets (`BulletRambro`) don't have one, so you can't middle-click those. You can still select one by pausing the game, typing `BulletRambro` or `Grenade` into the **Search** box at the top of the object browser, and clicking it in the list.

# Unity Inspector Mod

The [Unity Inspector Mod](https://github.com/alexneargarder/BroforceMods/tree/master/Unity%20Inspector%20Mod) is the game side of the `unity-inspector-mcp` MCP server. Once you have both installed, an AI agent like Claude Code, or any other MCP client, can look at GameObjects and their components, change their fields and run C# code inside the game while it's running.

## Installing

The server's [README](https://github.com/Broforce-Modding/unity-inspector-mcp) covers installing the mod and the server, and connecting your MCP client to the server.
