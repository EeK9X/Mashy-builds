# Mashy guide

Press a button combo on your controller to save a clip, record, or take a Game Bar screenshot. The app also shows which mode your controller is in and has a live button tester. Mashy was called Grippy up to version 3.16.0. After that update, make taskbar pins and shortcuts again.

## First time setup

1. Put this folder somewhere permanent, e.g. Documents. Don't run it from inside the zip.
2. Double-click Mashy.exe. If Windows shows "Windows protected your PC", click More info > Run anyway (the app isn't code-signed).
3. Answer the two first-run questions (see "First run" below). If you used Mashy before, pick "Restore my settings"; otherwise "Start fresh".
4. For "save the last 30 seconds", turn on Settings > Gaming > Captures > Record what happened.

## Updating

Updates tab > "Check for updates". If a newer version exists, press "Update now": Mashy downloads it, checks that the download is complete and unchanged (SHA-256), swaps in the new Mashy.exe, restarts and keeps your settings (a copy is saved as Data\settings.pre-update.ini). If anything goes wrong, the old Mashy.exe stays. Nothing is checked in the background; it only looks when you click. No internet? Use "Install from .zip file..." and pick a Mashy zip.

## Default shortcuts

```
View + LB   Save the last 30 seconds (Game Bar)
View + RB   Start / stop recording (Game Bar)
View + Y    Take a screenshot (Game Bar, Win+Alt+Print Screen)
```

View is the button with two small squares, left of the Xbox button.

## The window

Click the tray icon (under the ^ next to the clock) to open it. Closing the window keeps the app running in the tray (Settings > Close to tray; turn it off to make the X quit the app). Right-click the icon for Pause, Start with Windows and Exit.

Controller tab: a picture of your controller that lights up as you press buttons, move sticks and pull triggers. Xbox-type controllers (GameSir included) get the Xbox Series drawing with Front / Back / Top views; PlayStation controllers get a simple outline. Top shows the triggers, bumpers and mini bumpers; triggers fill in as you pull them. Dashed buttons are ones Windows can't see in the current mode. Extra buttons light the button they copy.

Your own drawing: Drawing > "Import art..." (bottom right) takes a zip file of SVG drawings, or the SVG files themselves (front, plus back, top and bottom if you have them), asks which controller they are for, and shows them whenever that controller is connected. "Remove imported art" goes back to the built-in drawing. How to make the files: [Controller drawings](ART.md).

The right side shows the mode, and "Measure polling rate" checks the real rate (move a stick in circles for 4 seconds). The result is shown in Hz, and the mode, polling rate and impulse-trigger info update to match (about 500 Hz = Xbox mode, about 1000 Hz = PC mode).

Shortcuts tab: add, edit or remove combos, per game if you like. To add one, select the button box, hold the buttons on the controller, let go, then pick an action.

Settings tab: Theme (Dark, Light or Match Windows), Text size (70% to 150%), mode-change pop-ups, Start with Windows, pause, close to tray, settings file, Uninstall.

Updates tab: check for updates, install from a zip, and About (version, developer, license, Ko-fi link, and a Credits line that opens to the license texts of other software in Mashy).

Window size: the window opens at a size that fits your screen. Drag the bottom-right corner to make it wider or narrower; everything scales with it. Next time it opens at the normal size again. If a page doesn't fit (large text on a small screen), scroll with the mouse wheel or Page Up and Page Down.

## Game profiles

Different games need different combos. On the Shortcuts tab, the Profiles list on the left has Default (used everywhere) plus one entry per game.

- Add game...: start the game first, then pick it from the list of open apps. Or use Browse... to pick the game's .exe file.
- A new game starts with a copy of your Default shortcuts. Change them as you like. Remove them all to turn shortcuts off in that game.
- Mashy switches by itself: while that game is the app in front, its shortcuts are used; everywhere else, Default is used. "In use" shows which one is active.
- Change game... points the profile at another .exe. Remove game... deletes the profile.

Up to 8 games. Profiles are saved in Data\settings.ini.

## About profiles and modes (GameSir G7 Pro)

The controller keeps its profile number to itself; Windows never sees it. What Windows does see is the mode each profile uses:

```
Xbox mode   impulse triggers, up to 500 Hz
PC mode     1000 Hz and keyboard bindings, no impulse triggers
```

So the app shows the mode, not the profile. "Measure polling rate" checks the real rate (about 500 Hz = Xbox mode, about 1000 Hz = PC mode) and the mode info follows the result. Mashy does not watch the controller in the background to guess the rate; it only measures when you press the button. When you switch profile (hold M + Y, B, A or X) and the mode changes, Windows briefly shows a pop-up. Turn it off in Settings.

## The Share button

Share takes screenshots through Game Bar, in Xbox mode and in a 1000 Hz profile. Windows doesn't pass it to apps as a normal button, so Mashy can't use it in shortcuts. That's why View + Y takes screenshots.

## Also works with

Any Xbox-type controller, and PlayStation DualSense / DualShock 4 (USB or Bluetooth) for the tester and shortcuts.

## Good to know

- The game also sees the combo buttons. If View + Y does something in a game, change the combo.
- The app only reads the controller. It sends nothing to it, so rumble and the impulse triggers are left alone. It uses almost no CPU in the background; the tester only runs while its window is open.
- To remove it, use Uninstall (see below).

## Start with Windows

Off until you turn it on (tray icon > Start with Windows, or Settings). The app asks first. It adds one value to Windows' startup list (Settings > Apps > Startup shows it) and notes it in Data\startup.txt. This is the one change the app makes outside its folder, and it is removed by turning the option off or by Uninstall. If you move the folder, start the app once from its new place and the entry follows it. If you delete the folder by hand, the leftover entry is removed the next time any Mashy starts. When Windows starts the app at sign-in it never shows questions or windows. Limit: keep the folder on this PC's own drive. A removable or network drive may not be there yet at sign-in, and the app then doesn't start until you start it.

## Portable: where everything lives

The app is portable. Everything it needs is in this folder:

```
Mashy.exe   the app
Data\settings.ini         your shortcuts and options
Data\backup.txt           only if you chose a settings copy (see below)
Data\startup.txt          only while Start with Windows is on
Data\settings.bad.ini     only if you edited settings.ini by hand and it had
                          lines Mashy couldn't read: your version of it
Data\Art\                 only if you imported a controller drawing
```

It writes nothing elsewhere on the PC, with these opt-in exceptions:

- A settings copy outside the folder, if you chose one on first run (see below).
- The Start with Windows entry (see above). Off until you turn it on.

Deleting the folder removes the app, except for those two things. A leftover startup entry is removed the next time the app starts anywhere. If the folder can't be written to (for example Program Files), the app says so. Move it to Documents or the Desktop.

## First run: restore and settings copy

The first time you start the app in a folder, it asks two things.

1. Restore saved settings? It lists any copy it finds from an earlier install (in %APPDATA%\Mashy Settings or Documents), and lets you pick another folder ("Restore from a folder..."). Or "Start fresh".
2. Keep a copy of your settings outside this folder? The choices are the Windows user folder (%APPDATA%\Mashy Settings, recommended), a folder you pick, or no copy (the default). A copy is updated every time your settings change, so it survives deleting this folder and can be restored by a new copy of the app.

If that folder already holds an older copy, Mashy renames it to "settings (previous).ini" instead of writing over it. If settings.ini in the Data folder is ever missing or empty, Mashy offers to bring the copy back. To stop the copy later, delete Data\backup.txt.

## Uninstall

Tray icon > Uninstall... or Settings > Uninstall, or run Mashy.exe --uninstall (once you confirm, this also closes a running copy). Choose:

- "Uninstall and keep my settings": saves settings.ini to a folder. If you chose a settings copy, that is the folder. Otherwise you pick one (Documents is pre-selected) and a "Mashy Settings" folder is made inside it.
- "Uninstall and delete everything": also removes the settings copy.

Either way, imported controller drawings (Data\Art) are deleted; your original SVG files are not touched. Uninstall removes the startup entry, deletes the app's own files, closes the app and deletes the exe a few seconds later. It deletes only files that came with the app or that it made; anything else you put in the folder stays, and so does the folder. If a file is in use, it asks you to retry or skip it, and lists what it skipped at the end. A new copy of the app finds the saved settings and offers to restore them.
