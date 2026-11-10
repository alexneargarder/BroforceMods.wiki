Making a custom bro? Start at the [Bro-Maker wiki](https://github.com/Gorzontrok/Bro-Maker/wiki).

Welcome to the BroforceMods wiki!

This wiki aims to explain how to create mods for Broforce.

# Prerequisites for Creating a Mod
* Experience in Programming (ideally C#) - Required for mods with code. If you're new to C#, Microsoft's [C# documentation](https://learn.microsoft.com/dotnet/csharp/) is a good place to learn it.
* Experience with the Unity Engine - Optional
* Experience with the Harmony Library - Optional

## Explanation

I would recommend having some amount of programming experience, ideally in C#, before trying to make a Broforce mod. C#'s syntax basically feels like a combination of Java and C++, so if you have experience with either of those languages, C# should be fairly easy to learn. Broforce doesn't have official modding support, which means there's no modding API, so you'll need to be able to read code well enough to look through Broforce's source code and figure out which parts you have to modify to make the changes you're trying to make with your mod. It would also be helpful to have some knowledge of how the Unity Engine works and how to patch functions with the Harmony library, but it's not required.

For reference, when I started making mods, I only had a little bit of experience with C#, but a decent amount of experience with Java and C++. I had no modding experience and no experience with the Unity Engine. There were also no existing mods for Broforce to work off of. Despite that I was able to figure it out and make some fairly complex mods. So I would say it's not quite as hard as it might sound at first, and it should be even easier for you hopefully, since you have my mods and this wiki to work off of.

If you don't want to write code, there are two routes that don't need any: a [JSON bro](https://github.com/Gorzontrok/Bro-Maker/wiki/Creating-a-Bro-Via-a-JSON-File) or a wardrobe made with [DresserMod](https://github.com/alexneargarder/BroforceMods/wiki/Reskinning-with-DresserMod).

# Table of Contents
## Getting started
* [How to install Unity Mod Manager and my mods](https://steamcommunity.com/sharedfiles/filedetails/?id=2434812447)
* [Setting Up a Development Environment](https://github.com/alexneargarder/BroforceMods/wiki/Setting-Up-a-Development-Environment)
  * If you're experienced with programming and modding games, you may want to skip or just skim through this page.
* [Creating a Unity Mod Manager Mod for Broforce](https://github.com/alexneargarder/BroforceMods/wiki/Creating-a-Unity-Mod-Manager-Mod-for-Broforce)
* [The `bt` command](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script)
  * Covers the `bt` CLI, which sets up your repo, creates new projects and packages them for Thunderstore. It can also install mods from Thunderstore and show the UMM log.
* [The Build System](https://github.com/alexneargarder/BroforceMods/wiki/The-Build-System)
  * How `BroforceModBuild.targets` builds your mod and installs it into the game, and how to build on Windows and Linux.
* [Finding the Mods Folder](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder)

## The game's code
* [Decompiling and Searching the Game's Code](https://github.com/alexneargarder/BroforceMods/wiki/Viewing-Broforce's-Code)
* [Game Code Structure](https://github.com/alexneargarder/BroforceMods/wiki/Game-Code-Structure)
* [Patching Functions Using Harmony](https://github.com/alexneargarder/BroforceMods/wiki/Patching-Functions-Using-Harmony)
  * Harmony is what we use to actually change the game's code.
* [Extracting Sprites and Sounds](https://github.com/alexneargarder/BroforceMods/wiki/Extracting-Sprites-and-Sounds)

## Without code
* [Reskinning with DresserMod](https://github.com/alexneargarder/BroforceMods/wiki/Reskinning-with-DresserMod)
* [Creating a Bro Via a JSON File (Bro-Maker wiki)](https://github.com/Gorzontrok/Bro-Maker/wiki/Creating-a-Bro-Via-a-JSON-File)

## Testing
* [Debugging and Logs](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs)
* [Multiplayer and Online Play](https://github.com/alexneargarder/BroforceMods/wiki/Multiplayer-and-Online-Play)

## Releasing
* [Releasing on Thunderstore](https://github.com/alexneargarder/BroforceMods/wiki/Releasing-on-Thunderstore)

## Reference
* [Unity Mod Manager Reference](https://github.com/alexneargarder/BroforceMods/wiki/Unity-Mod-Manager-Reference)
* [Broforce-Docs wiki](https://github.com/alexneargarder/Broforce-Docs/wiki)
* [Broforce-Templates](https://github.com/alexneargarder/Broforce-Templates)
* [Thunderstore Broforce community](https://thunderstore.io/c/broforce/)
* [FAQ](https://github.com/alexneargarder/BroforceMods/wiki/FAQ)

# Getting Help
If you have questions or need help, you can join the [Free Lives Discord Server](https://discord.gg/freelives) and post your questions in the bf-mods channel.
