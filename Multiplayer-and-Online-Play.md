> Parts of this page describe RocketLib 2.4.4, which isn't released yet.

The class and method names on this page are from the game's code (`Assembly-CSharp.dll`), and [Game-Code-Structure](Game-Code-Structure) shows how to find them.

## Testing with a second player

### Local co-op

To test a second player on one machine, use local co-op. Keyboard players 3 and 4 have no keys until you bind them in the game's keyboard controls menu, and in Race or an IronBro campaign a player can't join during a level.

Local co-op tests a second bro, a second `playerNum` and two players on screen, but nothing online. `IsMine` is true for every local bro, since they all belong to your game, and nothing gets sent, so an RPC to `PID.TargetOthers` doesn't run anywhere.

## Making a mod work online

The rules in this section are the game's own, from the classes `Networking.Networking`, `RPCController`, `Registry` and `InstantiationController`.

### RPCs

An RPC runs a method on the other players' games, and on yours too depending on the target. Mark the method with `[AllowedRPC]` (in the `Networking` namespace). The game checks for it before running the method, on your own game too, so a method without it doesn't run anywhere. The exceptions are `Destroy` on Unity objects and a handful of the game's own methods that get called very often.

Call it with `Networking.Networking.RPC`, and put `using Networking;` at the top of the file like the examples on this page. The class `Networking` is inside the namespace `Networking`, so the name `Networking.RPC` refers to the namespace and doesn't compile. With the `using Networking;` inside your `namespace` block instead, `Networking` refers to the class, so `Networking.RPC` compiles there and `Networking.Networking.RPC` doesn't. `global::Networking.Networking.RPC` compiles wherever the using is, and it's how the game's own code writes it.

The first argument is the target. After that comes an `RpcSignature` delegate wrapping the method (`RpcSignature`, `RpcSignature<T1>`, `RpcSignature<T1, T2>` and so on), then the method's arguments, and then `immediate`.

When the target includes your own game, the method runs on your game right away, inside the `RPC` call.

The game only sends argument types that are on its own list. That's numbers, `bool`, `string`, `Vector2`, `Vector3`, `Color`, arrays of numbers and `bool`, a few of the game's own enums (`HeroType`, `PickupType` and `DamageType` among them), and many of the game's unit and object classes, which get sent as Registry IDs (covered below). On its own the game can't send an argument of a type your mod defines. With RocketLib it sends your mod's component classes as Registry IDs, but your own enums still fail on every game, including yours. Send an enum as an `int` instead and cast it back. `List` and `Dictionary` arguments aren't on the game's list either. Without RocketLib the RPC doesn't run anywhere, not even on your game. With RocketLib it runs, on your game too, with `null` for that argument. Either way, send an array or separate arguments instead. Without RocketLib on the sender, a `string[]` is written as nothing, the same as a `List`.

Here's a static RPC in a mod, where the host sends a setting:

```csharp
using Networking;

namespace SpeedMod
{
    public static class SpeedSync
    {
        public static float speedMultiplier = 1f;

        // Called on the host when the setting changes
        public static void SendToEveryone(float multiplier)
        {
            if (Connect.IsHost)
            {
                Networking.Networking.RPC<float>(PID.TargetAll, new RpcSignature<float>(SetSpeedMultiplier), multiplier, false);
            }
        }

        [AllowedRPC]
        public static void SetSpeedMultiplier(float multiplier)
        {
            speedMultiplier = multiplier;
        }
    }
}
```

Since this is a static method, the rule under "Static RPCs" applies, and the part of the class's full name before the first `.` has to be the DLL's name, which is `SpeedMod` from `SpeedMod.dll` here. `Connect.IsHost` is also true when you're playing offline.

### Targets

The first argument is a `PID`, and it says where the method runs. This is what each one does on your game:

| Target | On your game |
|---|---|
| `PID.TargetAll` | Runs right away |
| `PID.TargetOthers` | Doesn't run |
| `PID.TargetServer` | Runs right away if you're the host |
| `PID.MyID` | Runs right away, and nothing is sent |
| A player's `PID` | Runs right away if it's your own. Get it from `HeroController.PIDS[playerNum]`, from an object's `Owner`, or inside an RPC from `RPCController.LastSender` |

