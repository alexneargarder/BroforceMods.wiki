> This page describes RocketLib 2.5.0, which isn't released yet.

RocketLib has extension methods for the game's classes, lists of the game's bros, units and levels, and some smaller utility classes. Setting up a reference to RocketLib is covered on the [RocketLib](RocketLib) page.

# Private Fields and Methods

`HarmonyExtensions` turns Harmony's `Traverse` into extension methods on any object, so you can read and change private fields and call private methods without writing the reflection yourself. It's in the global namespace. [Patching Functions Using Harmony](Patching-Functions-Using-Harmony) covers `Traverse` and the other ways of getting at private members.

```csharp
float stunTime = bro.GetFieldValue<float>("stunTime");
bro.SetFieldValue("immuneToOutOfBounds", true);
bro.CallMethod("ShowKickBubble");
Vector2 frameSize = bro.FindFieldWithPath("sprite.pixelDimensions").GetValue<Vector2>();
```

| Method | What it does |
|---|---|
| `GetFieldValue<T>(fieldName)` | Returns the field's value as `T`. |
| `SetFieldValue(fieldName, value)` | Sets the field. |
| `CallMethod<T>(methodName, arguments)` | Calls the method with any arguments after the name and returns its result as `T`. |
| `FindFieldWithPath(fieldPath)` | Follows a path of field names separated by `.` and returns a `Traverse` for the last one. |
| `DynamicFieldsValueSetter(map)` | Sets several fields at once from a dictionary of field paths and values. |
| `GetTraverse()` | Returns a `Traverse` for the object. |

These find fields and methods declared on the object's parent classes too, whatever their access level. A name that doesn't exist doesn't throw an error. Reading it gives you the type's default value (`0`, `false` or `null`), setting it does nothing, and calling a method that doesn't exist returns `null` from `CallMethod` and the default value from `CallMethod<T>`. `bro.GetTraverse().Field(name).FieldExists()` and `bro.GetTraverse().Method(name, args).MethodExists()` return false when nothing matches.

`DynamicFieldsValueSetter` is the exception. A key with no matching field logs a warning naming the object's class, with a suggestion when a field of that class or one of its parent classes is close to the whole key:

```csharp
Dictionary<string, object> values = new Dictionary<string, object>
{
    { "speed", 150f },
    { "sprite.pixelDimensions", new Vector2(32f, 32f) }
};
bro.DynamicFieldsValueSetter(values);
```

```
[RocketLib] [Warning] Field '<key>' not found on <class>. Did you mean '<field>'?
```

A path can go through a struct field, like a `Vector2`, `Vector3` or `Color`, as in `"sprite.pixelDimensions.y"`, and `DynamicFieldsValueSetter` writes the changed value back to that field. The `Traverse` that `FindFieldWithPath` returns for a path like that is on a copy of the struct.

# Extension Methods

