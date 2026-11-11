# Harmony
Harmony is a library for patching or replacing .NET methods during runtime. It's the way we actually change the game's code.

This page covers the parts of Harmony I use to make Broforce mods, but if you would like an in-depth look at what Harmony can do, you can read the [official documentation.](https://harmony.pardeike.net/v2/articles/intro.html)

Your patches get applied by the `harmony.PatchAll(assembly)` line in your mod's `Load` method, which you can see on the [Creating a Unity Mod Manager Mod for Broforce](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce) page. `PatchAll` applies each class in your mod's DLL that has a `[HarmonyPatch]` attribute, so there's nothing else you need to do to register them.

# Patches
In order to use Harmony, you have to create a patch. The two types of patches you'll use most are prefix and postfix. Prefix patches run before the patched method, and postfix patches run afterwards. Harmony also has transpilers, finalizers and reverse patches, which are covered [further down](https://github.com/alexneargarder/BroforceMods/wiki/Patching-Functions-Using-Harmony#other-kinds-of-patches).

## Prefix Patches
A prefix patch could look like this. This patch simply writes a message to the log when the player presses the gesture button, which is the flex button.
```csharp
// Player is the class that contains the method you're patching
// GetInput is the method you're patching
[HarmonyPatch(typeof(Player), "GetInput")]
// Player_GetInput_Patch is simply a name for the class that contains the patch
// You can use any name here but I would recommend using a consistent naming scheme
static class Player_GetInput_Patch
{
    // Player __instance provides a reference to the current object 
    // that is running the method

    // You can access the original arguments of the method by including
    // arguments with the same name and type with the ref keyword added
    public static void Prefix(Player __instance, ref bool buttonGesture)
    {
        // I would recommend including this in all of your patches
        // If the mod is toggled off, enabled will be set to false,
        // so we can simply return to avoid modifying the game behavior at all
        if (!Main.enabled)
        {
            return;
        }
        if (buttonGesture)
        {
            // This message will display multiple times because the GetInput method is called many times per second
            Main.Log("Player taunted");
        }
    }
}
```

If you change the value of the parameters in the prefix patch, that change will be carried over to the original method when it's executed.

You can also have a prefix patch that completely replaces the original method:
```csharp
[HarmonyPatch(typeof(Player), "GetInput")]
static class Player_GetInput_Patch
{
    public static bool Prefix(Player __instance, ref bool buttonGesture)
    {
        if (!Main.enabled)
        {
            return true;
        }
        return false;
    }
}
```

With these types of prefix patches, if you return true, the original method will still be executed afterwards, in which case it's the same as a normal prefix patch, and if you return false, the original method will be skipped.

If you're patching a method that has a return value, you can also add an additional parameter to your patch like this:
```csharp
ref bool __result
```
Replace bool with whatever the return type of the original method is. Whatever value you assign to __result is the value the original method will return if you skip the original method, otherwise the original method will overwrite the return value.

## Postfix patches
A postfix patch could look like this:
```csharp
[HarmonyPatch(typeof(Player), "IsInvulnerable")]
static class Player_IsInvulnerable_Patch
{
    public static void Postfix(Player __instance, ref bool __result)
    {
        if (!Main.enabled)
        {
            return;
        }
        __result = true;
    }
}
```

Postfix patches work basically the same as prefix patches except they run after the original method. They cannot be used to control whether the original method is executed or change the values the original method received, but they can change its return value with the __result parameter. For `ref` and `out` parameters, a postfix that declares them with `ref` can change the value the caller gets back.

## Passing data from a prefix to its postfix

If your postfix needs to know something from before the original method ran, you can pass it over from the prefix with a parameter named `__state`. The prefix declares it as `out`, and the postfix declares it normally with the same type. The prefix and postfix have to be in the same patch class for this to work, because each patch class gets its own `__state`.

For example, this records a bro's health before `BroBase.Damage` runs and then compares it afterwards:

```csharp
[HarmonyPatch(typeof(BroBase), "Damage")]
static class BroBase_Damage_Patch
{
    public static void Prefix(BroBase __instance, out int __state)
    {
        __state = __instance.health;
    }

    public static void Postfix(BroBase __instance, int __state)
    {
        if (!Main.enabled)
        {
            return;
        }
        if (__instance.health < __state)
        {
            Main.Log(__instance.name + " lost " + (__state - __instance.health) + " health");
        }
    }
}
```

Harmony can pass some other values to your patches too, like `__args`, `__originalMethod` and `__runOriginal`. You can find the list of them on Harmony's [injections page](https://harmony.pardeike.net/v2/articles/patching-injections.html).

# Choosing the method to patch

## Overloaded methods

Some methods have several versions that take different arguments. For example, `TestVanDammeAnim` has both `Stun()` and `Stun(float time)`. If you just use `[HarmonyPatch(typeof(TestVanDammeAnim), "Stun")]` the patch will fail, because Harmony doesn't know which one you mean. To fix that you need to add the argument types as a `Type` array (you'll need `using System;` for `Type`):

