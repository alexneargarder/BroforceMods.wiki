> This page describes RocketLib 2.4.4, which isn't released yet.

A `FlexMenu` is a menu you lay out yourself from containers and elements, like rows of buttons, grids, pages of items, images and bro cards. RocketLib sizes and positions everything, draws the selection box and handles keyboard and controller navigation. BroMaker's CUSTOM BROS menu is a FlexMenu, and its [`CustomBrosGridMenu.cs`](https://github.com/Gorzontrok/Bro-Maker/blob/main/BroMakerLib/Menus/CustomBrosGridMenu.cs) is a bigger example than the ones on this page.

For a plain list of options, a `BaseCustomMenu` is less work. The [RocketLib Menus](RocketLib-Menus) page goes over that choice, and over adding the entry to the game's menus that players use to open your FlexMenu.

The classes on this page are in the `RocketLib.Menus.Core`, `RocketLib.Menus.Layout`, `RocketLib.Menus.Elements` and `RocketLib.Menus.Utilities` namespaces.

# A first FlexMenu
```csharp
public class ArenaMenu : FlexMenu
{
    protected override void InitializeContainer()
    {
        VerticalLayoutContainer root = new VerticalLayoutContainer("Root")
        {
            WidthMode = SizeMode.Fill,
            HeightMode = SizeMode.Fill,
            Padding = 20f,
            Spacing = 10f,
            ChildHorizontalAlignment = HorizontalAlignment.Center
        };
        rootContainer = root;

        root.AddChild(new TextElement("Title")
        {
            Text = "ARENA",
            FontSize = 10f,
            HeightMode = SizeMode.Fixed,
            Height = 60f
        });

        root.AddChild(new ActionButton("StartButton")
        {
            Text = "START",
            FontSize = 5f,
            Width = 170f,
            Height = 30f,
            OnClick = () => Main.mod.Logger.Log("Start pressed")
        });

        root.AddChild(new ActionButton("BackButton")
        {
            Text = "BACK",
            FontSize = 5f,
            Width = 85f,
            Height = 27f,
            OnClick = GoBack
        });
    }
}
```

Build the layout and assign `rootContainer` in `InitializeContainer()`, which FlexMenu calls once when it creates the menu. Navigation is set up from that root. Add the children there too.

If you don't need your own root, call `base.InitializeContainer()` and add to `rootContainer`. That gives you a `VerticalLayoutContainer` with the default padding and spacing.

The root container is the size of the screen. For a smaller area, put a container with a `Fixed` `Width` and `Height` in the root. As the only child of an `AbsoluteLayoutContainer` root it's centered on the screen. Sizes and positions are in world units, and y points up.

# RefreshLayout
FlexMenu lays out the menu each time it opens. After that, call `RefreshLayout()` on the menu whenever you add or remove elements, change a size, or change what's visible or can take focus:
```csharp
private void SetAdvancedVisible(bool show)
{
    advancedButton.IsVisibleAndPositioned = show;
    advancedButton.IsFocusable = show;
    RefreshLayout();
}
```

`RefreshLayout()` arranges the whole menu, then updates which elements navigation can move to. `UpdateLayout()` on a container arranges that container's children.

New text or a new text color shows on the next frame without a refresh.

The exception is an element sized to its text with `SizeMode.Auto`, which keeps its old size until the next `RefreshLayout()`.

# Sizes
Each element has a `WidthMode` and a `HeightMode`, which are `SizeMode` values, and `Width` and `Height` values that go with them.

| `SizeMode` | Size |
|---|---|
| `Fixed` | `Width` or `Height`, in world units |
| `Percentage` | `Width` or `Height` percent of the space inside the container's padding, from 0 to 100, or of the cell in a grid |
| `Fill` | In a vertical or horizontal container, an equal share of what's left along that direction after the padding, the spacing and the children that aren't `Fill`, and all of the space inside the padding across it. In a grid, the whole cell, and in an absolute container, all of the space inside the container's padding. |
| `Auto` | The size of the content: a `TextElement`'s text, or an `ActionButton`'s text width plus 40. Other elements use `Width` and `Height`, and grid and absolute containers treat `Auto` like `Fill`. |

`MinSize` and `MaxSize` (`Vector2`, 0 for no limit) then clamp whatever size the mode gives.

The defaults depend on the element. `ActionButton` is a fixed 200 by 40, `TextElement` fills the width and is a fixed 30 high, `BroCard` is a fixed 64 by 80, and the rest fill both ways.

