> Parts of this page describe BroMaker 2.7.0, which isn't released yet.

Broforce mods, bros and wardrobes are published in the [Broforce community](https://thunderstore.io/c/broforce/) on Thunderstore, and players install them with r2modman. You'll need a Thunderstore account and a [team](https://thunderstore.io/teams/) to upload anything.

Every package belongs to a team. The team name is the namespace in your package's dependency string (`TeamName-PackageName-Version`), and it can't be changed later.

# Package format

Packages have to follow Thunderstore's [package format](https://wiki.thunderstore.io/mods/creating-a-package), which is a zip with `manifest.json`, `README.md` and `icon.png` at its root, plus an optional `CHANGELOG.md`.

These are the `manifest.json` fields:

- `name` can only have letters, digits and `_`, up to 128 characters. If you change it later, Thunderstore treats it as a new package.
- `version_number` is in the form `Major.Minor.Patch`.
- `description` can be up to 250 characters.
- `website_url` is an empty string or an `http`, `https`, `mailto` or `ipfs` URL.
- `dependencies` is a list of `Namespace-Name-Version` strings.

For example, this is Utility Mod's `manifest.json`:

```json
{
  "name": "Utility_Mod",
  "version_number": "2.4.1",
  "website_url": "https://github.com/alexneargarder/BroforceMods",
  "description": "This mod adds a few quality of life features.",
  "dependencies": [
    "UMM-UMM-1.1.0",
    "RocketLib-RocketLib-2.4.3"
  ],
  "author": "AlexN"
}
```

You can check a manifest with the [Manifest Validator](https://thunderstore.io/tools/manifest-v1-validator/) before uploading.

## Icon

Your `icon.png` has to be a PNG that's exactly 256x256, otherwise Thunderstore will refuse the upload.

A transparent background is fine, but the edges need to stay readable on any background color, since mod managers show icons on their own themes.

## README

Images need a full `https://` URL to a publicly hosted file. A relative path like `images/screenshot.png`, an image inside the zip or a `data:` URI image will show up broken. For an image from your GitHub repo, use its raw file URL:

```
https://raw.githubusercontent.com/<user>/<repo>/<branch>/<path>
```

Make sure you push the image before uploading, otherwise the page will show a broken image until it's pushed.

Videos, iframe embeds like YouTube players, and audio players don't work. Thunderstore only keeps the HTML tags in its [allowed list](https://github.com/thunderstore-io/Thunderstore/blob/master/django/thunderstore/markdown/allowed_tags.py): the usual heading, text, link, image, list and table tags, plus a few others like `<div>`, `<span>`, `<details>` and `<kbd>`. Any other tag, such as `<video>`, `<iframe>` or `<center>`, shows up on the page as literal text. The `class`, `style` and `id` attributes also get removed.

For a gameplay video, you can put the video's thumbnail in as an image and link it to the video:

```markdown
[![Gameplay video](<thumbnail image URL>)](<video URL>)
```

Headings don't get anchors, so a link to a heading inside the README, like `[Features](#features)`, doesn't go anywhere.

To check it before you upload, paste your README into Thunderstore's [Markdown Preview tool](https://thunderstore.io/tools/markdown-preview/).

# Creating the package with bt

`bt init-thunderstore` creates `manifest.json`, `README.md`, a placeholder `icon.png`, and a `Changelog.md` if the project doesn't have one yet. These go in the project's folder inside the repo's `Releases` folder. If you set up Thunderstore metadata when you ran `bt create`, these files already exist.

The manifest starts at version `1.0.0` with `UMM-UMM` as a dependency. RocketLib or BroMaker get added too if the project's `.csproj` references them, DresserMod for a wardrobe, and BroMaker for a JSON bro, which has no `.csproj`. Each one is set to the latest version on Thunderstore. `bt init-thunderstore` leaves out a library that counts as optional, as [bt package](Using-the-broforce-tools-Script#bt-package) describes.

Use your Thunderstore team name as the namespace you give `bt`. It goes in the manifest's `author` field and in the zip's file name. On Thunderstore, the namespace comes from the team you upload under.

Before packaging, go over the files `bt` created:

- Edit `README.md`. It becomes your package's page, and its "Current Features" section only has a placeholder line in it. [README](#readme) covers how Thunderstore renders it.
- Replace `icon.png` with [your own icon](#icon).
- Check the description and dependencies in `manifest.json`.

Then `bt package` creates `<Namespace>-<Name>-<Version>.zip` in that same folder. The zip has `manifest.json`, `README.md`, `icon.png`, your changelog as `CHANGELOG.md`, and your files in the folder r2modman installs that type of package into:

- a mod in `UMM/Mods/<folder>/`
- a bro in `UMM/BroMaker_Storage/<folder>/`
- a JSON bro, the project type `bt create -t json-bro` makes, in `UMM/BroMaker_Storage/<folder>/` too
- a [DresserMod wardrobe](Reskinning-with-DresserMod) in `UMM/DM_Wardrobes/<folder>/`

`bt package` checks your files before it writes the zip and stops on a failure, and it only warns about leftovers like placeholder text or images.

`bt package "<name>" --check` runs the checks without writing anything. The [bt package](Using-the-broforce-tools-Script#bt-package) section of the `bt` page lists its options and the main checks.

# Dependencies

Each package's page on Thunderstore shows its dependency string, like `RocketLib-RocketLib-2.4.3`, at the top of the Details sidebar, with a Copy button next to it. That's the string that goes in `dependencies`.

A dependency has to name a package version that's already on Thunderstore, otherwise Thunderstore rejects the upload with "No matching package found for reference". So if your mod depends on your own library, publish the library first.

When a player installs your mod in r2modman, r2modman installs the latest version of each dependency, whatever version your manifest names. It also skips any dependency that's already in the profile, even if it's an older version. So the version in your manifest won't make a player update a library they already have.

To require a minimum version of a library, put that version in the library's entry in `Requirements` in your `Info.json`, using the format shown on [Unity Mod Manager Reference](Unity-Mod-Manager-Reference). If a player has an older copy installed, UMM doesn't load your mod. For example, with RocketLib 2.4.3 as the requirement, UMM writes this to its log:

```
Required mod 'RocketLib' must be version '2.4.3' or higher.
```

BroMaker 2.7.0 and later don't check `BroMakerVersion`, so a bro doesn't need to set it. They check the bro's DLLs instead and refuse to load it if they use something the installed BroMaker or RocketLib doesn't have. A BroMaker older than 2.7.0 refuses a bro without `BroMakerVersion`, so have the bro's package depend on BroMaker 2.7.0 or later. [Creating a Mod File](https://github.com/Broforce-Modding/Bro-Maker/wiki/Creating-a-Mod-File) on the Bro-Maker wiki has the details.

# Testing the zip

Before uploading, you can install the zip into r2modman the same way a player's r2modman would install it from Thunderstore.

Remove the copy you've been testing with first (the one your build installed, or a wardrobe folder you copied in), so the game loads the one from the zip. For a mod, UMM only loads one mod per `Id` and skips the other, with this line in its [log](Debugging-and-Logs):

```
Id 'YourModId' already uses another mod.
```

To import the zip:

1. Go to **Settings** in the left-hand menu under Other, and in the **Profile** section click **Import local mod**.
2. Click **Select file** and choose the zip. r2modman fills in the name, author, description and version from the zip's `manifest.json`.
3. Click **Import local mod**.

r2modman unpacks the zip into its cache and installs it into the active profile with the same install folders as a Thunderstore download, replacing any earlier install of the same package. It doesn't install dependencies, so those need to be in the profile already.

It's a good idea to test in a new r2modman profile with only your dependencies installed, since that's closer to what a player starts with.

# Uploading

Upload the zip on the [upload page](https://thunderstore.io/package/create/). The page has fields for the zip, the team, the community (Broforce) and categories.

## Categories

The Broforce categories are Mods, Bros, Libraries, Tools, Audio, Misc and Modpacks. Where the name doesn't settle it, these are the categories the packages already on Thunderstore use:

| Package | Categories |
| --- | --- |
| A bro, including a JSON bro | Bros (some also use Mods) |
| A DresserMod wardrobe | Bros and Mods |
| A gameplay or interface mod | Mods |

Any member of the package's team can change its categories later under Manage Package on the package page. Categories you pick when you upload a new version only get added to the ones it has, so you can leave them empty on an update.

## After uploading

When the upload finishes, the upload page links to your package's page, which works right away. It can take several minutes for the package to show up in the Broforce package list and in search though.

r2modman and other mod managers can take up to 35 minutes to see it, and different players can see it at different times. Thunderstore's wiki goes over this on its [page about packages that aren't visible](https://wiki.thunderstore.io/mods/mod-not-visible).

If it never shows up, see [Rejected uploads](#rejected-uploads).

Once it's up, open the package page and check the icon, README and dependencies.

## Rejected uploads

If your package hasn't shown up after the wait [After uploading](#after-uploading) gives, it may have been rejected. Thunderstore automatically moderates uploads and sometimes rejects packages that are fine. So far this has happened to the big library mods, RocketLib and BroMaker, while most custom bros have gone through fine. New versions of a rejected package can get rejected again too.

If your package was rejected, it won't show up in the Broforce package list or r2modman, and only your team and Thunderstore's moderators can open its page. On that page you'll see "Package rejected" and a reason, which is often just `Invalid submission`.

To get it approved, join [Thunderstore's Discord](https://discord.thunderstore.io/) and post in the `rejected-uploads` forum with a link to your package, asking for a review. A moderator will check it manually and approve it. You don't need to upload it again, the same version shows up once it's approved.

Also check what's in your zip against [Thunderstore's rules](https://wiki.thunderstore.io/moderation/global-rules). A package can't include the game's own files, like `Assembly-CSharp.dll`, and Thunderstore's page on [mods that aren't visible](https://wiki.thunderstore.io/mods/mod-not-visible) says packages often get rejected for accidentally including another mod's files.

# Updating a release

A version can't be replaced, so every upload needs a new version number. Thunderstore and r2modman show the highest version as the latest.

Keep the same team and `name` when [updating a package](https://wiki.thunderstore.io/mods/updating-a-package), otherwise Thunderstore creates a separate one. The README and CHANGELOG can be edited on the package page without uploading a new version.

## Changelog and version number

Add your changes under a new heading at the top of the project's `Changelog.md`, like this:

```markdown
## v1.0.1 (unreleased)
```

`bt package` uses the highest version among `Changelog.md`, `manifest.json` and the project's `Info.json` (or a bro's or ability's `.mod.json`). It writes that version into `manifest.json` and `Info.json` (or `.mod.json`) and removes `(unreleased)` from the changelog. The previous zip gets moved into a `Previous Versions` folder.

## Dependency updates

When a RocketLib or BroMaker update breaks your mod, update the library in your r2modman profile, [rebuild against it](The-Build-System#rocketlibpath-and-bromakerlibpath), fix what broke, and test. For UMM, the build compiles against the `UnityModManager.dll` in [LibPath](The-Build-System#libpath), so after a UMM update you'd replace that copy.

`bt package` asks whether you want to raise outdated dependency strings to the latest versions on Thunderstore. It also raises a dependency to the version your DLL was built against, as the [bt package](Using-the-broforce-tools-Script#bt-package) section describes.

Since r2modman leaves a player's installed library as it is, raise the minimum in `Requirements` too when your update needs the newer library, and say in the changelog that players need to update it.