```csharp
[HarmonyPatch(typeof(TestVanDammeAnim), "Stun", new Type[] { typeof(float) })]
static class TestVanDammeAnim_Stun_Patch
{
    public static void Prefix(TestVanDammeAnim __instance, ref float time)
    {
        if (!Main.enabled)
        {
            return;
        }
        if (__instance is BroBase)
        {
            time *= 0.5f;
        }
    }
}
```

This halves the stun time for bros, since bro classes like `Rambro` inherit from `BroBase`. To patch the version that takes no arguments, you can just pass `new Type[] { }` as an empty array.

## Methods from a parent class

`[HarmonyPatch]` only finds methods that the class you name declares itself. Methods it inherits don't count. For example, `Rambro` doesn't declare `Gib`, it inherits it from `TestVanDammeAnim`, so `[HarmonyPatch(typeof(Rambro), "Gib")]` will fail to apply. Instead you need to patch the class that actually declares the method and then check the instance's type:

```csharp
[HarmonyPatch(typeof(TestVanDammeAnim), "Gib")]
static class TestVanDammeAnim_Gib_Patch
{
    public static void Prefix(TestVanDammeAnim __instance)
    {
        if (!Main.enabled)
        {
            return;
        }
        if (__instance is Rambro)
        {
            Main.Log("Rambro was gibbed");
        }
    }
}
```

The opposite case is when a child class overrides the method. A patch on the parent's version only runs for the child if the child's override calls `base.MethodName()`. So for example `RemoteControlExplosiveCar` overrides `CheckInput` with an empty method, which means a patch on `TestVanDammeAnim.CheckInput` never runs for the RC car. To change the RC car too, patch its own override as well, with `[HarmonyPatch(typeof(RemoteControlExplosiveCar), "CheckInput")]`.

You can find out where a method is declared, and whether a class overrides it, by [looking through the game's decompiled code](https://github.com/alexneargarder/BroforceMods/wiki/Viewing-Broforce's-Code).

## Properties

If you want to patch a property's getter or setter, you need to add `MethodType.Getter` or `MethodType.Setter` to the `[HarmonyPatch]` attribute. For example, `Player.Lives` is a property, so you'd patch its getter like this:

```csharp
[HarmonyPatch(typeof(Player), "Lives", MethodType.Getter)]
static class Player_Lives_Patch
{
    public static void Postfix(ref int __result)
    {
        if (!Main.enabled)
        {
            return;
        }
        __result = 99;
    }
}
```

With this, reading `Lives` always returns 99.

# Accessing private fields and methods

A lot of the game's code is `private` or `protected`, which means your mod's code can't use it directly.

## Inside a patch

Inside a patch you can get a private field by adding a parameter with the field's name and `___` in front of it. If you want to change the field, add `ref` to it as well. For example, `stunTime` is a protected field of `TestVanDammeAnim`, and this postfix caps the stun time for bros at 0.2 seconds:

```csharp
[HarmonyPatch(typeof(TestVanDammeAnim), "Stun", new Type[] { typeof(float) })]
static class TestVanDammeAnim_Stun_Patch
{
    public static void Postfix(TestVanDammeAnim __instance, ref float ___stunTime)
    {
        if (!Main.enabled)
        {
            return;
        }
        if (__instance is BroBase && ___stunTime > 0.2f)
        {
            ___stunTime = 0.2f;
        }
    }
}
```

