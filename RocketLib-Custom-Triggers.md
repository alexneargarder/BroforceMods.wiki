> This page describes RocketLib 2.5.0, which isn't released yet.

RocketLib lets your mod add its own actions to the level editor's triggers. They're listed in the trigger panel under **Modded Actions**, saved with the level, and run when the trigger fires the same way the game's own actions do. Your project needs a reference to RocketLib first, which is covered on the [RocketLib](RocketLib) page.

Each custom action is made of two classes:

* An info class, which holds the action's settings and draws them in the level editor.
* An action class, which runs when the trigger fires.

You register the pair with `CustomTriggerManager.RegisterCustomTrigger`. RocketLib's custom trigger classes are in the `RocketLib.CustomTriggers` namespace.

# The Info Class

The info class extends `CustomTriggerActionInfo` and has to override `ShowGUI`, which draws the action's settings in the trigger panel with Unity's `GUILayout` controls. This one is for an action that shows a message, waits a few seconds, and then sets off an explosion:

```csharp
using RocketLib.CustomTriggers;
using UnityEngine;

public class CountdownExplosionActionInfo : CustomTriggerActionInfo
{
    public string message = "RUN!";
    public float seconds = 3f;
    public int damage = 10;
    public GridPoint target = new GridPoint(0, 0);

    public override void ShowGUI(LevelEditorGUI gui)
    {
        GUILayout.Label("Message:");
        message = GUILayout.TextField(message);
        GUILayout.Label("Seconds before the explosion:");
        float.TryParse(GUILayout.TextField(seconds.ToString("0.00")), out seconds);
        GUILayout.Label("Damage:");
        int.TryParse(GUILayout.TextField(damage.ToString()), out damage);
        ShowGridPointOption(gui, target, "Set Explosion Point");
    }
}
```

RocketLib saves the info object's public fields and properties as JSON with Newtonsoft.Json, so they need to be types it can serialize. If you add a field in a later version of your mod, levels saved before that get the value the field is initialized with.

`ShowGridPointOption(gui, point, label)` draws a button with the point's current column and row. Clicking it and then clicking a block on the map sets the point. It changes the `GridPoint` object you pass in, so the field needs a value before the editor draws it, like the `new GridPoint(0, 0)` above.

# The Action Class

The action class extends `CustomTriggerAction<TInfo>`, where `TInfo` is your info class, and reads the settings through its `info` field. It has to override `Start` and `Update`. The game calls them based on the action's `state`:

* `TriggerActionState.Waiting`: the starting state. Once the action's delay has passed, the game calls `Start()` every frame for as long as the state stays `Waiting`.
* `TriggerActionState.Busy`: the game calls `Update()` every frame.
* `TriggerActionState.Done`: the game removes the action.

So `Start` should always change the state, or it keeps getting called. On an `EnemyDeath` trigger only `Done` stops it and `Start` can run again every frame while the action is `Busy`, so check that the state is `Waiting` before doing anything that should happen once, like the action below:

```csharp
using RocketLib.CustomTriggers;
using UnityEngine;

public class CountdownExplosionAction : CustomTriggerAction<CountdownExplosionActionInfo>
{
    private float timer;

    public override void Start()
    {
        base.Start();
        if (state == TriggerActionState.Waiting)
        {
            LevelTitle.ShowText(info.message, 0f);
            timer = 0f;
            state = TriggerActionState.Busy;
        }
    }

    public override void Update()
    {
        timer += Time.deltaTime;
        if (timer >= info.seconds)
        {
            Vector3 position = new Vector3(Map.GetBlocksX(info.target.CollumnAdjusted), Map.GetBlocksY(info.target.RowAdjusted), 0f);
            TriggerManager.CreateScriptedExplosion(position, info.damage);
            state = TriggerActionState.Done;
        }
    }
}
```

A point set in the editor is in the level file's grid. `CollumnAdjusted` and `RowAdjusted` give it in the loaded map's grid, which is what `Map.GetBlocksX` and `Map.GetBlocksY` take to get a world position.

The editor's **Delay** and **Only On Hard Mode** settings work on custom actions the same as on the game's actions, and the game applies them when the trigger fires. A level start action with **Run at level start** on runs when the level loads.

In an online game, when a trigger fires every player's game runs its actions. That's fine for a local effect like the explosion above, but an action that spawns something over the network would spawn it once per player, so check `Connect.IsHost` first in that case. [Multiplayer and Online Play](Multiplayer-and-Online-Play) covers spawning in online games.

# Registering the Trigger

