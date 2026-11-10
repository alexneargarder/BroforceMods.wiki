Gorzontrok's DresserMod lets you replace the textures of bros, enemies and other units with your own PNG images. It also works on doodads, projectiles and some other objects, and it can set field values on them as well, but it doesn't reskin blocks. A reskin is just a JSON file plus your PNG images, so you don't need to write any code or build anything.

You can install [DresserMod from Thunderstore](https://thunderstore.io/c/broforce/p/Gorzontrok/DresserMod/) through r2modman, which will install its dependencies, UMM and RocketLib, along with it.

DresserMod's docs call one look for one kind of object an attire. The kind of object it's for is the wearer, and all the attires for one wearer make up a wardrobe.

# Where DresserMod looks for wardrobes

DresserMod reads attires from a folder called `DM_Wardrobes`, which is located next to the `Mods` folder. If you're using r2modman, it'll be at `UMM\DM_Wardrobes` in your [profile folder](https://github.com/alexneargarder/BroforceMods/wiki/Finding-the-Mods-Folder). If the folder doesn't exist, DresserMod creates it when the game starts. It reads subfolders too, and wardrobe packages from Thunderstore are each installed in their own folder in there.

How DresserMod reads a file depends on how its name ends:

- Files ending in `.fa.json` hold one attire, in the format described in [INSTRUCTIONS.md](https://github.com/Gorzontrok/Mods-Broforce/blob/main/DresserMod/INSTRUCTIONS.md).
- Files ending in `.ac.json` hold several attires in an `Attires` list.
- Any other `.json` file, besides `Info.json`, is read as DresserMod's older, flat format.

INSTRUCTIONS.md explains the attire format itself (the `Name`, `Wearer`, `Clothes` and `Stats` fields, and dot paths like `player.hud.avatar`). Name your attire files `<name>.fa.json`.

Each time an object spawns, DresserMod picks one of its wearer's enabled attires at random.

# DresserMod's menu

DresserMod's options are in its entry in Unity Mod Manager's in-game menu.

The **Reload Mod** button re-reads `DM_Wardrobes`, and objects that spawn after you reload use the new JSON files. DresserMod keeps each image it loads until the game restarts, though, so an edited PNG keeps its old look until then. It also keeps them by file name only, so if two wardrobes use the same image name (like both keeping `placeholder.png`), both show whichever one loaded first. To avoid that, give each image a name no other wardrobe uses.

The **Storage Browser** tab lists the wearers that have attires. When you select one, it lists that wearer's attires, and selecting an attire shows its Enabled/Disabled button, its folder and its clothes (the first attire starts out selected). Disabling an attire only lasts until you press **Reload Mod** or restart the game. To keep one off, move its file out of `DM_Wardrobes` or rename it so it doesn't end in `.json`. A wardrobe from Thunderstore can be switched off in r2modman instead, which renames its files to end in `.old`.

Neither tab shows up until at least one attire has loaded. Until then the menu only has **Reload Mod** and the text "No skin in assets folder." The **Settings** tab has these options:

- **Can have default skin** keeps the vanilla look as one of the random picks.
- **Use Attires Stats** has to be on for `Stats` values to be applied. It's off by default.
- **Create 'Attire' JSON File** and **Create 'Attire Collection' JSON File** write a blank `<name>.fa.json` or `<name>.ac.json` into `DM_Wardrobes`, using the name you enter in the text field.

If a file fails to load, DresserMod writes its path and the error to [UMM's log](https://github.com/alexneargarder/BroforceMods/wiki/Debugging-and-Logs).

# Creating a wardrobe

You can create a new wardrobe project with the [broforce-tools script](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script):

```bash
bt create -t wardrobe
```

This copies the [Wardrobe Template](https://github.com/alexneargarder/Broforce-Templates/tree/master/Wardrobe%20Template) into a folder named after your project, which gives you:

- A `.fa.json` named after the project, with `Name` set to the project name, `Wearer` left empty, `Clothes` holding a `sprite` entry that points at `placeholder.png`, and an empty `Stats`.
- `placeholder.png`, a 16x16 image.

It also creates a `Changelog.md` in your repo's `Releases` folder, inside a folder named after the project.

If you aren't using `bt`, write the first attire file by hand or copy the one from the Wardrobe Template. The **Create 'Attire' JSON File** button can make more after that, but it's on the **Settings** tab, which only shows up once an attire has loaded.

# Finding wearer and field names

`Wearer` is the name of the object's class in the game's code, like `Rambro` or `MookTrooper`. A few objects share a class with other objects, so they get their own wearer names, for example `Scientist`, `MookStrong` and `SickPig`. The full list of those is in [Wearers.cs](https://github.com/Gorzontrok/Mods-Broforce/blob/main/DresserMod/Wearers.cs). To find an object's class, [look through the game's code](https://github.com/alexneargarder/BroforceMods/wiki/Viewing-Broforce's-Code).

The keys in `Clothes` are fields on the wearer's class or one of its base classes that hold a `SpriteSM`, a `Material`, a texture, or an object with a renderer. For bros this includes `sprite` and `gunSprite`, which are both declared on `TestVanDammeAnim`, which every bro inherits from. `sprite` is protected, but DresserMod reads private and protected fields too.

Other fields go in `Stats`, like `speed`.

For the images, start from the vanilla texture, which you can [extract from the game](https://github.com/alexneargarder/BroforceMods/wiki/Extracting-Sprites-and-Sounds), and paint over it. DresserMod only swaps the texture, and the game still cuts each frame from the same pixel position as before, so you'll need to keep the same layout as the vanilla sheet.

# Testing

A wardrobe project doesn't have a build step. To test it, copy the project folder with the `.fa.json` and its images into `UMM\DM_Wardrobes`, then start the game. If the game is already running you can press **Reload Mod** instead, but if you've edited an image DresserMod has already loaded, restart the game to see the change.

# Packaging

To package a wardrobe for Thunderstore, run:

```bash
bt package
```

If you didn't set up Thunderstore metadata when you ran `bt create`, run `bt init-thunderstore` first. The options for both are on the `bt` page, under [bt init-thunderstore](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#bt-init-thunderstore) and [bt package](https://github.com/alexneargarder/BroforceMods/wiki/Using-the-broforce-tools-Script#bt-package).

The zip contains the wardrobe folder at `UMM/DM_Wardrobes/<project name>/`. Its manifest lists UMM and DresserMod as dependencies, so when someone installs your wardrobe, r2modman installs DresserMod for them, and RocketLib along with it.

`bt package` stops with an error if a `.fa.json` file's `Wearer` is empty (it doesn't check `.ac.json` files), and warns you if `placeholder.png` is still the template's image.

To upload the zip and release updates, follow [Releasing on Thunderstore](https://github.com/alexneargarder/BroforceMods/wiki/Releasing-on-Thunderstore).
