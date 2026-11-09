# Table of Contents

- [Getting started](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#getting-started)
  - [How do I install mods?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-install-mods)
  - [How do I find my mods folder?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-find-my-mods-folder)
  - [How do I fix missing references when I build?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-fix-missing-references-when-i-build)
- [The game's code](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#the-games-code)
  - [How do I find where the game does something?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-find-where-the-game-does-something)
  - [How do I get each player's bro?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-get-each-players-bro)
  - [How do I get a prefab by its resource name?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-get-a-prefab-by-its-resource-name)
  - [How do I check for ground below a bro?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-check-for-ground-below-a-bro)
- [Logs and debugging](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#logs-and-debugging)
  - [How do I find the logs?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-find-the-logs)
  - [How do I write to the log from my mod?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-write-to-the-log-from-my-mod)
- [Multiplayer](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#multiplayer)
  - [How do I make my mod work online?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-make-my-mod-work-online)

---

## Getting started

### How do I install mods?

You install mods with r2modman, which downloads them from Thunderstore into a profile, and Unity Mod Manager (UMM) loads them into the game. UMM gets installed through r2modman too, and the Steam guide [How to Install Mods for Broforce](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447) goes through installing both. If you're using bt, `bt install UMM-UMM` installs UMM into the r2modman profile your `BroforcePath` points to (`Default` if you haven't set one), and creates that profile if it doesn't exist yet.

See [bt install](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#bt-install).

<br>

### How do I find my mods folder?

It's the `UMM` folder in your r2modman profile. Mods go in the `Mods` folder inside it, custom bros go in [`BroMaker_Storage`](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder#whats-inside), and UMM's log, `Core\Log.txt`, is in there as well. With r2modman's default profile it's here:

- **Windows:** `%APPDATA%\r2modmanPlus-local\Broforce\profiles\Default\UMM\`
- **Linux:** `~/.config/r2modmanPlus-local/Broforce/profiles/Default/UMM/`

If you're using a different profile, put its name in place of `Default`.

See [Finding the Mods Folder](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder#profile-folder-path).

<br>

### How do I fix missing references when I build?

The build compiles against the game and Unity DLLs in `LibPath` (`Assembly-CSharp.dll`, `UnityEngine.dll`, `UnityModManager.dll` and others), and by default `LibPath` is `BroforceMods/libs` in the folder your repo is in. So either clone [BroforceMods](https://github.com/alexneargarder/BroforceMods) next to your repo, or set `LibPath` in `LocalBroforcePath.props`. If `LibPath` doesn't exist you'll get a `BRO0003` warning, and if your project references RocketLib or BroMakerLib and the build can't find that DLL you'll get `BRO0002` or `BRO0001`. Fix the path the warning names first, the missing reference errors come after it. `bt doctor` also checks that `LibPath` exists.

See [LibPath](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System#libpath) and [RocketLibPath and BroMakerLibPath](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System#rocketlibpath-and-bromakerlibpath).

## The game's code

### How do I find where the game does something?

First find the class the object uses, [RuntimeUnityEditor](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs#runtime-unity-editor) shows you the GameObject and its components while the game is running. Then open that class in a decompiler ([Viewing Broforce's Code](https://github.com/alexneargarder/BroforceMods/wiki/Viewing-Broforce's-Code)) and look for the method, and if it isn't there it's inherited, so check the base classes. To find what triggers a method, search for its callers. Also the class names don't always match what things are called in-game.

See [Finding where the game does something](https://github.com/alexneargarder/BroforceMods/wiki/Game-Code-Structure#finding-where-the-game-does-something).

<br>

### How do I get each player's bro?

`HeroController.players` is a static array of 4 `Player` objects, where the index is the player number from 0 to 3, and an entry is null if nobody is playing that slot. `Player.character` is the player's current bro, which is a `TestVanDammeAnim`, and it can be null too.

[HeroController and Player](https://github.com/alexneargarder/BroforceMods/wiki/Game-Code-Structure#herocontroller-and-player) has an example that loops over the players.

<br>

### How do I get a prefab by its resource name?

`InstantiationController.GetPrefabFromResourceName()` returns the prefab's `GameObject`. The name is in the format `<bundle>:<asset name>`, for example `"networkobjects:Grenade"`.

[Getting a prefab by its resource name](https://github.com/alexneargarder/BroforceMods/wiki/Game-Code-Structure#getting-a-prefab-by-its-resource-name) goes over the name format, the bundles, and how to list the names.

<br>

### How do I check for ground below a bro?

You can raycast down from the bro's position like this:

```csharp
RaycastHit hit;
if ( Physics.Raycast( new Vector3( bro.X, bro.Y + 5f, 0f ), Vector3.down, out hit, 16f, Map.groundLayer ) )
{
    Main.Log( "Ground below the bro: " + hit.collider.name );
}
```

`bro` is any `TestVanDammeAnim`, like a player's `character` (see [How do I get each player's bro?](https://github.com/alexneargarder/BroforceMods/wiki/FAQ#how-do-i-get-each-players-bro)). `X` and `Y` are the bro's position, with `Y` at its feet. The ray starts 5 units above the feet and goes 16 down. The game uses 3D physics, so it's `Physics.Raycast`, not `Physics2D`.

`Map.groundLayer` includes Ground, IndestructibleGround and LargeObjects, but not platforms. If you want to check what the bro itself stands on, including platforms and closed doors and hatches, pass `bro.GetGroundLayer()` as the mask instead. That one leaves out platforms while the bro is holding down. If you only need to know whether the bro is standing on something, just use `bro.IsOnGround()`.

`Main.Log` is the logging method from the mod template's `Main` class ([Creating a basic mod](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce#creating-a-basic-mod)). The other masks and layers are in [Layers](https://github.com/alexneargarder/BroforceMods/wiki/Game-Code-Structure#layers).

## Logs and debugging

### How do I find the logs?

The UMM log is `Core\Log.txt` in your profile's `UMM` folder. UMM clears it every time the game starts, so copy it before you start the game again. You can also see it in-game on the Logs tab of the UMM window (Ctrl+F10), or print it in a terminal with `bt log`.

Unity's player log has crashes, exceptions that nothing caught (with their stack trace), and `Debug.Log` output. It's here:

- **Windows:** `%USERPROFILE%\AppData\LocalLow\Free Lives\Broforce\output_log.txt`
- **Linux, native version:** `~/.config/unity3d/Free Lives/Broforce/Player.log`

The Proton path is in [The player log](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs#the-player-log), and there's more on the UMM log in [The UMM log](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs#the-umm-log).

<br>

### How do I write to the log from my mod?

Use the logger on the `ModEntry` UMM passes to your entry method:

```csharp
Main.mod.Logger.Log("Spawned the bro");
Main.mod.Logger.Warning("No enemies left to target");
Main.mod.Logger.Error("Couldn't load the sprite");
```

`Debug.Log` only goes to the player log. `Logger.LogException(ex)` leaves out the stack trace, so log `ex.ToString()` instead ([Getting the stack trace into the UMM log](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs#getting-the-stack-trace-into-the-umm-log)). For custom bros, use BroMaker's `BMLogger` ([Debugging](https://github.com/Gorzontrok/Bro-Maker/wiki/Debugging) on the Bro-Maker wiki).

See [Logging from your mod](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs#logging-from-your-mod).

## Multiplayer

### How do I make my mod work online?

For an RPC, mark the method `[AllowedRPC]` and call `Networking.Networking.RPC` with a `PID` target. `Networking.RPC` won't compile, because the class is inside a namespace with the same name, unless your `using Networking;` is inside your `namespace` block. Then it's the other way around, and `global::Networking.Networking.RPC` works either way. `IsMine` is true on the game that owns the object. `Networking.Instantiate` only works for the game's own spawnable prefabs, so a prefab your mod made can only be spawned locally, with `Object.Instantiate` or `SpawnProjectileLocally`.

See [Making a mod work online](https://github.com/alexneargarder/BroforceMods/wiki/Multiplayer-and-Online-Play#making-a-mod-work-online).