| Extends | Methods | Namespace |
|---|---|---|
| `GameObject`, `Component` | `HasComponent<T>()`, `GetOrAddComponent<T>()`, `RemoveComponent<T>()`, `GetComponent<T>(action)` (runs `action` on the component if it exists) | `RocketLib` |
| `NetworkedUnit` | The methods on [RocketLib and Multiplayer](RocketLib-Multiplayer#networkedunitextensions) | `RocketLib` |
| `TestVanDammeAnim` | `Sprite()` and `Sound()` (the protected `sprite` and `sound` fields), `SetSpriteLowerLeftPixel(x, y)` (sets the frame by column and row) | global |
| `SpriteSM` | `SetTexture(texture)` | global |
| `IEnumerable<T>` | `RandomElement()` | global |
| `string` | `Dye(color)` and `Dye(hex)`, see below | `RocketLib` |
| `Dictionary<TKey, TValue>` | `ToSerializableArray()`, and `ToDictionary()` on the array to turn it back. The array holds `RocketLib.SerializableKeyValuePair<TKey, TValue>` objects, which `XmlSerializer` can save and a dictionary can't. | global |

`Dye` wraps a string in a rich-text color tag, `<color=#hex>text</color>`, for anything that shows rich text, like a [notification](RocketLib-Notifications). The hex string works with or without the `#`:

```csharp
Notification.Show("Timer " + "ON".Dye(Color.green));
string warning = "Out of ammo".Dye("FF0000");
```

The methods that compare objects, `PrintDifferences`, `GenerateMatchingCode`, `CompareToDefaultProjectile` and `CompareToDefaultGrenade`, are on [Debug Tools](RocketLib-Debug-Tools#comparing-objects).

# Unit Types

The `UnitType` enum in `RocketLib.Utils` has values for most of the game's units. The `UnitTypes` class in the same namespace works with it:

* `GetUnitType()` on a `Unit` or a `TestVanDammeAnim` returns its `UnitType`, or `UnitType.None` if it doesn't recognize the unit.
* `GetUnitPrefab()` on a `UnitType` returns that unit's prefab from the level that's loaded.

This spawns a bruiser next to a unit, unless the unit is in `BossUnits`:

```csharp
using System.Linq;
using RocketLib.Utils;
using UnityEngine;

public static class Spawner
{
    public static void SpawnBruiserNextTo(Unit unit)
    {
        if (UnitTypes.BossUnits.Contains(unit.GetUnitType()))
        {
            return;
        }

        Unit prefab = UnitType.Bruiser.GetUnitPrefab();
        if (prefab != null)
        {
            Unit bruiser = Object.Instantiate(prefab, unit.transform.position + new Vector3(32f, 0f, 0f), Quaternion.identity);
            bruiser.transform.parent = Map.Instance.transform;
        }
    }
}
```

`Object.Instantiate` spawns the unit in your own game, and [Multiplayer and Online Play](Multiplayer-and-Online-Play#spawning-over-the-network-and-prefab-indexes) covers spawning it over the network.

# Bros, Pickups and Levels

`RocketLib.Collections` has lists of the game's values:

* `Heroes.All` is every `HeroType`. `Heroes.Playables` leaves out `None`, `Random`, `TankBroTank` and `Final`, and `Heroes.CampaignBro` also leaves out the bros in `Heroes.Expendabros` and `Heroes.Unused`.
* `Pickups.All` is every `PickupType`, and `Pickups.SpecialAmmo`, `Pickups.Rogueforce` and `Pickups.Flexes` are groups of them.
* `Levels` has the names of the game's built-in campaigns and levels as constants, grouped into classes like `Levels.Campaigns`, `Levels.Challenges` and `Levels.WorldMap`, with an `All` array in each. `Levels.LoadLevel(campaignName)` loads one of them, and sends the load to the other players in an online game.

```csharp
HeroType randomBro = Heroes.CampaignBro.RandomElement();
foreach (PickupType pickup in Pickups.SpecialAmmo)
{
}
```

# Loading Textures and Sounds

Custom bros load their sprites and sounds through BroMaker, as [Loading Custom Sprites & Custom Audio](https://github.com/Broforce-Modding/Bro-Maker/wiki/Loading-Custom-Sprites-&-Custom-Audio) on the BroMaker wiki explains. Other mods can use RocketLib's `ResourcesController` and `CreateTexture`, both in `RocketLib.Utils`:

```csharp
string assetsFolder = Path.Combine(modEntry.Path, "assets");
Material material = ResourcesController.GetMaterial(assetsFolder, "crate.png");
Texture2D texture = ResourcesController.GetTexture(assetsFolder, "crate.png");
AudioClip clip = ResourcesController.GetAudioClip(assetsFolder, "crate_break.wav");
AudioClip[] steps = ResourcesController.GetAudioClipArray(assetsFolder, "step", 3);
sprite.SetTexture(texture);
```

`AudioClip` is in `UnityEngine.AudioModule.dll`, so add a reference to it from `libs` if your project doesn't have one.

* `GetMaterial` loads an image into a new material with the `Unlit/Depth Cutout With ColouredImage` shader.
* `GetTexture` gives you the image as a texture with point filtering, which keeps pixel art sharp.
* `GetAudioClip` loads a sound file, and `GetAudioClipArray` loads the number of numbered files you pass it, `step0.wav`, `step1.wav` and `step2.wav` above.
* These four keep what they load and return the same object the next time you ask for that path (`GetAudioClipArray` returns a new array of the same clips), so you can call them each time you need the file. If that object has been destroyed, they load the file again.
* Pass one of the game's asset names, like `"sharedtextures:GrenadeIcon"`, as the only argument to `GetMaterial`, `GetTexture` or `GetAudioClip` to load that asset from the game: `ResourcesController.GetMaterial("sharedtextures:GrenadeIcon")` loads the game's `GrenadeIcon` material.

`CreateTexture.FromTexture(ImagePath, texture)` loads the image if the file exists and copies the filtering settings from `texture`, and returns `texture` itself if the file doesn't exist, so you can fall back to a vanilla texture.

`CreateTexture.WithColor(color)` makes a `Texture2D` of one color and returns it as a `Texture`. Here it's the background of a `GUIStyle`:

```csharp
GUIStyle panelStyle = new GUIStyle();
panelStyle.normal.background = (Texture2D)CreateTexture.WithColor(new Color(0f, 0f, 0f, 0.5f));
```

# Main Menu Passwords

On the main menu, typing certain words turns on the game's cheats. `GamePassword`, in the `RocketLib` namespace, adds your own. You create one with the word and the code to run when it's typed:

```csharp
new GamePassword("moreammo", () => unlimitedAmmo = true);
```

A password is made of the letters A to Z, which are the keys the main menu reads, and case doesn't matter. Create each password once, in your mod's `Load` for example, since each copy runs your code when the word is typed.

# RocketLibUtils

`RocketLibUtils`, in `RocketLib.Utils`, has `MakeObjectUnpausable`:

```csharp
RocketLibUtils.MakeObjectUnpausable(overlay);
```

`MakeObjectUnpausable(gameObject)` gives the object the `Unpausable` tag. When the game pauses offline it turns off every active object that doesn't have that tag, so use this on objects of your own that need to keep running while the game is paused.
