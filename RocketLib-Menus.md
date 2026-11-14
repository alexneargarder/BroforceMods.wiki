> This page describes RocketLib 2.4.4, which isn't released yet.

RocketLib can add entries to Broforce's main menu, pause menu and two options menus. An entry either runs your code or opens a menu you wrote. This page covers adding entries and building list menus. Menus with grids, images or pages are on the [RocketLib FlexMenu Layouts](RocketLib-FlexMenu-Layouts) page.

You need [RocketLib](RocketLib) referenced by your project and listed as a requirement of your mod. The classes on this page are in the `RocketLib.Menus.Core` and `RocketLib.Menus.Vanilla` namespaces.

# RocketLib menus or the Unity Mod Manager window
Unity Mod Manager's own window shows a settings panel for your mod. You draw the panel with Unity's IMGUI, and players use it with the mouse. For settings, debug switches and other things mostly you or your testers will touch, that window is less work, and the [RocketLib Mod Settings](RocketLib-Mod-Settings) page covers saving settings and laying out the window.

RocketLib's menus are for features that belong in the game itself, like an entry that starts your game mode, a browser like BroMaker's CUSTOM BROS menu, or options a player should be able to change from the pause menu with a controller.

# Adding an entry that runs code
`MenuRegistry.RegisterAction` adds an entry that calls your code when it's selected. Register it in your mod's `Load` method:
```csharp
static bool Load(UnityModManager.ModEntry modEntry)
{
    mod = modEntry;
    settings = Settings.Load<Settings>(modEntry);

    MenuRegistry.RegisterAction(
        displayText: "TOGGLE TIMER",
        onSelect: menu => settings.showTimer = !settings.showTimer,
        targetMenu: TargetMenu.PauseMenu,
        position: PositionMode.Before,
        positionReference: "RETURN TO MENU");

    return true;
}
```

`onSelect` gets the game menu the entry was selected in. Everything after it has a default, so this adds an entry to the main menu, after OPTIONS, that only shows up while the mod's `debugMode` setting is on:
```csharp
MenuRegistry.RegisterAction(
    displayText: "DEBUG LEVEL",
    onSelect: menu => mod.Logger.Log("Opened from " + menu.name),
    isVisible: menu => settings.debugMode);
```

| Parameter | Type | Default | Purpose |
|---|---|---|---|
| `displayText` | `string` | required | The entry's text |
| `onSelect` | `Action<Menu>` | required | Runs when the entry is selected |
| `targetMenu` | `TargetMenu` | `MainMenu` | The menu the entry is added to |
| `position` | `PositionMode` | `Auto` | Where in that menu it goes |
| `positionReference` | `string` | `null` | The item `Before` and `After` are relative to |
| `priority` | `int` | `100` | Order among entries added to the same menu |
| `isVisible` | `Func<Menu, bool>` | `null` | Return `false` to leave the entry out |

`isVisible` is called when the menu builds its list of items, and in the main menu and the pause menu again each time the menu opens or the player comes back to it from another menu. When two visible entries have the same text, only the one registered first is added, and an entry whose text is the name of one of the game menu's own items isn't added. Both comparisons ignore case. `priority` only orders the entries that are left. The lowest number is shown first, except for entries placed right after an item, with `After` or with `Auto` in the main menu, where the highest is. In the game's own menus the text is shown the way you pass it, so write it in upper case to match the game's items.

# Target menus and positions
| `TargetMenu` | Menu | Item names for `positionReference` |
|---|---|---|
| `MainMenu` | The main menu | `START`, `OPTIONS`, `JOIN ONLINE ^`, `LEVEL EDITOR`, `CUSTOM CAMPAIGN ^`, `Versus`, `EXIT GAME` |
| `PauseMenu` | The pause menu in a level | `RESUME GAME`, `OPTIONS`, `DROP OUT`, `KICK PLAYER`, `INVITE FRIEND`, `RESTART LEVEL`, `RETURN TO MAP`, `RETURN TO MENU` |
| `OptionsMenu` | Options, opened from the main menu | `AUDIO OPTIONS`, `CAMERA SHAKE`, `BACK` and the rest of its items |
| `InGameOptionsMenu` | Options, opened from the pause menu | `AUDIO OPTIONS`, `CAMERA SHAKE`, `ALWAYS SHOW PLAYER BUBBLES`, `RUMBLE`, `DAISY WHEEL`, `BACK` |
| `ModOptions` | RocketLib's MOD OPTIONS menu | None, see [Mod options](#mod-options) |

`positionReference` is compared with the item's internal name, ignoring case. It isn't always the English text the game shows, so use the names in the table.

| `PositionMode` | Where the entry goes |
|---|---|
| `Auto` | Right after OPTIONS in the main menu, at the end of the other menus |
| `Before` | Before the item named by `positionReference`, or at the end if there's no such item |
| `After` | After the item named by `positionReference`, or at the end if there's no such item |
| `End` | At the end |

# Opening your own menu
`MenuRegistry.RegisterMenu<T>()` takes the same parameters as `RegisterAction` minus `onSelect`, and opens a menu of type `T` when the entry is selected. `T` is a subclass of either `BaseCustomMenu` (below) or `FlexMenu` (see [RocketLib FlexMenu Layouts](RocketLib-FlexMenu-Layouts)). A FlexMenu opens from the main menu or from another FlexMenu, and a `BaseCustomMenu` opens from whichever menu holds its entry, the pause menu included.