Harmony will find the field whether it's on the patched class or one of its parent classes. This only works for fields though. If you need to call a private method inside a patch, you can use one of the options below with `__instance`, or use a reverse patch, which is explained further down this page.

## Outside a patch

Outside of a patch you can use `Traverse` or `AccessTools` to access private fields and methods. They both work by looking up the field or method by its name.

The first is Harmony's [`Traverse`](https://harmony.pardeike.net/v2/articles/utilities.html), which is part of Harmony, so you don't need any extra references for it. In these examples `bro` is any `TestVanDammeAnim`:

```csharp
float stunTime = Traverse.Create(bro).Field("stunTime").GetValue<float>();
Traverse.Create(bro).Field("stunTime").SetValue(0f);
Traverse.Create(bro).Method("Gib", DamageType.InstaGib, 0f, 0f).GetValue();
```

`Method` picks which overload to use based on the types of the arguments you pass it, and then `GetValue()` calls it.

RocketLib's `HarmonyExtensions` class wraps `Traverse` in extension methods on any object, like `bro.GetFieldValue<float>("stunTime")`.

If the code runs often, like every frame, you'll probably want to look up the member once and keep it in a static field. `AccessTools.FieldRefAccess` gives you a delegate that reads and writes the field directly, and `AccessTools.Method` returns a `MethodInfo` (that one needs `using System.Reflection;`):

```csharp
static readonly AccessTools.FieldRef<TestVanDammeAnim, float> stunTimeRef = AccessTools.FieldRefAccess<TestVanDammeAnim, float>("stunTime");
static readonly MethodInfo gibMethod = AccessTools.Method(typeof(TestVanDammeAnim), "Gib");
```

Then you can use them like this:

```csharp
stunTimeRef(bro) = 0f;
gibMethod.Invoke(bro, new object[] { DamageType.InstaGib, 0f, 0f });
```

# Other kinds of patches

Prefixes and postfixes cover most mods, but Harmony also has transpilers, finalizers, and reverse patches.

## Transpilers

A [transpiler](https://harmony.pardeike.net/v2/articles/patching-transpiler.html) edits the IL instructions of the original method. You'd use one to change something in the middle of a method, like a number or a method call, without rewriting the whole method in a prefix.

Harmony runs the transpiler while it's building the patched method, not each time the method runs. So a `Main.enabled` check doesn't belong in a transpiler, and turning the mod off in UMM won't undo it. To have the change follow the mod's on/off switch, the transpiler can insert a call to a static method of yours with `CodeInstruction.Call` instead, and that method checks `Main.enabled` each time it runs.

As an example, `TestVanDammeAnim.Stun()` (the one with no arguments) calls `Stun(0.33f)`, and this transpiler changes the 0.33 to 1. You'll need `using System.Collections.Generic;` and `using System.Reflection.Emit;` for it:

```csharp
[HarmonyPatch(typeof(TestVanDammeAnim), "Stun", new Type[] { })]
static class TestVanDammeAnim_Stun_Transpiler
{
    public static IEnumerable<CodeInstruction> Transpiler(IEnumerable<CodeInstruction> instructions)
    {
        foreach (CodeInstruction instruction in instructions)
        {
            if (instruction.opcode == OpCodes.Ldc_R4 && (float)instruction.operand == 0.33f)
            {
                instruction.operand = 1f;
            }
            yield return instruction;
        }
    }
}
```

To see the IL you'd be matching against, you can switch the language in [dnSpyEx](https://github.com/alexneargarder/BroforceMods/wiki/Viewing-Broforce's-Code) from C# to IL.

