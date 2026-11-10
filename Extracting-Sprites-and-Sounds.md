Most of Broforce's sprite sheets and sound clips, the bros' and enemies' sheets included, are stored in Unity asset bundles in the game's `StreamingAssets` folder. You can export them with [AssetStudioMod](https://github.com/aelurum/AssetStudioMod), which has a GUI for Windows and a command line version that runs on Linux. Textures come out as PNG files and sounds as WAV files. A few hundred more textures and clips are in other files in the game's data folder, like `resources.assets`, but the steps on this page only load `StreamingAssets`. To include them, load the data folder itself, since AssetStudioMod reads every folder inside the one you load.

# Where the Files Are

`StreamingAssets` is inside the game's data folder, which is `Broforce_beta_Data` in the Windows version and `Broforce_Data` in the native Linux version. To open the game folder, right-click Broforce in Steam and choose **Manage > Browse local files**. With Steam's default install location on Windows, the full path is:

```text
C:\Program Files (x86)\Steam\steamapps\common\Broforce\Broforce_beta_Data\StreamingAssets
```

Most of what you'll want is in two bundles:

* `sharedtextures.assetbundle` has 1,663 textures, including the bros' sheets under `assets/world/heroes/` and the enemies' sheets under `assets/world/enemies/`.
* `sharedsounds.assetbundle` has 2,696 sound clips, sorted into folders like `assets/sounds/guns/`.

The other bundles hold the assets of particular scenes, like the portraits from the bro intro cutscenes in `scenesshared.assetbundle`, and if you load the whole `StreamingAssets` folder you get all of them at once.

# Finding a Bro's Sheets

Texture names use the game's own spelling, which doesn't always match the bro's name. Rambro's main sheet is `RAMBO_anim`, for example. A texture can also have a container, which is a path from the game's Unity project, either the texture's own file or a material that uses it. Not every texture has one, but when it does it usually has the bro's name in it (`RAMBO_anim`'s is the material `assets/world/heroes/rambro rambo.mat`). So if you search names and containers together for "rambro", you get all five of the sheets a custom bro can replace:

| Sheet | Asset name | Bundle | Size |
|---|---|---|---|
| Main sprite sheet | `RAMBO_anim` | `sharedtextures.assetbundle` | 1024 x 512 |
| Gun | `RAMBRO_gun_anim` | `sharedtextures.assetbundle` | 1024 x 64 |
| Special icon | `Rambro` | `sharedtextures.assetbundle` | 16 x 16 |
| Avatar | `avatar_rambo 1` | `sharedtextures.assetbundle` | 128 x 64 |
| Intro cutscene portrait | `rambro` | `scenesshared.assetbundle` | 256 x 256 |

You'll also get `rambroface` and a 64 x 128 `rambro`, which aren't part of that set.

If a search comes up short, try another spelling or just part of the name, since one bro's textures don't always use the same spelling. Brove Heart's sheets are `BROVEHEART_anim` and `BROVEHEART_gun_anim`, but his portrait is `broHeart`. You can also export everything under `assets/world/heroes/` and look through it.

# Exporting on Windows

