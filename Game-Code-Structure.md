This page covers the game classes you'll run into first when making a mod and how they relate to each other. It also goes over the physics layers, getting a prefab by its resource name, and the parts of the Unity API that the game's version of Unity doesn't have.

The [Decompiling and Searching the Game's Code](Viewing-Broforce's-Code) page explains how to decompile the game and search through its code. For the methods and fields of a specific class, see the [Broforce-Docs wiki](https://github.com/Broforce-Modding/Broforce-Docs/wiki). It has pages for `HeroController`, `Player`, `Map`, `Unit`, `TestVanDammeAnim`, `BroBase`, `Rambro`, `Mook`, `Projectile`, `ProjectileController`, `Grenade` and others, and the URL for a class's page is `https://github.com/Broforce-Modding/Broforce-Docs/wiki/<ClassName>`.

## Finding where the game does something

First you need to know which class the object you're interested in uses. [RuntimeUnityEditor](Debugging-and-Logs#runtime-unity-editor) shows you the `GameObject` and its components while the game is running, and the [Decompiling and Searching the Game's Code](Viewing-Broforce's-Code) page explains how to use it for this.

Class names don't always match what things are called in game. `HeroType.HaleTheBro` uses the `BroCeasar` class for example. Most enemy classes start with `Mook` (`MookTrooper`, `MookBigGuy`, `MookDog`).

Once you know the class, open it in the decompiler and look for the method. If it isn't there then it's inherited, so you'll have to check the base classes. The next section has the hierarchy. The `Rambro` class for example only overrides `Awake` and `FireWeapon`, the rest of Rambro's moves are in `BroBase` and `TestVanDammeAnim`.

Method names usually describe the action, like `UseFire`, `FireWeapon`, `UseSpecial`, `StartMelee`, `Jump`, `Damage` and `Death`. To find what triggers one of them, search for its callers.

Some names in the code are misspelled, like `Map.GetCollumn` or the `turnAroundWhhileUsingSpecials` field, so you'll probably have better luck searching for part of a word.

To change what the code does you'll need a Harmony patch, which is covered on the [Patching Functions Using Harmony](Patching-Functions-Using-Harmony) page. Patching a method on a base class like `BroBase` changes every derived class that doesn't override it, plus any override that calls `base`. A method on `TestVanDammeAnim` also runs for enemies. To only change the bros, have your patch check `__instance is BroBase` first and do nothing if it isn't.

## The main classes

Here's the inheritance chain for `Rambro`:

`NetworkObject` → `BroforceObject` → `NetworkedUnit` → `Unit` → `TestVanDammeAnim` → `BroBase` → `Rambro`

`NetworkObject` derives from `MonoBehaviour`.

### `HeroController` and `Player`

`HeroController` is an object in the scene, and you can get it with `HeroController.Instance`. The static `HeroController.players` is an array of 4 `Player` objects, where the index is the player number from 0 to 3. An entry is null when nobody is playing in that slot.

It also handles lives and checkpoints, the avatars and HUD, and finding the nearest player for the enemy AI. You can get the hero prefab for a `HeroType` with `HeroController.GetHeroPrefab`, and swap a player's bro with `HeroController.ChangeBro(playerNum, heroType)`.

There's one `Player` per player, and it stays the same when their bro changes. It has the player's controller number, lives and HUD. Its `character` property is the current bro, which is a `TestVanDammeAnim` and can be null. `GetInput` reads the controller. On the game that owns the bro, `TestVanDammeAnim.CheckInput` calls it every frame to set the bro's input flags, and on the other games `CheckInput` takes them from the input the owner sent instead. `SpawnHero` spawns a bro.

This gets each player's bro:

```csharp
for ( int i = 0; i < HeroController.players.Length; i++ )
{
    Player player = HeroController.players[i];
    if ( player == null || player.character == null )
    {
        continue;
    }
    TestVanDammeAnim bro = player.character;
    Main.Log( "Player " + i + " is playing " + bro.GetType().Name );
}
```

`Main.Log` is the logging method from the mod template's `Main` class (see [Creating a Unity Mod Manager Mod for Broforce](Creating-a-Unity-Mod-Manager-Mod-for-Broforce)).

### `Map`

`Map` is the loaded level, and you get it with `Map.Instance`.

The blocks are in a grid, `Map.blocks`. You can get one with `Map.GetBlock(collumn, row)`, and convert a world position to the grid with `Map.GetRow` and `Map.GetCollumn`.

`Map.units` is the list of units in the level. Units add themselves to it through `Map.RegisterUnit` when they spawn, apart from `AlienSandWorm` and its subclasses other than `AlienWormFacehuggerLauncher`.

`Map` also has static helpers that damage units by looping over `Map.units`. These are `Map.HitUnits`, `Map.ExplodeUnits` and `Map.HitClosestUnit`, plus `Map.DamageDoodads` for doodads. Projectiles and grenades use them.

The common layer masks are static fields on `Map` too, like `Map.groundLayer` (see the layers section below). Level themes are in `activeTheme`, `jungleThemeReference` and the other theme fields.

### `Unit`, `TestVanDammeAnim` and `BroBase`

`BroforceObject` is the base class for units, projectiles, grenades and a lot of other game objects. It has `health` and `maxHealth`, the position as `X` and `Y`, and the speed as `xI` and `yI`.

`NetworkedUnit` adds `playerNum`, which is 0 to 3 for players and usually -1 for enemies, plus `IsHero` and `IsEnemy`. A few units use other values, like -2 for an `AlienXenomorph` without its brain box and 5 for a caged `RescueBro` or for a bro once it's recalled or reaches the level exit.

`Unit` is for things that can be damaged and killed, so it has `Damage`, `Knock`, `Stun`, `Death` and `GibNow`. Vehicles like `Tank` and `Mech` derive from `Unit` directly.

Movement doesn't use Unity physics. The speed is in `xI` and `yI`, and ground and wall checks are raycasts against layer masks. The `Rigidbody` that `TestVanDammeAnim` adds is kinematic, with gravity turned off.

`TestVanDammeAnim` contains the code for any character, which includes:

- running, jumping, wall climbing, ladders and hanging
- firing (`StartFiring`, `RunFiring`, `UseFire`, `FireWeapon`)
- specials (`PressSpecial`, `UseSpecial`, `AnimateSpecial`)
- damage and death
- animation

Bros derive from it, and so do enemies through `Mook`. `Villager`, `Animal`, `RescueBro` (the caged bros you rescue) and a few others derive from it as well. Characters with a `playerNum` outside 0 to 3 get their input from their AI instead of from a controller. That's the `enemyAI` field, a `PolymorphicAI` component such as `MookTrooperAI`.

`BroBase` derives from `TestVanDammeAnim` and contains the code that only playable bros use. That includes melees, pocketed specials (airstrikes, steroids and the others you pick up in levels), what the flex powers do, and the bro sounds. The flex animation itself is in `TestVanDammeAnim.AnimateGesture`, and the flex powers a player has are kept on `Player` (`AddFlexPower`).

Melees start in `BroBase.StartMelee`, which switches on the bro's `meleeType` field (the `BroBase.MeleeType` enum). `Knife` and `Punch` are `BroBase`'s own melees and are handled by `StartKnifeMelee` and `StartPunch`. The other types, like `Disembowel`, `FlipKick`, `ChuckKick`, `VanDammeKick` and `Custom`, call `StartCustomMelee`. That gets overridden in the bro's class or in a bro class it derives from, like `NorrisBro`, `VanDammeBro` or `PistolWhipBro`. So for a knife or punch melee you'll usually want to look in `BroBase`, and for any other melee look in the bro's class and the bro classes above it. Some bros override part of the knife melee too. `IndianaBrones` and `CaseyBroback` override `StartKnifeMelee`, and `Desperabro`, `TheBrofessional` and `Broffy` override `AnimateKnifeMelee` and `PerformKnifeMeleeAttack`. `ScorpionBro`, `Desperabro`, `BroveHeart` and `TheBrofessional` override `StartMelee` itself.

The default special, `TestVanDammeAnim.UseSpecial`, throws the bro's `specialGrenade`.

These defaults are Rambro's moves. The `Rambro` class only sets `isHero` in `Awake`, and its `FireWeapon` mostly just adds a bullet casing before calling `base.FireWeapon`, plus a couple of small changes for ProcGen mode and ziplines. A bro class only overrides what's different about that bro.

Most bro classes derive from `BroBase` directly, but some derive from another bro's class:

| Class | Derives from | Bro classes that derive from it |
|---|---|---|
| `PistolWhipBro` | `BroBase` | `BroHard`, `ChevBrolios`, `BoondockBro` |
| `BoondockBro` | `PistolWhipBro` | `BillyConnolly` |
| `ThrowingKnifeBro` | `BroBase` | `Blade`, `BrocSnipes` |
| `Blade` | `ThrowingKnifeBro` | `Nebro`, `BronanTheBrobarian`, `TheBrolander` |
| `BrocSnipes` | `ThrowingKnifeBro` | `BroLee`, `TheBrode` |
| `NorrisBro` | `BroBase` | `BrodellWalker`, `ColJamesBrodock` |
| `VanDammeBro` | `BroBase` | `BroniversalSoldier`, `TimeBroVanDamme` |
| `Rambro` | `BroBase` | `TheBrocketeer`, `BroshipTrooper` |
| `TollBroad` | `BroBase` | `BroMax` |

So `Nebro` also runs whatever `Blade` and `ThrowingKnifeBro` code it doesn't override, and if you patch `Blade` it changes Nebro, Bronan and The Brolander too. `PistolWhipBro`, `ThrowingKnifeBro`, `NorrisBro` and `VanDammeBro` aren't playable bros themselves, they just hold the code their subclasses share.

If you're making a custom bro with BroMaker, its `CustomHero` class derives from `BroBase`, and the [Overriding Methods to Add New Functionality](https://github.com/Broforce-Modding/Bro-Maker/wiki/Overriding-Methods-to-Add-New-Functionality) page on the Bro-Maker wiki goes over which methods to override.

### `Mook`

`Mook` derives from `TestVanDammeAnim` and is the base class for most enemies, like `MookTrooper`, `MookBigGuy`, `MookDog`, `MookJetpack`, the aliens (`Alien`, `AlienXenomorph`), the hell enemies and `Satan`. About 40 classes derive from it.

### `Projectile` and `Grenade`

`Projectile` derives from `BroforceObject` and is used for bullets, rockets, thrown knives and the like. It moves each frame, hits units through `Map.HitUnits`, and hits the ground and doodads. About 50 classes derive from it.

`Grenade` derives from `Shrapnel`, which derives from `BroforceObject`. A grenade bounces, counts down its `life`, and explodes in `Death` through `Map.ExplodeUnits`.

You can spawn either one with `ProjectileController`. `SpawnProjectileLocally` and `SpawnGrenadeLocally` only create it on your machine, while `SpawnProjectileOverNetwork` and `SpawnGrenadeOverNetwork` go through the network.

### `Networking`

Online play goes through the static `Networking` class. It's in a namespace that's also called `Networking`, so from a mod you call it as `Networking.Networking.RPC(...)` (`global::Networking.Networking.RPC(...)` if your `using Networking;` is inside your `namespace` block), or add an alias like `using Net = Networking.Networking;`.

`Networking.RPC` calls a method over the network and `Networking.Instantiate` spawns a prefab over the network. To tell whether your machine owns an object, check its `IsMine`.

The [Multiplayer and Online Play](Multiplayer-and-Online-Play) page has more details.

## Getting a prefab by its resource name

`InstantiationController.GetPrefabFromResourceName()` returns the prefab `GameObject` for a resource name. You can use it for effects, theme holders, grenades, projectiles and other game objects.

```csharp
// Get a theme holder
ThemeHolder theme = InstantiationController.GetPrefabFromResourceName( "themeholders:Themeholder Jungle" ).GetComponent<ThemeHolder>();
```

Theme holders are also available through `Map.Instance`:

```csharp
ThemeHolder jungleTheme = Map.Instance.jungleThemeReference;
```

The name format is `<bundle>:<asset name>`. The bundle is one of the `<bundle>.assetbundle` files in the game's `StreamingAssets` folder (`networkobjects`, `sharedassets`, `sharedtextures`, `themeholders`, `expendabros` and others), and the asset name is the name of the object in that bundle. For example, this gets the grenade prefab from `networkobjects`:

```csharp
Grenade grenade = InstantiationController.GetPrefabFromResourceName( "networkobjects:Grenade" ).GetComponent<Grenade>();
```

For assets that aren't a `GameObject`, like materials, textures and sounds, you can use `GameSystems.ResourceManager.LoadAssetSync<T>(name)` instead. It's in the `TFBGames.Systems` namespace, needs a reference to `BitCode.AssetManagement.dll` from `libs`, and takes the same name format, for example `sharedtextures:GrenadeIcon`, which is a `Material`.

To see the names of the game's spawnable prefabs, go through `InstantiationController.PrefabManifest.Spawnables`. It only has the prefabs from `networkobjects` and `expendabros`, so materials, textures, sounds and the other bundles aren't in it. Each one's `ResourceName` is in this format, so you can print them like this:

```csharp
foreach ( var spawnable in InstantiationController.PrefabManifest.Spawnables )
{
    Main.Log( spawnable.ResourceName );
}
```

For the other bundles, `GameSystems.BundleManager["sharedtextures"].GetAllAssetNames()` lists a bundle's assets as full lowercase paths, like `assets/world/heroes/3d avatars/grenadeicon.mat`, and needs a reference to `BitCode.dll`. The name to load is the file name without its extension, in any case. When a `.mat` and a `.png` share a name, that name always loads the same one of them, and asking for the other's type throws an `InvalidCastException`. To get a particular one, pass its full path as the name, like `sharedtextures:assets/world/heroes/3d avatars/grenadeicon.png`.

If a name doesn't exist in the bundle, the game's resource manager throws an `ArgumentNullException` rather than returning null.

At startup, while the game is still on its loading screen, these lookups can return null. Once you're in a level they work.

## Layers

These are the game's layers, what's on each one, and what the code does with it. Nothing uses the ones left blank.

| Layer | Name | What's on it |
|---|---|---|
| 0 | Default | The bros, apart from Predabro in and after stealth mode and a bro being recalled (see Displacement, Units and Effects). Also aliens, ninja mooks (`MookNinja`), villagers and the caged bros you rescue (`RescueBro`). Pickups are on it too, with no collider. `Map.defaultLayer` |
| 1 | TransparentFX | The chat wheel's letters |
| 2 | Ignore Raycast | The rotor triggers on enemy helicopters and blimps |
| 3 | (unnamed) | |
| 4 | Water | Oil and water particles (`OilParticle`, `WaterParticle`). Projectiles and burning oil find the oil to set alight through `Map.waterLayer` |
| 5 | UI | The level-end screen, the chat, HUD text and reaction bubbles |
| 6 | (unnamed) | |
| 7 | (unnamed) | |
| 8 | Ground | Terrain blocks, including indestructible ones like `SteelBlock`, plus crates, barrels, bridges, cages and enemy spawn doors (`MookDoor`). Grenades are on it too, with no collider. In every ground mask |
| 9 | Ladders | Ladder blocks, and the chains in Hell levels. `Map.ladderLayer` |
| 10 | Finish | The level exit. That's the helicopter's ladder (`HelicopterLadders`) everywhere but Hell, where it's the exit portal (`HeroLevelExitPortal`), which stays on Ground until it opens. `Map.victoryLayer` |
| 11 | RenderToTexture | Cutscene titles and subtitles |
| 12 | IndestructibleGround | Only some boss parts (`BossBlockWeapon`). Indestructible terrain is on Ground. In `Map`'s ground masks and `TestVanDammeAnim.groundLayer`, but not `Projectile.groundLayer` |
| 13 | MobileBarriers | Riot shield mooks (`MookRiotShield`), mechs (`MookArmouredGuy`) and some bosses like the Megacockter. It blocks characters. `Map.barrierLayer` |
| 14 | HideInScene | |
| 15 | Platform | Things a character can stand on and drop through, like ladder tops, checkpoints, the tops of trucks and motorbikes, bins and vents. Tanks, enemy helicopters (`Mookopter`) and Terrorbot (`GoliathMech`) are on it as well. `Map.platformLayer` |
| 16 | DirtyHippie | Closed doors and hatches, props you can shoot apart like blinds, gratings and street lamps, and the parachutes on bros, mooks and crates. `Map.fragileLayer` |
| 17 | FLUI | Mostly the HUD and the level-end screen, which have no colliders. The only colliders on it are damage relays on vehicles, like the blimp's balloon. Projectiles and some melee attacks hit it like ground. In `Map.groundAndDamageableObjects` |
| 18 | Background | Marks left by destroyed blocks, and background bushes and cars |
| 19 | Parallax | Parallax backgrounds and clouds, and some gibs and explosion puffs |
| 20 | Movetivate | Open doors and hatches. `TestVanDammeAnim.openDoorsLayer` |
| 21 | Victory | The blood, gibs and other effects that `CutsceneEffectsController` creates |
| 22 | Switches | Switches like elevator buttons, alarms and an empty mech's pilot switch. The game looks a switch up in `Map.switches` by its position first, and `Map.switchesLayer` is only its fallback |
| 23 | Displacement | Predabro in stealth mode, and distortion effects |
| 24 | Cutscene | The cutscene letterbox bars |
| 25 | Units | Most enemies, like mooks (`MookTrooper`), bruisers, dogs, turrets, most Hell enemies and Satan, plus pigs. A unit that dies stays on it with its collider turned off. `Map.unitLayer` |
| 26 | Lighting | Glow sprites, like muzzle flashes |
| 27 | Foliage | Background trees |
| 28 | Effects | Bullets, which have no collider, many effect prefabs, and a bro being recalled (`TestVanDammeAnim.RecallBro`). Plenty of other effects are on Default, Parallax or Units |
| 29 | FriendlyBarriers | Things that block enemy bullets for the players, like Bro Max's boomerang while it's flying and a mech once someone is piloting it. Enemies' bullets bounce off it |
| 30 | LargeObjects | Sandworm and boneworm bodies and other big boss parts. In `Map.groundLayer` but not `Map.groundLayerStrict` |
| 31 | Hanging | Not ceilings, which are Ground. A character can only climb along a ceiling while something on this layer is within 4 units of it (`CanCheckClimbAlongCeiling`), though some bros like Brondle Fly override that. The only thing on it is the Hanging Vines doodad's collider, and no campaign level uses that doodad. `Map.hangingLayer` |

Even though it's a 2D game, Broforce uses 3D physics (`Physics.Raycast`, `Physics.OverlapSphere`, `Collider`) at z = 0, so `Physics2D` queries don't see its colliders.

A raycast won't find everything in a level though:

- Terrain blocks more than a short way off screen get deactivated, so a raycast there hits nothing, but they're all still in `Map.blocks`.
- Bullets, grenades, shrapnel, gibs and pickups don't have colliders. `Map.projectiles` and `Map.grenades` have the bullets and grenades that are in play.

`Map` has the common masks as static `LayerMask` fields, which get set in `Map.Awake`:

- `Map.groundLayer` is Ground + IndestructibleGround + LargeObjects
- `Map.groundLayerStrict` is Ground + IndestructibleGround
- `Map.groundAndDamageableObjects` is Ground + IndestructibleGround + LargeObjects + FLUI
- `platformLayer`, `ladderLayer`, `fragileLayer`, `barrierLayer`, `unitLayer`, `hangingLayer`, `waterLayer`, `switchesLayer`, `victoryLayer` (Finish), `defaultLayer` and `largeObjectsLayer` are single layers

Projectiles set their own masks in `Projectile.Awake`, and those decide what a bullet does when it reaches each layer:

- `groundLayer` is Ground + LargeObjects + FLUI. A bullet stops on these and damages what it hit.
- `barrierLayer` is MobileBarriers + IndestructibleGround. A player's bullet bounces off these, and an enemy's goes straight through.
- `friendlyBarrierLayer` is FriendlyBarriers. An enemy's bullet bounces off it, and its `playerNum` becomes 5.
- `fragileLayer` is DirtyHippie. A bullet goes through it and damages what's on it.

Bouncing only applies to a bullet with `canReflect` and `horizontalProjectile` set, which is the default, and a projectile with `horizontalProjectile` off bounces off `friendlyBarrierLayer` no matter who fired it. Off `barrierLayer` a player's bounces too. A player's bullet that reaches a riot shield mook from the front can bounce off the shield.

Characters have their own masks as well. `TestVanDammeAnim.groundLayer` is Ground + IndestructibleGround + LargeObjects by default. `GetGroundLayer()` returns what a character stands on, which is ground, platforms and DirtyHippie, but it leaves out platforms while down is held so the character can drop through them.

Hits on units mostly don't use layers. `Map.HitUnits` and the other helpers loop over `Map.units` and compare positions, and `Map.units` has units whatever their layer, dead ones included. Only some code raycasts on the Units layer, and bros aren't on it, apart from Predabro, who gets moved to it when his stealth mode ends.

## Unity version and API limits

The game runs on an old version of Unity, so Unity's current docs list APIs it doesn't have. Use the [Unity 2017.4 Scripting Reference](https://docs.unity3d.com/2017.4/Documentation/ScriptReference/) instead. [What the Game Runs On](Setting-Up-a-Development-Environment#what-the-game-runs-on) has the exact Unity, .NET and C# versions.

These give you a compile error if you use them:

- `GameObject.TryGetComponent` / `Component.TryGetComponent`: use `GetComponent` and check for null
- `Object.FindAnyObjectByType`, `FindFirstObjectByType`, `FindObjectsByType`: use `Object.FindObjectOfType` / `FindObjectsOfType`
- `Texture2D.Reinitialize`: use `Texture2D.Resize`
- `Math.Min`, `Math.Max` and most of `System.Math`: the game has its own `Math` class in the global namespace, which hides `System.Math`, so anything that class doesn't have fails with CS0117. Use `Mathf` or write `System.Math`.