For longer searches through the instructions, Harmony has [`CodeMatcher`](https://harmony.pardeike.net/v2/articles/patching-transpiler-matcher.html). RocketLib's [`NetworkPatches.cs`](https://github.com/Gorzontrok/RocketLib/blob/main/RocketLib/Network/NetworkPatches.cs) has transpilers that use it, one of them replacing a `Type.GetMethod` call in the game's `RPCSecurity.IsAllowed`.

## Finalizers

A [finalizer](https://harmony.pardeike.net/v2/articles/patching-finalizer.html) runs after the original method and every other patch, even if one of them throws an exception, and it gets the exception as `__exception`. Returning null swallows the exception, which you should only do when you know why it's happening.

```csharp
[HarmonyPatch(typeof(BroBase), "Damage")]
static class BroBase_Damage_Finalizer
{
    public static Exception Finalizer(Exception __exception)
    {
        if (__exception != null)
        {
            Main.Log("BroBase.Damage threw " + __exception);
        }
        return null;
    }
}
```

## Reverse patches

With a [reverse patch](https://harmony.pardeike.net/v2/articles/reverse-patching.html), Harmony copies the original method's code into a stub method of yours, and then you can call it like any other static method. If the original isn't static, the first argument is the instance.

In Broforce you can use this to call a parent class's version of a method that a child class overrides. For example, `RemoteControlExplosiveCar` overrides `CheckInput` with an empty method. [Control Enemies Mod](https://github.com/alexneargarder/BroforceMods/blob/master/Control%20Enemies%20Mod/Control%20Enemies%20Mod/HarmonyPatches.cs) uses a reverse patch of `TestVanDammeAnim.CheckInput` so that an RC car you're controlling reads input like a bro does. Calling the copy with the RC car runs `TestVanDammeAnim`'s version instead of the empty override.

You'll need `using System.Runtime.CompilerServices;` for `MethodImpl`, which stops the stub from being inlined:

```csharp
[HarmonyPatch]
static class TestVanDammeAnim_CheckInput_ReversePatch
{
    [HarmonyReversePatch]
    [HarmonyPatch(typeof(TestVanDammeAnim), "CheckInput")]
    [MethodImpl(MethodImplOptions.NoInlining)]
    public static void CheckInput(TestVanDammeAnim instance)
    {
        throw new NotImplementedException("Harmony replaces this method");
    }
}

[HarmonyPatch(typeof(RemoteControlExplosiveCar), "CheckInput")]
static class RemoteControlExplosiveCar_CheckInput_Patch
{
    public static void Prefix(RemoteControlExplosiveCar __instance)
    {
        if (!Main.enabled)
        {
            return;
        }
        TestVanDammeAnim_CheckInput_ReversePatch.CheckInput(__instance);
    }
}
```

The stub's body only runs if the reverse patch didn't apply. You can also use a reverse patch to call a private method without any reflection at call time.

# When two mods patch the same method

Any number of mods can patch the same method, and Harmony combines all of their patches into one replacement.

Prefixes run in order of [priority](https://harmony.pardeike.net/v2/articles/priorities.html), highest first. The default priority is `Priority.Normal` (400). Patches with the same priority run in the order they were applied, which depends on the order the mods were loaded in. Postfixes work the same way, higher priority runs first, so the postfix with the lowest priority runs last.

You can set the priority by adding `[HarmonyPriority(Priority.High)]` to the patch method.

You can also use `[HarmonyBefore("id")]` or `[HarmonyAfter("id")]` to order your patch relative to another mod's Harmony ID. The Harmony ID is the string that mod passed to `new Harmony(...)`. Mods made from the template pass in the `Id` from their [Info.json](https://github.com/alexneargarder/BroforceMods/wiki/Unity-Mod-Manager-Reference), and BroMakerLib uses `"BroMakerLib"`.

When a prefix returns false, the original method gets skipped. Later prefixes get skipped too if they return `bool`, take a `ref` or `out` argument, or take an argument of a class type (like `Grenade` or `MonoBehaviour`). Later prefixes that return `void` and only take `__instance`, `__state`, and arguments like `int`, `float`, or `bool` will still run. Postfixes always run.

So if two mods both replace a method with a prefix that returns false, only the first one's prefix runs.

BroMakerLib does this with its prefixes on `ProjectileController.SpawnGrenadeLocally` and `SpawnProjectileLocally`, which are at normal priority. For BroMaker's custom grenades and projectiles, its prefix spawns the object itself and returns false. So if your mod has a normal priority prefix that comes after BroMakerLib's, yours won't run for those.

If you need yours to run for those too, you can give it a higher priority so it runs first, or use a postfix instead. In a postfix, `__runOriginal` tells you whether the original ran, and `__result` holds whatever the prefix that skipped it set:

```csharp
[HarmonyPatch(typeof(ProjectileController), "SpawnGrenadeLocally")]
static class ProjectileController_SpawnGrenadeLocally_Patch
{
    [HarmonyPriority(Priority.High)]
    public static void Prefix(Grenade grenadePrefab)
    {
        if (!Main.enabled)
        {
            return;
        }
        Main.Log("Spawning " + grenadePrefab.name);
    }
}

[HarmonyPatch(typeof(ProjectileController), "SpawnGrenadeLocally")]
static class ProjectileController_SpawnGrenadeLocally_Postfix
{
    [HarmonyAfter("BroMakerLib")]
    public static void Postfix(Grenade __result, bool __runOriginal)
    {
        if (!Main.enabled)
        {
            return;
        }
        if (!__runOriginal)
        {
            Main.Log("A prefix skipped SpawnGrenadeLocally and spawned " + __result.name);
        }
    }
}
```

If you're writing a prefix that returns false, I would recommend returning true for every case your mod doesn't need to replace, like BroMakerLib does for normal grenades. That way other mods' prefixes keep working for those cases.

If you're changing a return value, you should do it in a postfix, because a postfix can see the results from other mods. Whichever postfix sets `__result` last decides the value, so you can use `[HarmonyAfter]` or a low priority to make yours run later.

If you want to see which mods have patched a method, [`Harmony.GetPatchInfo`](https://harmony.pardeike.net/v2/articles/basics.html#checking-for-existing-patches) lists every patch on it with its owner (the Harmony ID) and priority, which you'll need to log from your mod after the game has loaded the other mods.

If you're not sure which mod is causing a problem, you can narrow it down by [disabling other mods](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs).

# When a patch fails to apply

`PatchAll` stops at the first patch class it can't apply and throws an exception. The patch classes it got to before that one stay applied, and the rest never get applied.

If you don't have a try/catch around it, the exception leaves `Load`, so the mod doesn't load and the UMM log shows the three lines from [Entry method](https://github.com/alexneargarder/BroforceMods/wiki/Unity-Mod-Manager-Reference#entry-method). Those don't tell you which patch failed or why, because Harmony's error is the inner exception, which UMM doesn't write to the log.

To get Harmony's message into the log, you can catch the exception around `PatchAll` and log the whole thing with `ToString()`. Use `modEntry.Logger` for this, because the template only sets `mod` after `PatchAll`, so `Main.Log` doesn't work yet inside this catch. This needs `using System;` as well:

```csharp
try
{
    harmony.PatchAll(assembly);
}
catch (Exception ex)
{
    modEntry.Logger.Error(ex.ToString());
}
```

With the catch, `Load` keeps going and returns true, so the mod stays enabled with only the patches that were applied before the failing one. To apply every patch class that can be applied, skip `PatchAll` and call `harmony.CreateClassProcessor(type).Patch()` for each type in `AccessTools.GetTypesFromAssembly(assembly)`, each one in its own try/catch.

The first line of the logged exception names the problem. For example, here's the error from patching `Gib` on `Rambro`:

```text
[Example Mod] [Error] HarmonyLib.HarmonyException: Patching exception in method null ---> System.ArgumentException: Undefined target method for patch method static System.Void EXAMPLE_MOD.Rambro_Gib_Patch::Prefix()
```

These are some of the messages you might see and what usually causes them:

| Message contains | Cause |
| --- | --- |
| `Undefined target method for patch method` | The method name is misspelled, or the method is from a [parent class](https://github.com/alexneargarder/BroforceMods/wiki/Patching-Functions-Using-Harmony#methods-from-a-parent-class) and the class you named doesn't declare it |
| `Ambiguous match for HarmonyMethod` | The method is [overloaded](https://github.com/alexneargarder/BroforceMods/wiki/Patching-Functions-Using-Harmony#overloaded-methods), so you need to add the argument types |
| `Parameter "x" not found in method` | One of your patch's arguments has a name that doesn't match any argument of the original method. The names have to match exactly, matching types isn't enough. |
| `No such field defined in class` | The name after `___` doesn't match a field of the class or any of its parents |
