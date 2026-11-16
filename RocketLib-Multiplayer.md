> This page describes RocketLib 2.4.4, which isn't released yet.

RocketLib patches the game's RPC code so that `Networking.RPC` calls can pass any object registered in the game's `Registry`, whatever its class, and `null` for a parameter of any type the game finds by name ([Null Arguments](#null-arguments)). Calls can also run a private `[AllowedRPC]` method declared on a parent class of the object they target, and an exception thrown while a game reads a call's arguments, checks its method or runs it shows up in its UMM log. RocketLib's `NetworkedUnitExtensions` class also adds methods to units, like `IsPlayer()` and `IsEnemy()`. How the RPC system works in the first place (`[AllowedRPC]`, `PID` targets and so on) is covered on [Multiplayer and Online Play](Multiplayer-and-Online-Play).

Passing these arguments needs RocketLib on the game that makes the call. Running a parent class's private method, and the logging, need it on the game that runs the call.

# Null Arguments

For a `null` argument the game goes by the parameter's declared type, and if that type isn't on its [list](Multiplayer-and-Online-Play#rpcs), the argument is written as nothing. RocketLib writes it as the game's null marker, which carries the type's name, and the receiving game turns that back into `null`, so the call arrives with all of its arguments.

Every game that runs the call has to find that type from its name, including the sender's. It always finds the game's own types. For a type from your mod, it only finds the type when the part of its full name before the first `.` is your mod DLL's assembly name.

# Private RPC Methods on a Parent Class

Before running an RPC, the game checks the method for `[AllowedRPC]`, looking it up on the target object's actual class. That lookup can't see a `private` method declared on a parent class, so the call gets refused, and the game writes `Method <namespace>.<class>.<method> does not exist.` to Unity's player log rather than the UMM log ([Debugging and Logs](Debugging-and-Logs) has where to find it). RocketLib's lookup also goes through the parent classes.

Here `SetChargeRPC` is private to `ChargeBroBase`, and the RPC targets a `ChargeBro`:

```csharp
using Networking;

public class ChargeBroBase : BroBase
{
    protected float charge;

    [AllowedRPC]
    private void SetChargeRPC(float value)
    {
        charge = value;
    }

    protected void SendCharge()
    {
        Networking.Networking.RPC(PID.TargetOthers, new RpcSignature<float>(SetChargeRPC), charge);
    }
}

public class ChargeBro : ChargeBroBase
{
}
```

Some of the game's bros have private RPC methods, like `Brominator`'s `UseSpecialRPC`, so if your class extends one of them, the game's own calls to those methods only work on your class with RocketLib.

# What Gets Logged

The game catches and throws away every exception from reading an RPC's arguments, checking the method and running it, including exceptions thrown by your own method. RocketLib writes them to the UMM log in this format:

```
[RocketLib] [Exception] [RPC] <method> on <class>: <exception type> - <message>
[RocketLib] [Exception] [RPC] <namespace>.<class>.<method>: <exception type> - <message>
```

The first is for a method on an object, where `<class>` is the class of the object the RPC targeted, and the second is for a static method.

If the same method on the same class keeps failing with the same exception type, it's logged at most once a minute, and the next line for it has `(<N> repeats since last logged)` right before the colon.

If writing an argument of a type that isn't on the game's list fails, RocketLib logs this on the sending machine:

```
[RocketLib] [Warning] [RPC] SerializeObjectWithType fallback failed for <full type name>: <message>
```

# NetworkedUnitExtensions

`NetworkedUnit` is the game's base class for units, and `Unit` extends it. `NetworkedUnitExtensions`, in the `RocketLib` namespace, adds methods to it.

The first group checks which side a unit is on, from its `playerNum`:

| Method | True when |
|---|---|
| `IsPlayer()` | The unit is a `TestVanDammeAnim` with a `player`, and `playerNum` is 0 to 3 |
| `IsPlayerSide()` | `playerNum` is 0 or higher |
| `IsPlayerSideAndNotPlayer()` | `playerNum` is 4 or higher |
| `IsTerrorist()` | `playerNum` is -1 and the unit is a `TestVanDammeAnim` |
| `IsAlien()` | `playerNum` is -2 and the unit is an `Alien` |
| `IsEnemy()` | The game's `IsEnemy` property is true, and `IsTerrorist()` or `IsAlien()` is true |

`unit.IsEnemy` without the parentheses is the game's own property, which is true for any unit that isn't a hero or a `RescueBro`.

The rest call the `Map` method with the same name, passing the unit's position and `playerNum`: `DisturbWildLife`, `DamageDoodads`, `AlertNearbyMooks`, `BlindUnits`, `BotherNearbyMooks` and `BurnUnitsAround_Local`.

```csharp
if (unit.IsPlayer())
{
    unit.AlertNearbyMooks(128f, 64f);
}
else if (unit.IsEnemy())
{
    unit.BlindUnits(48f);
}
```