1. Download `AssetStudioModGUI_net10_win64.zip` from the [latest release](https://github.com/aelurum/AssetStudioMod/releases/latest). It needs the [.NET Desktop Runtime 10.0](https://dotnet.microsoft.com/download/dotnet/10.0). If you'd rather not install that, the `AssetStudioModGUI_net472_win32_64.zip` build runs on .NET Framework 4.7.2.
2. Extract the zip and run `AssetStudioModGUI.exe`.
3. Click **File > Load folder...** and pick the `StreamingAssets` folder.
4. The left pane opens on **Scene Hierarchy**, so switch to the **Asset List** tab and type the bro's name into the **Filter** box. It matches asset names and containers.
5. Click **Filter Type > Texture2D** so the list only shows textures.
6. Click an asset to see it on the **Preview** tab.
7. Select the assets you want, right-click them and choose **Export selected assets**, then pick a folder. The textures are saved as PNG files in a `Texture2D` folder inside the one you picked, and the folder opens in Explorer when the export finishes.

Sounds work the same way. In **Filter Type**, uncheck **Texture2D** and check **AudioClip** instead, since each type is a separate checkbox and the list shows every type that's checked. You can listen to a clip with the **Play** button on the **Preview** tab before exporting it as a WAV file into an `AudioClip` folder. If you want everything the list is currently showing, **Export > Filtered assets** exports all of it.

# Exporting on Linux

The command line version needs the .NET 10 runtime, which gives you the `dotnet` command. Microsoft's [install page](https://learn.microsoft.com/dotnet/core/install/linux) has the steps for the different distros.

Download `AssetStudioModCLI_net10_linux64.zip` from the [latest release](https://github.com/aelurum/AssetStudioMod/releases/latest) and extract it. The examples below assume you extracted it to `~/AssetStudioModCLI` and set `GAME_DATA` to the game's data folder, which for the native Linux version in Steam's default library is:

```bash
GAME_DATA="$HOME/.local/share/Steam/steamapps/common/Broforce/Broforce_Data"
```

To export a bro's textures, search names and containers with `--filter-by-text`:

```bash
dotnet ~/AssetStudioModCLI/AssetStudioModCLI.dll "$GAME_DATA/StreamingAssets" -t tex2d --filter-by-text rambro -o ~/broforce-export/rambro
```

Each file goes into a folder that follows its container. Rambro's main sheet ends up at `~/broforce-export/rambro/assets/world/heroes/RAMBO_anim.png`. A file with no container, like the 64 x 128 `rambro`, goes straight into the `-o` folder.

To export every texture under `assets/world/heroes/` (185 files) and look through them, use `--filter-by-container`. `world/enemies` works the same way for the enemies.

```bash
dotnet ~/AssetStudioModCLI/AssetStudioModCLI.dll "$GAME_DATA/StreamingAssets/sharedtextures.assetbundle" -t tex2d --filter-by-container world/heroes -o ~/broforce-export/heroes
```

For sounds, `--filter-by-name` exports the clips whose names contain the text. This one exports four pistol shots, `Gun_Pistol_Shot02.wav` among them:

```bash
dotnet ~/AssetStudioModCLI/AssetStudioModCLI.dll "$GAME_DATA/StreamingAssets/sharedsounds.assetbundle" -t audio --filter-by-name Gun_Pistol_Shot02 -o ~/broforce-export/sounds
```

Without `--filter-by-name` it exports all 2,696 clips, which comes to about 270 MB. The other options are in the CLI's [readme](https://github.com/aelurum/AssetStudioMod/blob/AssetStudioMod/AssetStudioCLI/ReadMe.md).

# Producing Sprite Art

You can start from an exported vanilla sheet and draw over it. If your bro is based on a vanilla bro, use that bro's sheet so every frame is already in the right spot. The Bro-Maker wiki's [Spritesheets](https://github.com/Gorzontrok/Bro-Maker/wiki/Spritesheets) page explains which frames are which.

The game draws these sheets without any smoothing, so every pixel shows up exactly as you draw it. Draw with a pencil tool and anti-aliasing off. When you're done, save the sheet as a PNG with the background left transparent like the exported one.

Any editor that can do that works. Some options:

* [Aseprite](https://www.aseprite.org/), a paid sprite editor for Windows, macOS and Linux
* [LibreSprite](https://libresprite.github.io/), a free fork of an older version of Aseprite
* [GIMP](https://www.gimp.org/), a free image editor. The Spritesheets page links the labeled Rambro sheet as a PNG and as a GIMP `.xcf` file.
* [Piskel](https://www.piskelapp.com/), a free sprite editor that runs in the browser and also has desktop versions

BroMaker loads WAV files, so you can use the exported sounds in a custom bro as they are. [Loading Custom Sprites & Custom Audio](https://github.com/Gorzontrok/Bro-Maker/wiki/Loading-Custom-Sprites-&-Custom-Audio) shows how.

[DresserMod](https://github.com/alexneargarder/BroforceMods/wiki/Reskinning-with-DresserMod) wardrobes replace the sprites of vanilla bros, enemies and other objects without any code, and you can draw those from exported sheets the same way.