`IsVisible = false` hides an element and its children but keeps its space. `IsPositioned = false` gives its space to the other children without hiding it, and `IsVisibleAndPositioned` sets both.

# Containers
Containers are elements too, so they nest. Each one has `AddChild`, `RemoveChild`, `ClearChildren` and `Children`. Vertical and horizontal containers put `Padding` around their children (default 10) and `Spacing` between them (default 5), and grid and absolute containers use `Padding` too.

| Container | Arranges children | Its settings |
|---|---|---|
| `VerticalLayoutContainer` | Top to bottom | `ChildHorizontalAlignment` (default `Left`) |
| `HorizontalLayoutContainer` | Left to right | `ChildVerticalAlignment` (default `Center`) |
| `GridLayoutContainer` | In rows, `Columns` cells wide | `Columns` (2), `Rows` (0, as many as needed), `ColumnSpacing` and `RowSpacing` (10, in place of `Spacing`), `CellHorizontalAlignment` and `CellVerticalAlignment` (`Center`) |
| `AbsoluteLayoutContainer` | At offsets you give, from the container's center | `AddChild(element, position)`, `SetChildPosition(element, position)` |
| `PaginatedGridContainer` | Pages of grids with previous and next buttons | See [Pages](#pages) |

An element's `HorizontalAlignmentOverride` or `VerticalAlignmentOverride` replaces its container's alignment for that element.

A row of buttons centered with a `SpacerElement` on each side:
```csharp
HorizontalLayoutContainer buttonRow = new HorizontalLayoutContainer("ButtonRow")
{
    WidthMode = SizeMode.Fill,
    HeightMode = SizeMode.Fixed,
    Height = 40f,
    Spacing = 10f
};
buttonRow.AddChild(new SpacerElement());
buttonRow.AddChild(new ActionButton("Save") { Text = "SAVE", FontSize = 5f, Width = 100f, Height = 30f });
buttonRow.AddChild(new ActionButton("Back") { Text = "BACK", FontSize = 5f, Width = 100f, Height = 30f, OnClick = GoBack });
buttonRow.AddChild(new SpacerElement());
root.AddChild(buttonRow);
```

A grid of six buttons in two rows of three:
```csharp
GridLayoutContainer slots = new GridLayoutContainer("SaveSlots")
{
    Columns = 3,
    WidthMode = SizeMode.Fill,
    HeightMode = SizeMode.Fixed,
    Height = 100f
};
for (int i = 1; i <= 6; i++)
{
    int slot = i;
    slots.AddChild(new ActionButton("Slot" + slot)
    {
        Text = "SLOT " + slot,
        FontSize = 4f,
        OnClick = () => Main.mod.Logger.Log("Picked slot " + slot)
    });
}
root.AddChild(slots);
```

An absolute container as the root, with the title 120 units above the center and the back button 120 below:
```csharp
protected override void InitializeContainer()
{
    AbsoluteLayoutContainer root = new AbsoluteLayoutContainer("Root");
    rootContainer = root;

    root.AddChild(new TextElement("Title") { Text = "ARENA", FontSize = 10f }, new Vector2(0f, 120f));
    root.AddChild(new ActionButton("Back") { Text = "BACK", FontSize = 5f, Width = 85f, Height = 27f, OnClick = GoBack }, new Vector2(0f, -120f));
}
```

# Elements
| Element | Shows | Main members |
|---|---|---|
| `TextElement` | Text | `Text`, `TextColor` (white), `FontSize` (20), `Font` (`BroforceFont.Hudson`) |
| `ActionButton` | Text that can be selected | `Text` (drawn in upper case), `FontSize` (3), `OnClick` |
| `ImageElement` | A `Texture2D` | `Texture`, `ScaleMode` (`ImageElement.ImageScaleMode`: `None`, `Stretch`, `Fit` or `Fill`, default `Fit`), `Tint`, and `LowerLeftPixel` with `PixelDimensions` for one frame of a sprite sheet |
| `ShapeElement` | A Unity `Sprite` | `Sprite`, `ScaleMode` (`ShapeScaleMode`, default `Fit`), `Tint` |
| `BroCard` | A bro's avatar, name and spawn indicator | `BroName`, `AvatarTexture`, `IsLocked`, `IsSpawnEnabled`, `OnClick`, `OnHover` |
| `SpacerElement` | Nothing, it only takes up space | |

`ActionButton` and `BroCard` are the elements that take focus by default. Every element has a `Name` and a `Tag` for your own data. `FindByName`, `FindByType<T>` and `FindAllByType<T>` search an element and everything under it.

An image loaded from your mod's folder with RocketLib's `ResourcesController` (in `RocketLib.Utils`):
```csharp
rootContainer.AddChild(new ImageElement("Logo")
{
    Texture = ResourcesController.GetTexture(Main.mod.Path, "logo.png"),
    ScaleMode = ImageElement.ImageScaleMode.Fit,
    HeightMode = SizeMode.Fixed,
    Height = 80f
});
```

# Fonts
`TextElement.Font` takes a `BroforceFont`, which names the fonts the game includes. An `ActionButton` draws its text in `Hudson`. When the player selects an element, its `OnActivated()` runs, so a `TextElement` subclass with `IsFocusable = true` and its own `OnActivated()` is a button in whatever font and case you give it.
```csharp
rootContainer.AddChild(new TextElement("Subtitle")
{
    Text = "Choose a challenge",
    Font = BroforceFont.AkzidenzBoldCondensed,
    FontSize = 4f,
    TextColor = Color.yellow
});
```

RocketLib's examples and BroMaker's menus use a `FontSize` of 7 to 11 for titles and 4 to 5 for buttons and smaller text.

# Navigation and focus
Pressing a direction on the keyboard or a controller moves focus to the nearest element that way, and when there's nothing in that direction, focus wraps around to the far side (`Navigation.WrapNavigation`, on by default). Cancel calls `GoBack()`.

An element other than a container can take focus when `IsFocusable` and `IsEnabled` are both true, whether it's visible or not, and every container it's in has `IsEnabled` true. Focus starts on the highest one, the leftmost if several are level. `IsVisible` sets whether an element is drawn. To take an element out of navigation, set its `IsFocusable` or `IsEnabled` to false, and for a container and everything in it, set the container's `IsEnabled` to false.

When the nearest element in a direction isn't the one you want, set the target yourself. Each override works one way, so set both ends:
```csharp
backButton.NavigateUp = lastItem;
lastItem.NavigateDown = backButton;
```

The menu's `Navigation` property moves focus from code with `FocusElement`, `FocusFirst` and `FocusLast`. An element only counts as focusable after a layout that includes it, so call these after `RefreshLayout()`. To pick where focus starts when the menu first opens, call them in your `Start()` after `base.Start()`:
```csharp
Navigation.FocusElement(backButton);
```

`FocusRestoreMode` sets where focus goes when the menu is shown again. `LastSubmenuTrigger` (the default) goes back to the element that opened a child menu, `LastFocused` to the last element that had focus, and `Default` to the first element. To pick the element yourself each time it's shown again, override `RestoreFocus()` and call `Navigation.FocusElement` in it.

# Highlight
The box around the focused element is a `GridMenuHighlight`, made by `CreateHighlight()` in `Start()`. It takes the size of the focused element, so a button set to `Fill` across a wide row gets a wide box. Its `BorderThickness` is 3, `BorderPadding` 2 and `bounceOnMove` true. To change them, override `CreateHighlight()`:
```csharp
protected override void CreateHighlight()
{
    base.CreateHighlight();
    if (highlight != null)
    {
        highlight.BorderPadding = 4f;
        highlight.bounceOnMove = false;
    }
}
```

# Opening menus and going back
`FlexMenu.Show<T>(parentFlex, parentGame, instanceId, skipTransition)` opens a FlexMenu. RocketLib keeps one menu per class and `instanceId` and reuses it while it exists.

From inside a FlexMenu, open a child menu with `parentFlex: this`. A different `instanceId` gives you a separate copy of the same menu type:
```csharp
private void OpenLoadout(string broName)
{
    LoadoutMenu loadout = Show<LoadoutMenu>(parentFlex: this, instanceId: broName);
    loadout.ShowBro(broName);
}
```

`InitializeContainer()` has already run when `Show` returns, so pass data in a method afterwards and refresh the layout there:
```csharp
public class LoadoutMenu : FlexMenu
{
    private TextElement title;

    protected override void InitializeContainer()
    {
        base.InitializeContainer();
        title = new TextElement("Title") { FontSize = 9f, HeightMode = SizeMode.Fixed, Height = 50f };
        rootContainer.AddChild(title);
        rootContainer.AddChild(new ActionButton("Back") { Text = "BACK", FontSize = 5f, Width = 85f, Height = 27f, HorizontalAlignmentOverride = HorizontalAlignment.Center, OnClick = GoBack });
    }

    public void ShowBro(string broName)
    {
        title.Text = broName.ToUpper();
        RefreshLayout();
    }
}
```

`GoBack()` returns to the parent FlexMenu if there is one, otherwise to the game menu it was opened from.

# Opening animation
With `EnableTransition` on (it's off by default), the menu zooms in from nothing after `TransitionDelay` (0.5 seconds), taking `1 / TransitionSpeed` seconds (`TransitionSpeed` is 3) along `TransitionCurve` (linear when it's `null`), then plays an impact sound and shakes. When it opens from the main menu, the main menu hides with its own animation and comes back the same way on `GoBack()`. Coming back from a child menu skips the animation.

Set them in `InitializeContainer()`:
```csharp
protected override void InitializeContainer()
{
    base.InitializeContainer();

    EnableTransition = true;
    TransitionCurve = AnimationCurve.EaseInOut(0f, 0f, 1f, 1f);

    // add elements to rootContainer here
}
```

# Pages
`PaginatedGridContainer` splits a list of elements into pages of `Columns` by `Rows` and slides between them:
```csharp
public class LevelBrowserMenu : FlexMenu
{
    private PaginatedGridContainer pages;
    private TextElement pageText;

    protected override void InitializeContainer()
    {
        base.InitializeContainer();

        pages = new PaginatedGridContainer("Levels")
        {
            Columns = 4,
            Rows = 3,
            WidthMode = SizeMode.Fill,
            HeightMode = SizeMode.Fill,
            TransitionDuration = 0.3f
        };
        pages.SetNavigationButtons(
            new ActionButton("Previous") { Text = "<", FontSize = 5f },
            new ActionButton("Next") { Text = ">", FontSize = 5f });
        pages.SetParentMenu(this);

        List<LayoutElement> items = new List<LayoutElement>();
        for (int i = 1; i <= 30; i++)
        {
            int level = i;
            items.Add(new ActionButton("Level" + level)
            {
                Text = "LEVEL " + level,
                FontSize = 4f,
                WidthMode = SizeMode.Fill,
                HeightMode = SizeMode.Fill,
                OnClick = () => Main.mod.Logger.Log("Level " + level)
            });
        }
        pages.SetItems(items);

        pageText = new TextElement("PageText")
        {
            Text = "PAGE 1 OF " + pages.TotalPages,
            FontSize = 4f,
            HeightMode = SizeMode.Fixed,
            Height = 20f
        };
        pages.OnPageChanged = page => pageText.Text = "PAGE " + (page + 1) + " OF " + pages.TotalPages;

        rootContainer.AddChild(pages);
        rootContainer.AddChild(pageText);
    }
}
```

- Set `Columns` (default 5), `Rows` (default 3), `GridPadding` and `GridSpacing` before calling `SetItems`, which builds the pages and then calls `OnPageChanged` with 0. Calling `SetItems` again replaces the pages and goes back to the first page.
- `SetNavigationButtons` puts the two buttons at the container's left and right edges, 40 by 30, and shows each one only when there's a page in its direction.
- `SetParentMenu(this)` makes each page change call the menu's `RefreshLayout()`, so navigation moves to the new page's elements.
- Focus on a page goes to the items that are an `ActionButton`, a `BroCard` or a class derived from one, and to the focusable elements inside an item that's a container.
- `NextPage()` and `PreviousPage()` slide to the next page, `GoToPage(index)` jumps without the slide, and `CurrentPage`, `TotalPages` and `OnPageChanged` (called with the new page index) track where you are. `EnableTransitions = false` turns the slide off, and `TransitionDuration` (0.5 by default) is the length of the slide in seconds.
- `GridPadding` (15) is the padding inside each page, and `GridSpacing` (10) is the gap between cells.

# Coming back after a level
Call `FlexMenu.SetReturnTarget(this)` before loading a level from your menu, and the next time the main menu starts, it opens your menu instead of showing itself. It happens once, and `FlexMenu.ClearReturnTarget()` cancels it.
```csharp
private void PlayChallengeLevel()
{
    SetReturnTarget(this);
    // load the level here
}
```

# Debugging a layout
Set `EnableDebugOutput = true` in `InitializeContainer()`, and each time a vertical or horizontal container is laid out while your menu is the active one, RocketLib logs the space it has, each child's size, and any overflow or off-screen children. Each of these starts with a `[FlexMenu Debug] Space Analysis for '<name>'` line naming the container, so give your containers names. They go to the UMM log, covered on [Debugging and Logs](Debugging-and-Logs).

RocketLib's [example menus](RocketLib-Menus#example-menus) include four FlexMenus: `BasicFlexMenuExample`, `GridLayoutExample`, `PaginatedGridExample` and `TransitionTestMenu`.