If you want to open a FlexMenu yourself, for example to give it data before it shows, register an action that calls `FlexMenu.Show` with the game menu as `parentGame`:
```csharp
MenuRegistry.RegisterAction(
    displayText: "MY GAME MODE",
    onSelect: menu => FlexMenu.Show<ModeSelectMenu>(parentGame: menu),
    targetMenu: TargetMenu.MainMenu,
    position: PositionMode.After,
    positionReference: "START");
```

# BaseCustomMenu
`BaseCustomMenu` is a vertical list of items that looks and behaves like the game's own menus. Subclass it, override `MenuTitle` and add the items in `SetupMenuItems()`:
```csharp
public class CheatsMenu : BaseCustomMenu
{
    public override string MenuTitle => "CHEATS";

    protected override void SetupMenuItems()
    {
        AddMenuItem(LivesText(), "InfiniteLives", isToggle: true);
        AddMenuItem("BACK", "OnMenuClosed");
    }

    private void ToggleInfiniteLives()
    {
        Main.settings.infiniteLives = !Main.settings.infiniteLives;
        items[0].text = LivesText();
    }

    private string LivesText()
    {
        return Main.settings.infiniteLives ? "INFINITE LIVES: ON" : "INFINITE LIVES: OFF";
    }
}
```

Then register it:
```csharp
MenuRegistry.RegisterMenu<CheatsMenu>(
    displayText: "CHEATS",
    targetMenu: TargetMenu.PauseMenu,
    position: PositionMode.After,
    positionReference: "OPTIONS");
```

`AddMenuItem(displayText, methodName, isToggle)` adds an item that calls the method named `methodName` on your menu when it's selected. The method can be private and takes no parameters. With `isToggle: true` the item calls `Toggle` plus the name you gave, `ToggleInfiniteLives` here, and pressing left or right on the item calls it as well.

To change an item's text once the menu is built, set `items[index].text` like `ToggleInfiniteLives` does. `items` holds the game's item objects in the order you added them.

`OnMenuClosed()` closes the menu and reactivates the one it was opened from. Escape and the controller's cancel button run it too, so if you override `OnMenuClosed()` to do something when the menu closes, it runs whether the player selected BACK or pressed Escape. A menu with a heading above its items is a [FlexMenu](RocketLib-FlexMenu-Layouts) with a `TextElement` at the top, like RocketLib's `BasicFlexMenuExample`.

# Mod options
Register with `TargetMenu.ModOptions` to put your entry in RocketLib's MOD OPTIONS menu:
```csharp
MenuRegistry.RegisterMenu<CheatsMenu>("My Mod", TargetMenu.ModOptions);
```

RocketLib adds MOD OPTIONS after OPTIONS in the main menu and the pause menu when at least one entry registered for it passes its `isVisible` there. `isVisible` is passed the main menu or pause menu that MOD OPTIONS is opened from, so an entry can show in one and not the other. The MOD OPTIONS menu lists the entries in upper case, sorted by `priority`, lowest first, and then by text, followed by BACK. Which entries are listed follows the rule in [Adding an entry that runs code](#adding-an-entry-that-runs-code).

# SimpleSubmenu
`SimpleSubmenu.Create(parent, name, items)` opens a list menu over the game menu `parent` straight away, without a class of your own, and returns it. `items` is a `Dictionary<string, Action>` of item text and the action each item runs. A BACK item is added unless one of your keys is `Back` or `Return` (ignoring case), and one of those keys with a `null` action closes the menu.

It's meant to be called from a `RegisterAction` `onSelect`, like `onSelect: menu => SimpleSubmenu.Create(menu, "MY MENU", items)`.

# MenuItemBuilder
`MenuItemBuilder` builds a `MenuBarItem`, the game's item type, when you want to set an item's color or size yourself. Put the items in `masterItems` in `SetupMenuItems()`. `AddMenuItem` adds to the same array:
```csharp
protected override void SetupMenuItems()
{
    masterItems = new MenuBarItem[]
    {
        new MenuItemBuilder()
            .WithText("DELETE SAVED STATS")
            .WithMethodName("DeleteStats")
            .WithColor(Color.yellow)
            .Build()
    };
    AddMenuItem("BACK", "OnMenuClosed");
}

private void DeleteStats()
{
    // ...
}
```

| Method | Purpose |
|---|---|
| `WithText(string)` | The item's text |
| `WithMethodName(string)` | The method on your menu the item calls |
| `WithSize(float)` | The text size. In a `BaseCustomMenu`, an item without it gets the size of the menu it was opened from |
| `WithColor(Color)` | The text color (default white) |
| `WithAction(Action)` | The action the item runs when it's selected |
| `WithToggle(Action<bool>, Func<bool>)` | A toggle action and a state getter |
| `Build()` | Builds and returns the `MenuBarItem` |

A `WithToggle` item runs when the player selects it or presses left or right on it, and your action gets the opposite of what the state getter returns.

# Example menus
RocketLib includes example menus. Turn on **RocketLib Debugging** in RocketLib's settings in the UMM window and they're added to the main menu after START, plus a TEST MOD OPTIONS entry under MOD OPTIONS. Their source is in the [`RocketLib/Menus/Tests`](https://github.com/Gorzontrok/RocketLib/tree/main/RocketLib/Menus/Tests) folder of the RocketLib repo.