Offline, in single player or local co-op, only the targets that include your own game run anything. `PID.TargetOthers` does nothing.

### Instance RPCs and Registry IDs

An RPC to an instance method needs the object to have a Registry ID.

When an object is spawned with `Networking.Instantiate` (or one of its variants), it's registered under an ID, and so is each component on it. Level objects get their IDs when the level loads.

An object made with Unity's `Object.Instantiate`, or a component added with `AddComponent` after the object spawned, has no Registry ID. An RPC on it does nothing, even on your own game. For a component you added to an object that has a Registry ID, you can send a static RPC that takes the object's `GameObject` instead, and call `GetComponent` on it there. An object made with `Object.Instantiate` has no ID at all, so send the RPC to another object, as described under "`SpawnProjectileLocally` and local spawns".

Arguments that are game objects (a bro, a `GameObject`, a `Transform`) are also sent as Registry IDs, but only when the object's actual class is one the game knows how to send. A custom bro is a class from a mod, so passing one as a `TestVanDammeAnim` writes nothing without RocketLib, and the RPC fails.

A method of your own on a class that derives from a game class (a custom bro, for example) needs to be public or protected for the game to find it when the object's class is a subclass of yours. A private one on a base class isn't found without RocketLib.

### `[Syncronize]` properties

A property marked `[Syncronize]` on a `NetworkObject` needs a getter and a setter, and its type has to be one the game sends, the same as for RPC arguments.

It isn't sent until syncing is on for that object. Call `EnableSyncing(true, false)` on the owner's game to turn it on. That's an RPC, so it only works on an object with a Registry ID.

### Static RPCs

An RPC to a static method sends the class's full name (namespace and class), and the receiving game looks the class up by that name. It only finds a class from a mod when the part of its full name before the first `.` is the mod DLL's assembly name. For example, `SpeedMod.Sync.Handler` in `SpeedMod.dll` is found, but the same class in `SpeedMod.Sync.dll` isn't, because the game looks for an assembly called `SpeedMod`.

In testing, `Cobro.Cobro` in `Cobro.dll` is found. `Utility_Mod.ContextMenu` in `Utility Mod.dll` isn't, because the game tries to load an assembly called `Utility_Mod` and fails.

A namespace can't contain a space, so a mod whose assembly name has one can't use static RPCs. The templates are set up that way, building `Mod Template.dll` with the namespace `Mod_Template`. For a static RPC you need an assembly name without spaces, and the namespace up to its first `.` has to be exactly that name, like `SpeedMod.dll` and `namespace SpeedMod` in the example above. `namespace SpeedModNet` in `SpeedMod.dll` doesn't work.

When the class isn't found, the receiving game fails reading that batch of RPCs and loses the rest of it, the game's own RPCs included.

### Spawning over the network and prefab indexes

`Networking.Networking.Instantiate` creates the object on your game, and `InstantiateSceneOwned` gives the object to the host's game, like enemies.

It only takes the game's own spawnable prefabs, the ones in `InstantiationController.PrefabList`, loaded from the game's `spawnables` asset ([Game-Code-Structure](Game-Code-Structure) shows how to find a prefab by name). A prefab your mod created or copied at runtime isn't in the list, so `Networking.Instantiate` spawns nothing and returns `null`. `ProjectileController.SpawnProjectileOverNetwork` and `SpawnGrenadeOverNetwork` use it, so they throw a `NullReferenceException`.

### `IsMine`

`IsMine` is on every unit, projectile and other networked object (it's from `NetworkObject`), and it's true on the game that owns the object. Offline it's true for everything, since you're the host.

### `SpawnProjectileLocally` and local spawns

`ProjectileController.SpawnProjectileLocally`, `SpawnGrenadeLocally` and Unity's `Object.Instantiate` create the object on this game only. Nothing is sent, and the object gets no Registry ID.

Local spawns are also the only kind that works for a projectile prefab your mod made, since the network spawns only take the game's own prefabs.

An RPC can't go to an object you spawned this way, since a local spawn has no Registry ID. Send it to an object that has one, like the bro, or use a static RPC.