Register your triggers in your mod's `Load` method:

```csharp
using RocketLib.CustomTriggers;
using UnityModManagerNet;

public static class Main
{
    static bool Load(UnityModManager.ModEntry modEntry)
    {
        CustomTriggerManager.RegisterCustomTrigger(
            typeof(CountdownExplosionAction),
            typeof(CountdownExplosionActionInfo),
            "My Mod - Countdown Explosion",
            "My Mod");
        return true;
    }
}
```

| Parameter | Purpose |
|---|---|
| `customTriggerActionType` | Your action class. |
| `customTriggerActionInfoType` | Your info class. |
| `actionName` | The name on the action's button in the editor. Levels store this name to find your classes again, so it has to be unique, and it shouldn't change once people have made levels with it. |
| `tag` | The heading the action is listed under in **Modded Actions**. |
| `priority` | Optional, 0 by default. Actions with a higher priority are listed first within their tag. |

Registering a name that's already registered throws `Custom trigger with name '<name>' is already registered`.

For a custom bro, make the same call in an override of `RegisterCustomTriggers()` in your `CustomHero` class instead. BroMaker calls it for each custom bro while it loads.

# Actions That Run at Level Start

`LevelStartTriggerActionInfo` and `LevelStartTriggerAction<TInfo>` are for actions that do one thing and finish. The info class adds a **Run at level start** toggle, which is on by default, so call `base.ShowGUI(gui)` in your `ShowGUI` to draw it. The action class replaces `Start` and `Update` with one method, `ExecuteAction(bool isLevelStart)`, and sets the state to `Done` for you.

With **Run at level start** on, `ExecuteAction(true)` runs while the level loads, whether or not the trigger ever fires, and firing the trigger later does nothing. With it off, `ExecuteAction(false)` runs when the trigger fires.

```csharp
using RocketLib.CustomTriggers;
using UnityEngine;

public class GravityActionInfo : LevelStartTriggerActionInfo
{
    public float gravityScale = 0.5f;

    public override void ShowGUI(LevelEditorGUI gui)
    {
        base.ShowGUI(gui);
        GUILayout.Label("Gravity scale:");
        float.TryParse(GUILayout.TextField(gravityScale.ToString("0.00")), out gravityScale);
    }
}

public class GravityAction : LevelStartTriggerAction<GravityActionInfo>
{
    protected override void ExecuteAction(bool isLevelStart)
    {
        if (isLevelStart)
        {
            CustomTriggerStateManager.SetForLevelStart("MyMod.GravityScale", info.gravityScale);
        }
        else
        {
            CustomTriggerStateManager.SetDuringLevel("MyMod.GravityScale", info.gravityScale);
        }
    }
}
```

# Sharing State With the Rest of Your Mod

`CustomTriggerStateManager` holds values by key, so your actions can set something that the rest of your mod reads, like a Harmony patch that changes gravity in the example above:

```csharp
float gravityScale = CustomTriggerStateManager.Get("MyMod.GravityScale", 1f);
```

`Get` returns the default you pass in when the key isn't set. `Get` casts the stored value to the type you read it as, so reading it as another type throws an `InvalidCastException`.

There are two ways to set a value:

* `SetDuringLevel` sets it right away.
* `SetForLevelStart` holds it until the level starts, then sets it. Use this one in actions that run at level start.

RocketLib clears every value each time a level starts or restarts, and each time you switch the level editor to play mode. Level start actions run again on a restart, so the values they set with `SetForLevelStart` come back each time.

To run code at the next level start, register a callback:

```csharp
CustomTriggerStateManager.RegisterLevelEndAction(SaveProgress);
CustomTriggerStateManager.RegisterLevelStartAction(ApplyGravity);
```

At the next level start, RocketLib runs the level end callbacks, clears the values, sets the held ones, and then runs the level start callbacks. Each callback runs once and is then removed, so register it again if you need it for the next level.

# Levels With a Trigger That Isn't Installed

A level that uses an action from a mod that isn't installed still loads, and that action does nothing when its trigger fires. RocketLib logs a warning for each missing trigger every time the level or campaign file is read:

```
[RocketLib] [Warning] Level uses custom trigger 'My Mod - Countdown Explosion', which no installed mod provides. Its actions will do nothing.
```

The same happens when the trigger is installed but the action's saved settings can't be read into its info class, for example when you change a field's type and an old value doesn't convert to it. That warning starts with `Couldn't read the settings of custom trigger 'My Mod - Countdown Explosion', so its actions will do nothing:` and ends with the error.
