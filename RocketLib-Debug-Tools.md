> This page describes RocketLib 2.5.0, which isn't released yet.

RocketLib has these tools for debugging a mod while the game is running: `DrawDebug` draws lines and shapes in the game world, `ObjectComparer` lists the differences between two objects, and `ScreenLogger` shows log messages on screen. Logging in general, and where the log files are, is covered on [Debugging and Logs](Debugging-and-Logs).

Calling them from your mod needs a reference to `RocketLib.dll`, which is covered on the [RocketLib](RocketLib) page.

# Drawing Lines and Shapes

`DrawDebug` lets you draw lines and shapes in the game world, which is useful for seeing hitboxes, ranges or positions while you're testing. It's in `RocketLib.Utils`.

**DrawLine** draws a line from one point to another:

```csharp
// 0.3f = line width
DrawDebug.DrawLine("myLine", startPosition, endPosition, Color.red, 0.3f);
```

**DrawRectangle** draws the outline of a rectangle from two opposite corners:

```csharp
DrawDebug.DrawRectangle("myRect", corner1, corner2, Color.green, 0.3f);
```

**DrawCrosshair** draws a crosshair at a position:

```csharp
// 10f = distance from the center to the end of each line
DrawDebug.DrawCrosshair("myCrosshair", center, 10f, Color.yellow, 0.3f);
```

The width is optional for all three and defaults to `0.3f`.

The first parameter is an ID string. Drawing with an ID that's already in use moves the existing line or shape instead of creating a new one, so if you call these every frame with the same ID, for example from your bro's `Update`, the drawing follows whatever you're tracking:

```csharp
Vector3 position = bro.transform.position;
DrawDebug.DrawRectangle("broBox", position + new Vector3(-8f, 0f, 0f), position + new Vector3(8f, 24f, 0f), Color.green);
```

A shape stays where it was last drawn until the scene changes or you destroy its `LineRenderer`, which `DrawDebug.lines` holds by ID:

```csharp
LineRenderer line;
if (DrawDebug.lines.TryGetValue("myLine", out line) && line != null)
{
    UnityEngine.Object.Destroy(line.gameObject);
}
```

A crosshair is two lines stored under its ID with `1` and `2` added to the end, so `"myCrosshair1"` and `"myCrosshair2"` above.

# Comparing Objects

`ObjectComparer.Compare(obj1, obj2)`, in `RocketLib.Utils`, returns a `List<Difference>`, one for each value that's different between the two objects. A `Difference` has the value's `PropertyPath`, the names of the members leading to it separated by `.` (with an index like `[0]` for an element of a collection), and `Value1` and `Value2`, the value in each object as a string.

```csharp
List<Difference> differences = ObjectComparer.Compare(vanillaProjectile, myProjectile);
foreach (Difference difference in differences)
{
    mod.Logger.Log(difference.ToString());
}
```

It compares public fields and public properties, going into objects they hold up to 10 levels deep.

Two extension methods, in the global namespace, write a comparison to the UMM log:

```csharp
vanillaProjectile.PrintDifferences(myProjectile);
myProjectile.GenerateMatchingCode(vanillaProjectile);
```

`obj1.PrintDifferences(obj2)` logs each difference with the value from `obj1` first:

```
[RocketLib] Starting comparison of type <type>
[RocketLib] Found <N> differences:
[RocketLib]   <path> : '<value in obj1>' → '<value in obj2>'
```

`obj1.GenerateMatchingCode(obj2)` logs the assignments that would give `obj1` the values `obj2` has, to paste into `obj1`'s class:

```
[RocketLib] Generating matching code for type <type>
[RocketLib] // Code to match <N> differences:
[RocketLib] // Copy and paste the following code inside the target class:
[RocketLib] 
[RocketLib] this.<path> = <value>;
```

It writes an assignment, like `this.damageType = DamageType.Fire;`, for each difference in a settable value that's a whole number, `float`, `double`, `bool`, `string`, enum, `Vector2`, `Vector3`, `Vector4`, `Quaternion`, `Color`, `Color32` or `Rect`, or a nullable one of these.

For projectiles and grenades, there's a shortcut in `RocketLib.Extensions`. `CompareToDefaultProjectile()` and `CompareToDefaultGrenade()` create a new `Projectile` or `Grenade` that only has the values from the class's code, and log the differences from it to yours with `PrintDifferences`. That shows which values a prefab or your own code changed:

```csharp
myProjectile.CompareToDefaultProjectile();
myGrenade.CompareToDefaultGrenade();
```

# On-Screen Log

`ScreenLogger` shows log messages in the top left corner of the screen while you play. It's off by default. Open the Unity Mod Manager window in game, open RocketLib's settings, and tick **Enable OnScreenLog** on the **Main** tab. The **Screen Logger** tab has more of its settings, including these:

* **Clear Log on screen** removes the lines on screen. Pressing **F7** in game does the same.
* **Show Unity Mod Manager Log**, on by default, shows every line written to the UMM log, so the lines your mod writes with `mod.Logger.Log` show up on screen too.

To write to it from your mod, use `ScreenLogger.Instance`, in `RocketLib.Loggers`:

```csharp
ScreenLogger.Instance?.Log("Damage dealt: " + damage);
ScreenLogger.Instance?.Log("Bro is out of special ammo", RLogType.Warning);
ScreenLogger.Instance?.ExceptionLog("Failed to spawn the projectile", ex);
```

The lines written through `ScreenLogger` are listed on the **Log** tab of RocketLib's settings, and saved to a `Logs` folder in RocketLib's own folder in `Mods` ([Finding the Mods Folder](Finding-the-Mods-Folder)), in a file named after the date in UTC.
