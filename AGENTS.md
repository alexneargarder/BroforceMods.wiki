# BroforceMods wiki

This repo is the [BroforceMods wiki](https://github.com/alexneargarder/BroforceMods/wiki). Every `.md` file in the repo, in any folder, is a page: its file name without `.md` is the URL and, with `-` shown as spaces, the title, so a new page's file name joins its words with `-`. This file is not a reader page: never link it from Home or `_Sidebar`.

The wiki covers Broforce modding in general. What a reader needs BroMakerLib for, making custom bros, is on the [Bro-Maker wiki](https://github.com/Broforce-Modding/Bro-Maker/wiki). Where a topic here works differently for a custom bro, give the difference in a few lines and link the Bro-Maker wiki page that covers the rest.

## Writing

- Write for a programmer new to Broforce modding: explain the game, Unity Mod Manager (UMM), r2modman and the tools, not C#.
- A page holds only what a modder needs to set up, write, build, debug and release their own mod or bro. Leave out how a tool, library or the build works inside where the modder needs only what it does, precedence orders and edge cases a modder following the page doesn't meet, workflows for contributing to the tools and libraries or for AI agents, and exhaustive lists of conditions where one sentence of the behavior serves the modder.
- Address the reader as "you", in plain sentences with contractions. First person is the wiki author speaking: a recommendation ("I'd leave it out unless you need it") or the author's own mods and repos.
- Describe what the code does now. A page that documents a version of a mod or library that isn't released yet opens with one notice line, followed by a blank line: `> This page describes <name> <version>, which isn't released yet.`, or `> Parts of this page describe <name> <version>, which isn't released yet.` on a page mostly about the game or tools. With two versions it's `> This page describes <name> <version> and <version>, which aren't released yet.` Remove the line in the change that goes out with that release. No other change history, no "new in" or "as of" labels.
- Write a caveat as a plain sentence, not a bold imperative.
- Cite only public sources, never private notes, benchmarks or tracking. State a number as a fact or leave it out.
- No superlatives ("easiest", "best", "fastest") without a comparison behind them, and no completeness words ("complete", "every", "all", "full list") unless the page is the exhaustive source.
- Files, folders, tools and builds don't act: not "lives", "sits", "hooks into", "wires up", "bakes in", "spins up", "hands off". Use "is located at", "is installed in", "configures", "creates", "includes", "copies", "runs".
- Use the direct technical word over a colorful one, and never call a page or section a "tour", "deep dive", "walk-through", "rundown" or "breakdown". Delete connecting phrases that carry nothing ("regardless of which path you take", "here's the deal").
- Not "ships"/"ships with" (use "includes", "provides", "contains"), "adopt" for using a tool or file (use "use", "set up"), or "tune"/"tuning" for setting fields (use "set", "configure", "override").
- A list or example claims to be complete only when its wording says so ("only", "all", "every"). A list without such a word isn't missing entries: don't add entries to complete it.
- Drop an example that doesn't fit its statement. Don't keep it with the exception explained.
- Where a page says what you can't do, also say how to get around it, if there is a way.
- No em dashes, en dashes or ` -- `. No semicolons outside code. Straight quotes and apostrophes only.
- Never use these words, in any form: delve, tapestry, testament, interplay, intricate, pivotal, foster, garner, underscore, showcase, leverage, utilize, robust, comprehensive, seamless, streamline, meticulous, multifaceted, nuanced, myriad, plethora, holistic, empower, harness, elevate, synergy, paradigm, boasts, renowned, groundbreaking, load-bearing, furthermore, moreover, additionally, notably, subproject. Nor these phrases: "not just", "not only", "not merely", "it's worth noting", "needless to say", "in summary", "in conclusion", "let me know if", "I hope this helps". No marketing adjectives.

## Formatting and page structure

- A page's top-level sections are `#` headings, with `##` and below inside them.
- Fence C# as `csharp` and JSON as `json`.
- `Using-the-broforce-tools-Script` (the `bt` page) and `The-Build-System` start with a one-line intro, then an `# Overview` that summarizes the page in a few lines and links the sections holding the details. Keep the details in those sections.
- On the `bt` page, a command with its own section has a `## bt <command>` heading, which other pages link as `#bt-<command>`. The section starts with a `bash` block of example command lines, then says what the command does, with its options as bullets in the form `` * `-t, --type`: what it does ``.

## Navigation

- Home's `# Table of Contents` groups the entries under `##` section headings, in the order a modder needs the pages in. `_Sidebar` lists the same sections and entries, in the same order and with the same link text. After its Home entry, each section is a `* ### [Section name](Home#anchor)` entry linking Home's matching `##` section, and the section's pages are `* ### [text](link)` entries nested one level under it. A page's sub-pages, such as RocketLib's pages, are nested one level under that page's entry. Home may put a one-line description under an entry as a nested bullet, `_Sidebar` never.
- Every page other than Home, `_Sidebar`, `_Footer`, the squash-merge message template and this file is linked from both Home and `_Sidebar`. A new page goes into both at the same position, in the section where a modder needs it. A new section adds its `##` heading to Home and its linked entry to `_Sidebar`, at the same position in both.
- Navigation text may differ from the filename. To rename a page for readers, change its link text in Home and `_Sidebar`, never its filename: other repos' docs and posts outside GitHub link the filename, and nothing here updates them.
- Deleting a page removes its entries from Home and `_Sidebar` and every link to it from the other pages and from the Bro-Maker wiki (search both for its filename).
- Keep Home's first line, which sends custom-bro makers to the Bro-Maker wiki. `_Footer` holds only the Discord help line and the Bro-Maker wiki link.
- Each fact has one home, a section of one page on this wiki or the Bro-Maker wiki. Other pages link that section instead of restating the fact. Navigation (Home, `_Sidebar`, `_Footer`) may repeat.

## Links

- Link this wiki's pages and sections with a relative markdown link, the page's filename without `.md` and then the anchor if there is one: `[LocalBroforcePath.props](The-Build-System#localbroforcepathprops)`. Spell the filename exactly, case and apostrophe included, and leave `.md` off, since a link that has it opens the page's raw markdown instead of the page. A section of the same page is `[text](#anchor)`. Never link this wiki's own pages by full URL or with `[[Page Name]]`.
- A heading's anchor is its text lowercased, with every character other than letters, digits, spaces, `-` and `_` dropped (backticks and dots included) and each space turned into `-`. A repeated heading gets `-1`, `-2` and so on. Rewording a heading changes its anchor: search the pages for the old `#anchor` and fix each link.
- Link Bro-Maker wiki pages by full URL, like [Creating a Bro Via a JSON File](https://github.com/Broforce-Modding/Bro-Maker/wiki/Creating-a-Bro-Via-a-JSON-File).

## Images

- The repo holds no image files. Images are PNGs in Bro-Maker's [`images/wiki/`](https://github.com/Broforce-Modding/Bro-Maker/tree/main/images/wiki) folder, embedded by their URL on its `main` branch: `![The inspector showing the Rambro component](https://raw.githubusercontent.com/Broforce-Modding/Bro-Maker/main/images/wiki/rue-component-inspector.png)`.
- A new image goes into that folder on Bro-Maker's `main` first, and the page shows a broken image until it's there. Name it in lowercase with `-` between words, starting with the program it shows, like the files already there.

## Checking claims

Check every fact against one of these sources before writing it, and leave out a fact none of them settles. Pages describe each repo's default branch and the current Thunderstore releases.

- `bt` commands, options and messages, and what a build does: [Broforce-Templates](https://github.com/Broforce-Modding/Broforce-Templates). Check each `bt` command line a page shows against `bt <command> --help`.
- UMM's loading, `Info.json` fields, `ModEntry`, callbacks, settings and log lines: the source of [the fork Broforce uses](https://github.com/Broforce-Modding/unity-mod-manager). Upstream UMM's docs settle nothing alone: confirm in the fork.
- r2modman's profiles, folder layout, installs and enabling or disabling mods: [r2modmanPlus](https://github.com/ebkr/r2modmanPlus).
- Harmony: its source and [`docs`](https://github.com/pardeike/Harmony/tree/v2.3.6.0/docs) at tag `v2.3.6.0`, the version in the UMM package's `UMM/Core/0Harmony.dll`. The docs site isn't pinned to that version: check what it says against the tag.
- The game's classes, methods, fields and the default values of fields Unity doesn't serialize: the game's `Assembly-CSharp.dll`, decompiled with dnSpyEx or ILSpy. Take a serialized field's starting value from the assignment to it that `Awake` or `Start` makes in normal play, its base classes' included, when there is one, else from the prefab in Runtime Unity Editor's inspector (the object browser lists loaded prefabs under its `Inactive` scene filter), never from the field's initializer or from an object in the scene. The [Broforce-Docs wiki](https://github.com/Broforce-Modding/Broforce-Docs/wiki) is generated and can be wrong: use it to find a class or member, then confirm in the decompiled code.
- RocketLib and BroMakerLib: [RocketLib](https://github.com/Broforce-Modding/RocketLib) and [Bro-Maker](https://github.com/Broforce-Modding/Bro-Maker) `main`.
- Runtime Unity Editor: [its source](https://github.com/ManlyMarco/RuntimeUnityEditor) and a run with its Thunderstore package. DresserMod: its source in [Mods-Broforce](https://github.com/Gorzontrok/Mods-Broforce). Extracting assets: [AssetStudioMod](https://github.com/aelurum/AssetStudioMod) and a run.
- Package names, versions, dependencies and what a package installs where: Thunderstore's [package API](https://thunderstore.io/c/broforce/api/v1/package/) and the released zips.
- What Thunderstore accepts in an upload, and how and when its site shows a package: Thunderstore's [backend](https://github.com/thunderstore-io/Thunderstore) and [frontend](https://github.com/thunderstore-io/thunderstore-ui) source, the live [thunderstore.io](https://thunderstore.io/), and [its wiki](https://wiki.thunderstore.io/).
- What the game, UMM or a tool prints or shows, and anything that depends on the running game: a run, with the mods installed from Thunderstore through r2modman. Quote log lines and UI text exactly as the run shows them.
- Compile each C# snippet you write or change in a .NET Framework 3.5 project like the one `bt create -t mod` makes, referencing BroforceMods' [`libs`](https://github.com/alexneargarder/BroforceMods/tree/master/libs) and, where it uses them, RocketLib and BroMakerLib. A fragment may be wrapped in the class or method it belongs in. Each JSON example parses as strict JSON.
- Open every link, and match every `#anchor` to a heading on its target page.
