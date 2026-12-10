Each RocketLib keybinding has a separate binding for each of the four players, and players change them from Unity Mod Manager's window. A binding can be a keyboard key, a mouse button, or a controller button, stick or trigger.

The classes are in the `RocketLib` namespace, and your project needs a [reference to RocketLib](RocketLib).

# Creating a keybinding

`AllModKeyBindings.LoadKeyBinding(string modName, string keyName)` returns a `KeyBindingForPlayers`. If there's a saved binding under that mod name and key name you get that one back, otherwise it creates an empty one.

Pass the same mod name and key name every time the game launches, since the saved binding is stored under that pair. The `Id` from your mod's `Info.json` works well as the mod name.

Call it from your mod's `Load`, or on the line that declares the field, which is called a static field initializer:

```csharp
static KeyBindingForPlayers tauntKey = AllModKeyBindings.LoadKeyBinding("Example Mod", "Taunt");
```

RocketLib also has to be in the `Requirements` list in your `Info.json`, as shown on the [RocketLib](RocketLib) page. Without that your mod can load before RocketLib does, and then `LoadKeyBinding` fails with an exception.

# Where bindings are saved

RocketLib saves every mod's bindings in one file, `Keybindings.json`, in its own config folder. That's `UMM\Config\RocketLib\` in your [r2modman profile](Finding-the-Mods-Folder).

You don't need to save bindings from your mod.

# Checking a binding

A `KeyBindingForPlayers` holds four `KeyBinding`s, one for each player, indexed 0 to 3. So `tauntKey[0]` is player 1's.

- `IsDown(player)` is true while it's held.
- `PressedDown(player)` is true on the frame it goes down.
- `Released(player)` is true on the frame it comes up.

All of them return false for a player number outside 0 to 3, so you don't need to check bounds.

`PressedDown` and `Released` compare against the state from the last time either of them was called on that binding. That means you should call one of them once per frame for each player, a second call in the same frame returns false. To get both the press and the release from one binding, call `IsDown(player)` once a frame instead and compare it with your own value from the frame before.

In a Unity Mod Manager mod, check your bindings in `OnUpdate` and loop over players 0 to 3. In this example a `Taunt` key makes that player's bro do the point gesture. `PressedDown` comes before the `PlayerIsAlive` check so it gets called every frame. `PlayerIsAlive` is already true while a player's bro is waiting to spawn, when `character` can still be `null`, so the example checks that too:

```csharp
using RocketLib;
using UnityModManagerNet;

static class Main
{
    public static UnityModManager.ModEntry mod;
    static KeyBindingForPlayers tauntKey;

    static bool Load(UnityModManager.ModEntry modEntry)
    {
        mod = modEntry;
        tauntKey = AllModKeyBindings.LoadKeyBinding(modEntry.Info.Id, "Taunt");
        modEntry.OnUpdate = OnUpdate;
        modEntry.OnGUI = OnGUI;
        return true;
    }

    static void OnUpdate(UnityModManager.ModEntry modEntry, float dt)
    {
        for (int i = 0; i < 4; i++)
        {
            if (tauntKey.PressedDown(i) && HeroController.PlayerIsAlive(i) && HeroController.players[i].character != null)
            {
                HeroController.players[i].character.SetGestureAnimation(GestureElement.Gestures.Point);
            }
        }
    }

    static void OnGUI(UnityModManager.ModEntry modEntry)
    {
        tauntKey.OnGUI(out _);
    }
}
```

# Keybindings for a custom bro

For a [BroMaker](https://github.com/Broforce-Modding/Bro-Maker/wiki) custom bro, declare the binding as a static field and use the bro's name as the mod name. This is Furibrosa's weapon switch key:

```csharp
public static KeyBindingForPlayers switchWeaponKey = AllModKeyBindings.LoadKeyBinding("Furibrosa", "Switch Weapon");
```

Then check it in the bro's `Update()` with the bro's `playerNum`:

```csharp
protected override void Update()
{
    base.Update();
    if (switchWeaponKey.IsDown(playerNum))
    {
        StartSwitchingWeapon();
    }
}
```

The rebind button goes in the bro's `UIOptions()` override, which is described on the [Bro-Maker wiki](https://github.com/Broforce-Modding/Bro-Maker/wiki/Glossary-of-Important-Methods#public-override-void-uioptions). Passing `GUI.tooltip == string.Empty` means the binding's tooltip only shows when no other tooltip is showing, so it doesn't draw over BroMaker's tooltips.

```csharp
public override void UIOptions()
{
    switchWeaponKey.OnGUI(out _, GUI.tooltip == string.Empty);
}
```

# Rebinding in the Unity Mod Manager window

`OnGUI(out int player, bool displayToolTip = true)` on a `KeyBindingForPlayers` draws the key name and a button for each of Player 1 to Player 4. Call it from your mod's `OnGUI` like in the example above, or from a bro's `UIOptions()`.

Clicking one of the buttons changes its text to `Press Any Key/Button`, and then the player can press a key, a mouse button or a controller button, or push a stick or trigger past the threshold. Holding Ctrl, Shift or Alt along with the key adds them as modifiers. Escape cancels. Delete clears the binding, and the button's tooltip says `Press Delete to clear`.

`OnGUI` returns true on the frame a button is clicked, with `player` set to that player's index.

`AllModKeyBindings.ClearKeyBindingsForMod(modName)` clears every binding a mod has, if you want a "Clear All" button for example.

# Modifiers and default keys

`KeyBinding.modifiers` holds `ModifierKeys` flags, which are `None`, `Ctrl`, `Shift` and `Alt`. `IsDown` is false unless every modifier in the binding is held. Holding extra modifiers doesn't stop it, so a binding with no modifiers still fires while Ctrl, Shift or Alt is held, and if that matters for your mod you have to check `Input.GetKey` for the left and right Ctrl, Shift and Alt keys yourself before acting on it.

To give a binding a default key from code, call `AssignKey(KeyCode)` on a player's `KeyBinding`. It resets the modifiers to `None`, so set `modifiers` after you call it. `HasKeysAssigned(player)` and `HasAnyKeysAssigned()` tell you whether that player or anyone has a binding.

```csharp
if (!tauntKey.HasKeysAssigned(0))
{
    tauntKey[0].AssignKey(KeyCode.T);
    tauntKey[0].modifiers = ModifierKeys.Ctrl;
}
```

A default set this way comes back on the next launch if a player clears the binding. If you only want it set the first time, call `AllModKeyBindings.TryGetKeyBinding(modName, keyName, out _)` before `LoadKeyBinding`, and set the default only if it returned false.

# Controllers

A controller binding remembers the player slot it was set on (`rewiredPlayerId`) and reads from whichever controller is on that slot, so each player should set their own binding with their own controller.

Sticks and triggers count as down once they're pushed past `axisThreshold` (`0.8` by default). For a stick or trigger binding, `GetAxis()` on a `KeyBinding` returns the raw value, or 0 if that controller isn't connected, and for any other binding it returns -2.
