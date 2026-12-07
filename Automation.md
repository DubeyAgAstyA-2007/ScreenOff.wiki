# Automation

The **Automation** page can change the screen without a shortcut:

| Switch | When |
|---|---|
| Turn off when an app or game opens | A program in your list starts. Use **Add...** to pick its `.exe`. |
| Turn off when Remote Play starts | Steam reports a Remote Play session starting. |
| Turn on when Remote Play stops | Steam reports the session ended. |

The Remote Play switches are experimental: ScreenOff reads Steam's own log file, and a Steam update could change
its wording. A program that is already running when ScreenOff starts does not count; only its next start does.

Combine with Settings > Behavior > **Warn before turning off** (1 to 60 seconds) to get a chance to cancel when a listed app or a timer turns the screen off.

## Timers

The **Timers** section on the Automation page lets you turn the screen off or on after a set time (`hours : minutes : seconds`):

- **Turn screen off after:** click **Start** to turn the screen off once after the time you set (click **Cancel** to stop it), or turn on **Repeat** ("Repeat each time the screen is on") to turn it off again every time it has been on for that long.
  - **Repeat** has a **30-second minimum** so the screen cannot get stuck switching off and on.
  - **Repeat** stops when you wake the screen yourself (shortcut, controller, **Turn on** button, tray menu, or Steam tile). It keeps going when the screen comes back on by itself (from the on-timer or Remote Play stopping).
- **Turn screen on after:** turns the screen back on by itself after it has been off for the set time (counting from any screen off: a timer, the shortcut, the Steam tile, or Remote Play).
- **Using the time pickers:** type digits with the keyboard (Left/Right pick a box, Backspace edits), use Up/Down arrows or the mouse wheel, or click the arrows above and below each box (press and hold to keep counting).
- **After a restart:** both timer switches (**Repeat** and **Turn screen on after**) turn off again when ScreenOff or the PC restarts, while the times you set are kept.

Both timer cards have **Details** drop-downs inside the app explaining how they work.
