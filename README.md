# AltayX

**Upgrade your Windows 11 desktop.** AltayX brings a new design, more functions and more productivity: dock, menu bar, launcher, 39 widgets and more, running on top of your normal Windows. Everything can be customized to your own needs.

**Windows 11 only.** Windows 10 is not supported.

**Free forever. No ads. No account. No telemetry.**

[**Download AltayX-Setup.exe**](https://github.com/berkaihub/AltayX/raw/main/AltayX-Setup.exe) · [Deutsch](README.de.md) · [Türkçe](README.tr.md)

![AltayX desktop](screenshots/hero.png)

> [!WARNING]
> **Use at your own risk.** AltayX is an early version. It changes how your desktop looks and behaves (for example it can hide the taskbar). You are responsible for your system and your data. Make a backup before you try it. There is no warranty and no guaranteed support. Please read [Emergency exits](#emergency-exits) before you install.

## Requirements

- **Windows 11 only**, 64 bit. Windows 10 is not supported.
- No administrator rights needed

## Install

1. Download `AltayX-Setup.exe` with [this link](https://github.com/berkaihub/AltayX/raw/main/AltayX-Setup.exe).
2. Double click it.
3. Windows may show "Windows protected your PC" because the file is **not code signed**. Click **More info**, then **Run anyway**, only if you downloaded it from this page.
4. Pick the language (English, Deutsch, Türkçe or same as Windows) and click **Install**.
5. Start AltayX from the Start menu.

![Setup window](screenshots/setup.png)

AltayX is installed for your user account only, in `%LOCALAPPDATA%\Programs\AltayX`. Autostart stays off until you turn it on in the settings. The installer does not replace the Windows shell. Before installing, it saves the previous taskbar, autostart and input settings to `%LOCALAPPDATA%\AltayX-Sicherung`.

## Emergency exits

Try these from top to bottom.

| Situation | What to do |
|---|---|
| Quit AltayX normally | Open the menu at the left end of the menu bar, choose **Quit AltayX** |
| The dock is in the way | `Ctrl` + `Alt` + `Shift` + `D` hides or shows the dock |
| AltayX does not react | `Ctrl` + `Shift` + `Esc` opens Task Manager, select **AltayX**, choose **End task** |
| Taskbar, sound levels or minimize animation are still changed | Press `Win` + `R` and run the **restore** command below |
| AltayX starts but is broken | Quit it, then run the **reset** command below |
| Nothing helps | `Ctrl` + `Alt` + `Del`, **Sign out**. Then uninstall |

Restore (puts Windows back and exits, without opening AltayX):

```
"%LOCALAPPDATA%\Programs\AltayX\AltayX.exe" --restore
```

Reset (deletes the AltayX settings and its autostart entry, then starts fresh):

```
"%LOCALAPPDATA%\Programs\AltayX\AltayX.exe" --reset
```

Quit from a script or the Run dialog:

```
"%LOCALAPPDATA%\Programs\AltayX\AltayX.exe" --quit
```

## Uninstall

Windows **Settings → Apps → Installed apps → AltayX → Uninstall**. AltayX is quit, Windows settings are restored and the program folder and shortcut are removed. Your AltayX settings stay in `%LOCALAPPDATA%\AltayX`; delete that folder if you want nothing left.

## Features

**39 widgets** to choose from, for example calendar, clock, system load, focus timer, notepad, tasks, storage, network speed, world clock, calculator, color picker, habits, break reminders and a sound visualizer. You switch on only the ones you want, and you can place them freely on your desktop.

![Selection of AltayX widgets](screenshots/promo.png)

- **Dock** with magnification, several styles, auto hide, running apps, files, downloads and recycle bin
- **Notch** at the top of the screen with media controls and an audio visualizer
- **Menu bar** with sound, network, battery, notifications, calendar and search
- **Launcher** for your installed apps with search, favorites, your own groups, and a Windows tab with a button to the Windows app settings for uninstalling
- **Search** with a built in calculator
- **Desktop** with wallpapers, color schemes, dark and light mode, and an **OLED mode** with deep black and clear colors
- **Calendar** with your own events and reminders (stored locally, no sync with Outlook or your phone; reminders only while AltayX runs)
- **Notification center** that shows Windows notifications, grouped by app
- **Window overview** and window snapping
- **Focus mode** that dims everything except your current work
- **File window** in the style of the Windows file manager: command bar, sort, group, view, filter and columns, search in subfolders, recent files, properties with folder sizes, copy and move with progress and cancel, preview and batch rename
- **Text from screen** (OCR) from a selected area
- **Languages:** English, German, Turkish



Everything runs on your PC. Some optional widgets (weather, news, stocks, crypto, exchange rates, football, electricity price) load data from public services on the internet. They are off until you enable them. Optional buttons for AI tools need those tools installed by you.

### In motion

![Dock magnification](screenshots/dock.gif)

The dock enlarges the icon under your mouse and shows its name.

![Notch with media controls](screenshots/notch.png)

The notch at the top of the screen shows what is playing. It unfolds with playback controls, volume and an audio visualizer.

### Media controls

AltayX sends the same commands as the media keys. If your browser no longer reports any playback, pressing play brings the YouTube window to the front, presses the play key there and minimizes it again. The YouTube tab must be the visible tab.

## Keyboard shortcuts

| Keys | Action |
|---|---|
| `Win` | Launcher (can be turned off) |
| `Alt` + `Space` | Search |
| `Ctrl` + `Alt` + `D` | Use the dock with the keyboard |
| `Ctrl` + `Alt` + `Shift` + `D` | Show or hide the dock |
| `Ctrl` + `Alt` + `↑` | Window overview |
| `Ctrl` + `Alt` + `←` / `→` | Window to left / right half |
| `Ctrl` + `Alt` + `↓` / `Enter` | Center / fill |
| `Ctrl` + `Alt` + `U` `I` `J` `K` | Window to a quarter |
| `Ctrl` + `Alt` + `Shift` + `3` / `4` / `5` | Screenshot of everything / an area / a window |
| `Ctrl` + `Alt` + `Shift` + `F` | Focus mode |

A shortcut does nothing if another program already uses it.

## Screenshots

| Calendar | Appearance |
|---|---|
| ![Calendar](screenshots/calendar.png) | ![Appearance settings](screenshots/settings-appearance.png) |

| Widgets | Dock settings |
|---|---|
| ![Widget settings](screenshots/settings-widgets.png) | ![Dock settings](screenshots/settings-dock.png) |

![Dock](screenshots/dock-closeup.png)

## Price and terms

AltayX costs nothing and will stay free. There are no ads, no paid tier and no in app purchases. See [LICENSE.txt](LICENSE.txt) and [third party notices](THIRD-PARTY.md).

AltayX is an independent project. It is not affiliated with Microsoft, Apple or any other company. Product names and icons of other apps in the screenshots belong to their owners.

SHA256 of AltayX-Setup.exe:

```
6beee9c9d32ee75745d28624f1da118637f2bb22572f8700c17cd4b4067be7a1
```
