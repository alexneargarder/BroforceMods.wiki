> This page describes RocketLib 2.4.4, which isn't released yet.

`Notification.Show` in `RocketLib.UI` puts a notification on screen. It closes itself after a few seconds. It works in menus and in levels, and it keeps showing and counting down while the game is paused. The countdown stops while the mouse is over any notification and while the game window isn't focused.

Your project needs a [reference to RocketLib](RocketLib) to use it.

# Showing a notification

The full signature is `Show(string message, NotificationSeverity severity = NotificationSeverity.Info, float duration = 5f, string source = null, Action onClick = null)`.

- `severity` is `Info` (blue bar), `Warning` (yellow) or `Error` (red).
- `duration` is the number of seconds before it closes on its own, with a minimum of 0.5.
- `source` is a short label in the notification's header, such as your mod's name.
- `message` supports rich text such as `<color>`, `<b>` and `<i>`. Anything past four lines gets cut off with `…`, and the whole message shows while the mouse is over it, up to half the screen's height.

You can call it from anywhere on Unity's main thread, like your mod's `Load`, `Update`, `OnGUI` or a Harmony patch.

```csharp
Notification.Show("Loaded 12 custom levels");
Notification.Show("Couldn't read Levels.json, using the default levels", NotificationSeverity.Warning, 8f, "My Mod");
```

# Click actions

If you pass `onClick`, clicking the notification runs it and closes the notification. The `×` button closes it without running it. A clickable notification shows an arrow, and "Click to view" while the mouse is over it.

If `onClick` throws an exception, RocketLib catches it and logs it.

This one opens Unity Mod Manager's window when it's clicked. It needs the `UnityModManagerNet` namespace:

```csharp
Notification.Show("Couldn't load the timer font. Click to open Unity Mod Manager.", NotificationSeverity.Error, 10f, "My Mod",
    () => UnityModManager.UI.Instance.ToggleWindow(true));
```

# Several at once

At most `Notification.MaxVisible` notifications are on screen at a time, 5 by default, and the rest wait and slide in as the others close.

If you call it with the same message, severity and source as one that's already showing or waiting, it doesn't add another one. The existing one gets a count (`×2`, `×3`) and its timer is extended to at least the latest call's duration.

# Position

`Notification.Position` can be `TopLeft`, `TopRight` (the default), `TopCenter`, `BottomLeft`, `BottomRight` or `BottomCenter`.

```csharp
Notification.Position = NotificationPosition.BottomLeft;
```

`Position`, `MaxVisible` and `DeferUntilReady` are static and shared by every mod. If you change one, it changes for every mod's notifications.

# Notifications during startup

`Notification.DeferUntilReady` is true by default. While it's true, calls made before the main menu has loaded, like from your mod's `Load`, are held. They show once the main menu is up and the game's font has loaded.

Setting it to false shows the held notifications from every mod right away.
