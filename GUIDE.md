# Clicky guide

Remaps your mouse's Back and Forward buttons (and Middle, if you want) to keyboard keys, key combos or macros. Works with any mouse, including the GameBall Thumb, with no vendor software. Clicky is the new name of Squeaky.

## Live button test

While the window is open, the mouse picture lights up each button as you press it: left, right, middle (wheel click), back and forward. Scrolling and tilting the wheel light the wheel. The line under the picture names what you pressed. The precision, DPI and RGB buttons work inside the mouse, so Windows (and Clicky) never sees them.

## Default buttons

```
Back      Save the last 30 seconds (Game Bar "Record what happened")
Forward   Start / stop recording (Game Bar)
Middle    Works normally
```

## Setup (one time)

1. Move this Clicky folder somewhere permanent, e.g. Documents. Don't run it from inside the zip. Keep Clicky in a folder of its own.
2. Double-click Clicky.exe. If Windows shows "Windows protected your PC", click "More info", then "Run anyway". It appears because the app isn't code-signed.
3. Answer the two first-run questions (see "First run" below). The Clicky window opens. Closing it keeps Clicky running in the system tray, under the ^ arrow next to the clock. Click the tray icon to open the window again. To make the window's X quit Clicky instead, turn off "Close to tray" in the window.
4. For "save the last 30 seconds" to work, turn on background recording: Settings > Gaming > Captures > "Record what happened" = On.

Start with Windows is off until you turn it on (in the window or tray menu).

## Coming from Squeaky

Unzip Clicky into a new folder next to your Squeaky folder and start it: it offers your Squeaky settings on first run. If Squeaky is still running, Clicky asks to close it. Then delete the old Squeaky folder.

## Updating

"Check for updates" is in the window, next to "Online update". If a newer version exists, press "Update now": Clicky downloads it, restarts and keeps your settings (a copy is saved as Data\settings.pre-update.ini). A damaged download is never installed. No internet? Use "Install from .zip file", next to "Offline update", and pick a Clicky zip.

At most once a day, a few seconds after it starts, Clicky asks GitHub for the newest version number (GitHub sees your IP address, as with any website). If there is one, the button turns blue and reads "Update to" with its number. Nothing else shows and nothing is downloaded. To turn this off, use "Check at startup", above the button.

## Theme and text size

In the window: Theme is Dark (default), Light, or Match Windows (follows Settings > Personalization > Colors > app mode). Text size is 70% to 150% (a slider with 5 stops); the window resizes to fit. Drag the dots in the bottom-right corner to make the window bigger or smaller: everything scales with its width. The window always opens at its normal size again. If it is taller than the screen, scroll with the mouse wheel or Page Up / Page Down. Hover over a control for a short tip.

## About

Clicky is free, open source software (MIT license) developed by EeK9X: https://github.com/EeK9X. The window's footer shows the version, the Ko-fi support link (ko-fi.com/eek9x, opens only when you click it), GitHub and License buttons, and a Credits line that opens to the license texts of other software in Clicky.

## Changing buttons

Open the window and click a button's row. Pick an action: normal, do nothing, Game Bar clip / record / screenshot, play or pause, mute, or "Other keys" (click it, then press the keys you want). Save applies immediately. Macros and typed text are written in the settings file instead (window > Settings file > Open; Notepad opens Data\settings.ini). Edit a line, save, and it applies immediately. Instructions are in the file. Examples:

```
Back = Ctrl+Shift+T                       a key combo
Back = V                                  a single key (held while you hold)
Forward = Ctrl+C, Wait 100, Ctrl+V        a macro, played once per click
Forward = Type "gg", Enter                types text
Back = Default                            back to normal browser Back
Middle = Nothing                          button does nothing
```

A macro shows in the window as "Macro: ...". Choosing a new action for that button in the window replaces the macro.

## Good to know

- A key or combo stays held for as long as you hold the mouse button, so "hold to talk" style keys in games work. Macros play once per click.
- Remapped buttons no longer do their original Back/Forward action. Click "Pause" in the window (or tray icon > Pause remapping) to get the normal buttons back for a while, or set a button to Default.
- The precision button changes speed inside the trackball itself, so Windows never sees it and it can't be remapped. Left and right click are left alone on purpose (they only light up in the picture).
- Keys can't be sent into programs running as administrator unless this app is also run as administrator. Normal games and apps are fine.
- It uses almost no CPU or memory and only looks at mouse button presses.

## Start with Windows

Off until you turn it on (window or tray icon > Start with Windows). The app asks first. It adds one value to Windows' startup list (Settings > Apps > Startup shows it) and notes it in Data\startup.txt. This is the one change the app makes outside its folder, and it is removed by turning the option off or by Uninstall. If you move the folder, start the app once from its new place and the entry follows it. If you delete the folder by hand, the leftover entry is removed the next time any Clicky starts. When Windows starts the app at sign-in it never shows questions or windows. Limit: keep the folder on this PC's own drive. A removable or network drive may not be there yet at sign-in, and the app then doesn't start until you start it. If you turn Clicky off in Windows Settings or Task Manager, only Windows can turn it back on. The option then shows Off, and clicking it offers to open the right page.

## Portable: where everything lives

The app is portable. Everything it needs is in this folder:

```
Clicky.exe   the app
Data\settings.ini         your button settings, theme and text size
Data\backup.txt           only if you chose a settings copy (see below)
Data\startup.txt          only while Start with Windows is on
```

It writes nothing elsewhere on the PC, with these opt-in exceptions:

- A settings copy outside the folder, if you chose one on first run (see below).
- The Start with Windows entry (see above). Off until you turn it on.

Deleting the folder removes the app, except for those two things. A leftover startup entry is removed the next time the app starts anywhere. If the folder can't be written to (for example Program Files), the app says so. Move it to Documents or the Desktop.

## First run: restore and settings copy

The first time you start the app in a folder, it asks two things.

1. Restore saved settings? It lists any copy it finds from an earlier install (in %APPDATA%\Clicky Settings or Documents), and lets you pick another folder ("Restore from a folder"). Or "Start fresh". Closing the question also starts fresh and leaves saved copies alone.
2. Keep a copy of your settings outside this folder? The choices are the Windows user folder (%APPDATA%\Clicky Settings, recommended), a folder you pick, or no copy (the default). A copy is updated every time your settings change, so it survives deleting this folder and can be restored by a new copy of the app. Different settings already saved there are renamed to "settings (previous).ini". If the copy can't be written, for example on an unplugged drive, Clicky tells you.

To stop the copy later, delete Data\backup.txt.

## Uninstall

Window > Uninstall, tray icon > Uninstall, or run Clicky.exe --uninstall (this also closes a running copy). Choose:

- "Uninstall and keep my settings": saves settings.ini to a folder. If you chose a settings copy, that is the folder. Otherwise you pick one (Documents is pre-selected) and a "Clicky Settings" folder is made inside it.
- "Uninstall and delete everything": also removes the settings copy.

Uninstall removes the startup entry, deletes the app's own files, closes the app and deletes the exe a few seconds later. It deletes only files that came with the app; anything else you put in the folder stays, and so does the folder. If a file is in use, it asks you to retry. A new copy of the app finds the saved settings and offers to restore them.
