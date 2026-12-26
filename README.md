# NeonShift

Pick a profile, review which apps can close and drag the car across the finish line. NeonShift prepares your PC for a game and gives you a small, customizable hardware overlay.

**[Download NeonShift.exe](https://github.com/4TITAN-Works/NeonShift/releases/latest/download/NeonShift.exe)** · [Releases and checksums](https://github.com/4TITAN-Works/NeonShift/releases) · [Report an issue](https://github.com/4TITAN-Works/NeonShift/issues)

Windows 10 or 11 (x64) · .NET Framework 4.8 or later · German interface

![NeonShift dashboard with a profile selector and four hardware charts](NeonShift-Vorschau.png)

## Start a session

1. **Run the app.** Save the portable EXE in a permanent folder and open it as a regular user. The EXE is unsigned. Each release includes a SHA-256 checksum.
2. **Choose a profile.** *Intelligent* suggests browsers and idle music players. Use *Profile* to build your own list. Add exceptions under *Schutz* to keep specific apps running in every profile.
3. **Review and start.** Save your work and check calls and downloads. Select *Modus aktivieren* to see the apps and estimated RAM savings. Deselect anything you want to keep, then drag the car to the finish line and release it.

NeonShift closes your selection once. You can reopen any app immediately. If a process stays open, you decide whether to force it to quit. **Force quitting can discard unsaved work.**

## While you play

| Performance | In-game overlay |
| --- | --- |
| ![CPU, GPU, RAM and VRAM history](NeonShift-Leistung.png) | ![Overlay preview with color, opacity and position controls](NeonShift-Overlay.png) |
| Click a chart to view up to 60 readings. GPU temperature, clock speed and power depend on driver support. | Choose up to eight readings and adjust the color, transparency, size and position. |

The screenshots use sample data. The overlay shows system-wide readings and does not measure FPS. Enable it under *Overlay*. Toggle it in the app or with **Ctrl + Shift + F10** if Windows makes that shortcut available. Use a borderless or windowed game mode. Exclusive fullscreen and some games may hide the overlay.

## What changes on your PC?

- While plugged in, NeonShift can temporarily select an existing High performance power plan. Choose *Modus beenden* to end the session. NeonShift restores the previous plan if its change is still active.
- Windows services, Defender and recognized cooling utilities such as iCUE stay protected. NeonShift leaves the game's process priority alone. In the background, hardware polling pauses when the overlay is hidden or off.
- Profiles and preferences stay in `%LOCALAPPDATA%\NeonShift`. The app needs no account, sends no usage data and does not add itself to startup.

If you [report a problem](https://github.com/4TITAN-Works/NeonShift/issues), include your Windows and NeonShift versions and the steps to reproduce it. Remove personal details from screenshots first.
