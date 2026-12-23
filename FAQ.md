> Parts of this page describe RocketLib 2.5.0, which isn't released yet.

# Table of Contents

- [Getting started](#getting-started)
  - [How do I install mods?](#how-do-i-install-mods)
  - [How do I find my mods folder?](#how-do-i-find-my-mods-folder)
  - [How do I fix missing references when I build?](#how-do-i-fix-missing-references-when-i-build)
  - [Can I make a mod without knowing how to code?](#can-i-make-a-mod-without-knowing-how-to-code)
  - [How do I get Visual Studio to show descriptions of methods?](#how-do-i-get-visual-studio-to-show-descriptions-of-methods)
  - [Which versions of Unity, .NET and C# does the game use?](#which-versions-of-unity-net-and-c-does-the-game-use)
- [The game's code](#the-games-code)
  - [How do I find where the game does something?](#how-do-i-find-where-the-game-does-something)
  - [How do I get each player's bro?](#how-do-i-get-each-players-bro)
  - [How do I get a prefab by its resource name?](#how-do-i-get-a-prefab-by-its-resource-name)
  - [How do I check for ground below a bro?](#how-do-i-check-for-ground-below-a-bro)
- [Harmony patches](#harmony-patches)
  - [How do I call a private method or use a private field?](#how-do-i-call-a-private-method-or-use-a-private-field)
  - [Why isn't my patch working?](#why-isnt-my-patch-working)
  - [How do I change something in the middle of a method?](#how-do-i-change-something-in-the-middle-of-a-method)
  - [How do I make my patch work with another mod that patches the same method?](#how-do-i-make-my-patch-work-with-another-mod-that-patches-the-same-method)
- [Logs and debugging](#logs-and-debugging)
  - [How do I find the logs?](#how-do-i-find-the-logs)
  - [How do I write to the log from my mod?](#how-do-i-write-to-the-log-from-my-mod)
  - [How do I draw a hitbox or a line in the game?](#how-do-i-draw-a-hitbox-or-a-line-in-the-game)
- [Multiplayer](#multiplayer)
  - [How do I make my mod work online?](#how-do-i-make-my-mod-work-online)
- [Sprites and sounds](#sprites-and-sounds)
  - [How do I get the game's sprites and sounds?](#how-do-i-get-the-games-sprites-and-sounds)
  - [How do I draw sprites for a bro or a reskin?](#how-do-i-draw-sprites-for-a-bro-or-a-reskin)
- [Releasing](#releasing)
  - [How do I release my mod on Thunderstore?](#how-do-i-release-my-mod-on-thunderstore)
  - [How do I update my mod when a RocketLib or BroMaker update breaks it?](#how-do-i-update-my-mod-when-a-rocketlib-or-bromaker-update-breaks-it)
  - [Why isn't my mod showing up on Thunderstore after uploading it?](#why-isnt-my-mod-showing-up-on-thunderstore-after-uploading-it)
- [RocketLib](#rocketlib)
  - [How do I use RocketLib in my mod?](#how-do-i-use-rocketlib-in-my-mod)
  - [How do I add a custom keybinding?](#how-do-i-add-a-custom-keybinding)
  - [How do I save my mod's settings?](#how-do-i-save-my-mods-settings)
  - [How do I add an option to the game's menus?](#how-do-i-add-an-option-to-the-games-menus)
  - [How do I add my own action to the level editor's triggers?](#how-do-i-add-my-own-action-to-the-level-editors-triggers)
  - [How do I show a notification on screen?](#how-do-i-show-a-notification-on-screen)

---

## Getting started

### How do I install mods?

You install mods with r2modman, which downloads them from Thunderstore into a profile, and Unity Mod Manager (UMM) loads them into the game. UMM gets installed through r2modman too, and the Steam guide [How to Install Mods for Broforce](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447) goes through installing both. If you're using bt, `bt install UMM-UMM` installs UMM into the r2modman profile your `BroforcePath` points to (`Default` if you haven't set one), and creates that profile if it doesn't exist yet.

See [bt install](Using-the-broforce-tools-Script#bt-install).

<br>

### How do I find my mods folder?

It's the `UMM` folder in your r2modman profile. Mods go in the `Mods` folder inside it, custom bros go in [`BroMaker_Storage`](Finding-the-Mods-Folder#whats-inside), and UMM's log, `Core\Log.txt`, is in there as well. With r2modman's default profile it's here:

- **Windows:** `%APPDATA%\r2modmanPlus-local\Broforce\profiles\Default\UMM\`
- **Linux:** `~/.config/r2modmanPlus-local/Broforce/profiles/Default/UMM/`

If you're using a different profile, put its name in place of `Default`.

See [Finding the Mods Folder](Finding-the-Mods-Folder#profile-folder-path).

<br>

### How do I fix missing references when I build?

The build compiles against the game and Unity DLLs in `LibPath` (`Assembly-CSharp.dll`, `UnityEngine.dll`, `UnityModManager.dll` and others), and by default `LibPath` is `BroforceMods/libs` in the folder your repo is in. So either clone [BroforceMods](https://github.com/alexneargarder/BroforceMods) next to your repo, or set `LibPath` in `LocalBroforcePath.props`. If `LibPath` doesn't exist you'll get a `BRO0003` warning, and if your project references RocketLib or BroMakerLib and the build can't find that DLL you'll get `BRO0002` or `BRO0001`. Fix the path the warning names first, the missing reference errors come after it. `bt doctor` also checks that `LibPath` exists.

See [LibPath](The-Build-System#libpath) and [RocketLibPath and BroMakerLibPath](The-Build-System#rocketlibpath-and-bromakerlibpath).

<br>

### Can I make a mod without knowing how to code?

Yes, you can make a JSON bro with BroMaker ([Creating a Bro Via a JSON File](https://github.com/Broforce-Modding/Bro-Maker/wiki/Creating-a-Bro-Via-a-JSON-File)) or a DresserMod wardrobe ([Reskinning with DresserMod](Reskinning-with-DresserMod)). DresserMod replaces the textures of bros, enemies and other units with your own PNG images, and a reskin is just a JSON file plus the images, so there's nothing to build. If you want to write mods with code instead, you can learn C# from Microsoft's [C# documentation](https://learn.microsoft.com/dotnet/csharp/).

<br>

### How do I get Visual Studio to show descriptions of methods?

Visual Studio shows a method's or field's description on hover and in autocomplete when there's an `.xml` documentation file with the same name next to the DLL, and it has to be next to the same copy of the DLL your project references. The BroforceMods `libs` folder has the `.xml` files for Harmony, UnityModManager, the UnityEngine modules, Newtonsoft.Json and the game's classes (`Assembly-CSharp.xml`, which comes from [Broforce-Docs](https://github.com/Broforce-Modding/Broforce-Docs)). BroMaker's and RocketLib's Thunderstore packages install `BroMakerLib.xml` and `RocketLib.xml` next to their DLLs. The copy in `libs` can be behind the latest one, so to get the newest descriptions, or if your project references a different `Assembly-CSharp.dll` like the game's own copy, download [Assembly-CSharp.xml](https://github.com/Broforce-Modding/Broforce-Docs/blob/master/Assembly-CSharp.xml) from Broforce-Docs and put it next to the DLL your project references.

See [IntelliSense descriptions](Setting-Up-a-Development-Environment#intellisense-descriptions).

<br>

### Which versions of Unity, .NET and C# does the game use?

The game is on Unity 2017.4 (2017.4.7f1) and uses the Mono runtime with the .NET Framework 3.5 class library, so mods target .NET Framework 3.5. The C# version is 7.3 by default.

See [What the game runs on](Setting-Up-a-Development-Environment#what-the-game-runs-on), and [Unity version and API limits](Game-Code-Structure#unity-version-and-api-limits) for Unity APIs the game doesn't have.

## The game's code

### How do I find where the game does something?

First find the class the object uses, [RuntimeUnityEditor](Debugging-and-Logs#runtime-unity-editor) shows you the GameObject and its components while the game is running. Then open that class in a decompiler ([Decompiling and Searching the Game's Code](Viewing-Broforce's-Code)) and look for the method, and if it isn't there it's inherited, so check the base classes. To find what triggers a method, search for its callers. Also the class names don't always match what things are called in-game.

See [Finding where the game does something](Game-Code-Structure#finding-where-the-game-does-something).

<br>

### How do I get each player's bro?

`HeroController.players` is a static array of 4 `Player` objects, where the index is the player number from 0 to 3, and an entry is null if nobody is playing that slot. `Player.character` is the player's current bro, which is a `TestVanDammeAnim`, and it can be null too.

[HeroController and Player](Game-Code-Structure#herocontroller-and-player) has an example that loops over the players.

<br>

### How do I get a prefab by its resource name?

`InstantiationController.GetPrefabFromResourceName()` returns the prefab's `GameObject`. The name is in the format `<bundle>:<asset name>`, for example `"networkobjects:Grenade"`.

[Getting a prefab by its resource name](Game-Code-Structure#getting-a-prefab-by-its-resource-name) goes over the name format, the bundles, and how to list the names.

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

`bro` is any `TestVanDammeAnim`, like a player's `character` (see [How do I get each player's bro?](#how-do-i-get-each-players-bro)). `X` and `Y` are the bro's position, with `Y` at its feet. The ray starts 5 units above the feet and goes 16 down. The game uses 3D physics, so it's `Physics.Raycast`, not `Physics2D`. `Physics` and `RaycastHit` are in `UnityEngine.PhysicsModule.dll`, so add a reference to it from `libs` if your project doesn't have one.

`Map.groundLayer` includes Ground, IndestructibleGround and LargeObjects, but not platforms. If you want to check what the bro itself stands on, including platforms and closed doors and hatches, pass `bro.GetGroundLayer()` as the mask instead. That one leaves out platforms while the bro is holding down. If you only need to know whether the bro is standing on something, just use `bro.IsOnGround()`.

`Main.Log` is the logging method from the mod template's `Main` class ([Creating a basic mod](Creating-a-Unity-Mod-Manager-Mod-for-Broforce#creating-a-basic-mod)). The other masks and layers are in [Layers](Game-Code-Structure#layers).

## Harmony patches

### How do I call a private method or use a private field?

Inside a patch, add a parameter with the field's name and `___` in front of it (add `ref` if you want to change it), but that only works for fields. For a private method, call Harmony's `Traverse` or `AccessTools` on `__instance`, or use a reverse patch. Outside a patch you can use those too. For code that runs often, look the member up once and keep it in a static field.

See [Accessing private fields and methods](Patching-Functions-Using-Harmony#accessing-private-fields-and-methods).

<br>

### Why isn't my patch working?

Check first whether it applied. `PatchAll` stops at the first patch class it can't apply and throws, and without a try/catch your mod doesn't load and the UMM log doesn't say which patch failed or why. So wrap `harmony.PatchAll(assembly)` in a try/catch and log `ex.ToString()` with `modEntry.Logger.Error`. The usual causes are a misspelled method name, a method that's declared on a parent class, an overloaded method without its argument types, or patch parameter names that don't match the original's. If it applied but never runs for some objects, check whether their class overrides the method without calling `base`, and patch that override too.

See [When a patch fails to apply](Patching-Functions-Using-Harmony#when-a-patch-fails-to-apply) and [Methods from a parent class](Patching-Functions-Using-Harmony#methods-from-a-parent-class).

<br>

### How do I change something in the middle of a method?

Use a transpiler, which edits the original method's IL instructions. Harmony runs it while it builds the patched method rather than on each call, so a `Main.enabled` check doesn't belong in it, and switching the mod off in UMM doesn't undo it. To make it follow the switch, have the transpiler insert a call to a static method of yours that checks `Main.enabled` each time it runs.

See [Transpilers](Patching-Functions-Using-Harmony#transpilers). Finalizers and reverse patches are in [Other kinds of patches](Patching-Functions-Using-Harmony#other-kinds-of-patches).

<br>

### How do I make my patch work with another mod that patches the same method?

Harmony combines every mod's patches on a method, and you can set the order with a priority (`[HarmonyPriority(Priority.High)]`) or with `[HarmonyBefore("id")]` / `[HarmonyAfter("id")]` and the other mod's Harmony ID. A prefix that returns false skips the original and some of the later prefixes, but postfixes always run. `Harmony.GetPatchInfo` lists the patches on a method with their owner and priority.

See [When two mods patch the same method](Patching-Functions-Using-Harmony#when-two-mods-patch-the-same-method).

## Logs and debugging

### How do I find the logs?

The UMM log is `Core\Log.txt` in your profile's `UMM` folder. UMM clears it every time the game starts, so copy it before you start the game again. You can also see it in-game on the Logs tab of the UMM window (Ctrl+F10), or print it in a terminal with `bt log`. There's more about it in [The UMM log](Debugging-and-Logs#the-umm-log).

Unity's player log has crashes, exceptions that nothing caught (with their stack trace), and `Debug.Log` output. [The player log and crash reports](Debugging-and-Logs#the-player-log-and-crash-reports) says which versions write it and where, and where the crash reports are.

<br>

### How do I write to the log from my mod?

Use the logger on the `ModEntry` UMM passes to your entry method:

```csharp
Main.mod.Logger.Log("Spawned the bro");
Main.mod.Logger.Warning("No enemies left to target");
Main.mod.Logger.Error("Couldn't load the sprite");
```

UMM doesn't log `Debug.Log` output. [The player log and crash reports](Debugging-and-Logs#the-player-log-and-crash-reports) says where you can still find it on each version. `Logger.LogException(ex)` leaves out the stack trace, so log `ex.ToString()` instead ([Getting the stack trace into the UMM log](Debugging-and-Logs#getting-the-stack-trace-into-the-umm-log)). For custom bros, use BroMaker's `BMLogger` ([Debugging](https://github.com/Broforce-Modding/Bro-Maker/wiki/Debugging) on the Bro-Maker wiki).

See [Logging from your mod](Debugging-and-Logs#logging-from-your-mod).

<br>

### How do I draw a hitbox or a line in the game?

Use RocketLib's `DrawDebug` (namespace `RocketLib.Utils`), which has `DrawLine`, `DrawRectangle` and `DrawCrosshair`.

See [Drawing lines and shapes](RocketLib-Debug-Tools#drawing-lines-and-shapes).

## Multiplayer

### How do I make my mod work online?

For an RPC, mark the method `[AllowedRPC]` and call `Networking.Networking.RPC` with a `PID` target. `Networking.RPC` won't compile, because the class is inside a namespace with the same name, unless your `using Networking;` is inside your `namespace` block. Then it's the other way around, and `global::Networking.Networking.RPC` works either way. `IsMine` is true on the game that owns the object. `Networking.Instantiate` only works for the game's own spawnable prefabs, so a prefab your mod made can only be spawned locally, with `Object.Instantiate` or `SpawnProjectileLocally`.

See [Making a mod work online](Multiplayer-and-Online-Play#making-a-mod-work-online).

## Sprites and sounds

### How do I get the game's sprites and sounds?

Use [AssetStudioMod](https://github.com/aelurum/AssetStudioMod) (the GUI on Windows, the command line version on Linux), which exports textures as PNG and sounds as WAV. Most of them are in Unity asset bundles in `StreamingAssets` in the game's data folder (`Broforce_beta_Data` on Windows, `Broforce_Data` for the native Linux version), and the main ones are `sharedtextures.assetbundle` and `sharedsounds.assetbundle`. Texture names use the game's own spelling, so Rambro's main sheet is `RAMBO_anim`.

See [Extracting Sprites and Sounds](Extracting-Sprites-and-Sounds).

<br>

### How do I draw sprites for a bro or a reskin?

Start from an exported vanilla sheet and draw over it, that way every frame is already in place. The game draws sheets without smoothing, so use the pencil tool with anti-aliasing off, and save it as a PNG with a transparent background. The Bro-Maker wiki's [Spritesheets](https://github.com/Broforce-Modding/Bro-Maker/wiki/Spritesheets) page shows which frame is which.

See [Producing sprite art](Extracting-Sprites-and-Sounds#producing-sprite-art).

## Releasing

### How do I release my mod on Thunderstore?

You need a Thunderstore account and a team, and the team name is the namespace in your package's dependency string, which you can't change later. `bt init-thunderstore` creates `manifest.json`, `README.md`, a changelog and a placeholder `icon.png` (replace it with [your own icon](Releasing-on-Thunderstore#icon)), `bt package` makes the zip, and `bt package "<name>" --check` runs its checks without writing anything. Before you upload it on the [upload page](https://thunderstore.io/package/create/), remove the copy you've been testing with and test the zip with r2modman's Import local mod option in Settings.

See [Releasing on Thunderstore](Releasing-on-Thunderstore).

<br>

### How do I update my mod when a RocketLib or BroMaker update breaks it?

Update the library in your r2modman profile, rebuild against it, fix whatever broke, and test it. If a player already has the library, r2modman won't update it, no matter what version your manifest names. So when your update needs the newer library, raise the minimum in `Requirements` in your `Info.json` (like `"RocketLib-2.4.3"`) and mention in the changelog that players need to update.

See [Dependency updates](Releasing-on-Thunderstore#dependency-updates).

<br>

### Why isn't my mod showing up on Thunderstore after uploading it?

[After uploading](Releasing-on-Thunderstore#after-uploading) says how long a new package takes to show up. If yours still hasn't, check its page for a "Package rejected" notice. Thunderstore sometimes rejects packages that are fine, and you can get yours approved by posting in the `rejected-uploads` forum on [Thunderstore's Discord](https://discord.thunderstore.io/) with a link to it.

See [Rejected uploads](Releasing-on-Thunderstore#rejected-uploads).

## RocketLib

### How do I use RocketLib in my mod?

Add a reference to RocketLib in your `.csproj`, which `bt create` does for you when you pass `--with-rocketlib` (`-r`). Then install RocketLib through r2modman in the profile you test with. List RocketLib in `Requirements` and `LoadAfter` in your `Info.json` too, if [bt create](Using-the-broforce-tools-Script#bt-create) didn't do it for you.

See [Adding RocketLib to a project](RocketLib#adding-rocketlib-to-a-project) and [Info.json](RocketLib#infojson).

<br>

### How do I add a custom keybinding?

`AllModKeyBindings.LoadKeyBinding(modName, keyName)` (namespace `RocketLib`) returns a `KeyBindingForPlayers`, and you check it with `IsDown(player)` or `PressedDown(player)`. Its `OnGUI(out int player)` draws rebind buttons in the UMM window.

See [Creating a keybinding](RocketLib-Keybindings#creating-a-keybinding).

<br>

### How do I save my mod's settings?

With UMM, subclass `UnityModManager.ModSettings`, load it with `ModSettings.Load<T>(modEntry)`, and call `Save` from `OnSaveGUI`. RocketLib's `JsonModSettings` uses a JSON file with a version number instead, and migrates the file when you raise its version.

See [Settings](Unity-Mod-Manager-Reference#settings) and [RocketLib Mod Settings](RocketLib-Mod-Settings).

<br>

### How do I add an option to the game's menus?

Call RocketLib's `MenuRegistry.RegisterAction` to add an entry that runs your code, or `MenuRegistry.RegisterMenu<T>()` to add one that opens a menu of your own.

See [Adding an entry that runs code](RocketLib-Menus#adding-an-entry-that-runs-code).

<br>

### How do I add my own action to the level editor's triggers?

Write an info class extending RocketLib's `CustomTriggerActionInfo` and an action class extending `CustomTriggerAction<TInfo>`, then register the pair with `CustomTriggerManager.RegisterCustomTrigger` in your mod's `Load`.

See [RocketLib Custom Triggers](RocketLib-Custom-Triggers).

<br>

### How do I show a notification on screen?

Use RocketLib's `Notification.Show` from the `RocketLib.UI` namespace.

See [Showing a notification](RocketLib-Notifications#showing-a-notification).
