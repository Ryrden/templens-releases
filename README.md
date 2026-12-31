<div align="center">

<img src="images/logo.png" width="88" alt="TempLens logo" />

# TempLens: CPU and GPU temperature monitor for Windows

**See how hot your PC runs and which game or program heated it up. Free, for Windows 10 and 11.**

### [⬇ Download TempLens for Windows](https://github.com/Ryrden/templens-releases/releases/latest/download/TempLens-win-x64.zip)

**[Visit the website: templens.ryansouza.dev](https://templens.ryansouza.dev/en)**

[Install](#install) · [Privacy](#privacy) · [FAQ](#faq) · [Português](README.pt-BR.md)

<img src="images/templens-cpu-gpu-temperature-monitor.gif" width="900" alt="TempLens, a CPU and GPU temperature monitor for Windows: pointing at a peak shows that HandBrake was running, and dragging over a game zooms in on it" />

<sub>The real window in demo mode. The temperatures are simulated.</sub>

</div>

Your fans got loud an hour ago. Was it the game, the video export or the browser? TempLens keeps up to 90 days of CPU, GPU,
SSD and motherboard temperatures on charts, and marks which game or heavy program was running at each moment.

## What you get

- **The temperature next to the clock.** The tray icon is the number itself, in green, amber or red.
- **The program behind the heat.** Games and heavy programs appear under the charts. Click one to see its temperatures.
- **90 days of history.** Look at the last minute, the last 90 days or any period you choose, and drag over a chart to zoom in.
- **A warning when it gets too hot.** You choose the temperature for the processor, graphics card and drives. You get one
  notification per episode, not one per second.
- **Fan control, only if you want it.** Set a fixed speed or draw a curve. Until you do, your BIOS and graphics driver stay in charge.
- **Fan suggestions for your graphics card.** TempLens learns how much a faster fan really cools your card, and suggests a speed
  when it runs hot.
- **Updates in one click.** Your history and settings stay as they are.

<img src="images/values-under-the-mouse.png" width="900" alt="GPU temperature chart in TempLens: pointing at a moment shows the temperature, load, fan speed and the game that was running" />

<sub>Demo mode, simulated temperatures.</sub>

There are no ads, no account and no paid version.

## Install

1. **[Download TempLens](https://github.com/Ryrden/templens-releases/releases/latest/download/TempLens-win-x64.zip)** (about 70 MB) and unzip it anywhere. There is no installer.
2. Install the **[PawnIO](https://pawnio.eu)** driver to see the processor temperature. The graphics card and SSD work without it.
3. Open `TempLens.exe`, accept the administrator prompt and look next to the clock.

You need Windows 10 or 11, 64-bit.

> [!NOTE]
> TempLens is not digitally signed yet, so Windows may show "Windows protected your PC". If you downloaded it from this page,
> click **More info** and then **Run anyway**. To check the file first, compare it with `SHA256SUMS.txt` in the
> [release](https://github.com/Ryrden/templens-releases/releases/latest):
>
> ```powershell
> Get-FileHash TempLens-win-x64.zip
> ```

## Privacy

Temperatures, program names and history stay on your PC. TempLens goes online for two things:

- **Updates.** It asks GitHub if there is a new version. You can turn this off.
- **An anonymous count, only if you say yes.** It sends Google Analytics a random number and the TempLens version.

[Read exactly what stays and what leaves your PC](https://templens.ryansouza.dev/en/privacy).

## FAQ

### How do I check my CPU temperature in Windows 10 or 11?

Install TempLens and the PawnIO driver, and the temperature shows up next to the clock. Double-click the icon to open the charts.

### Why does it ask for administrator rights?

Windows only lets elevated programs with a signed driver read the processor and motherboard sensors. TempLens reads them with
[LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) and PawnIO. It never changes voltages or
clocks. The only thing it can change on your hardware is fan speed, and only after you ask.

### Will it work with my processor and graphics card?

LibreHardwareMonitor knows many Intel, AMD and NVIDIA parts, but which sensors show up varies from PC to PC. So far TempLens has
been tested with real sensors on one PC, with a Core i5-13400F and a GeForce RTX 4060. AMD parts and laptops have not been tested
yet. If you try it on yours, [tell us what showed up](https://github.com/Ryrden/templens-releases/issues).

### Can I try it without installing the driver?

Yes. Run `TempLens.exe --demo` in a terminal to look around with simulated temperatures.

### Is TempLens open source?

No. This repository has the downloads and is the place to report problems.

### How do I uninstall it?

Turn off **Start with Windows** in Settings, exit TempLens from the tray icon and delete `TempLens.exe`.
[See how to delete the history too](https://templens.ryansouza.dev/en#help).

## Found a problem?

[Open an issue](https://github.com/Ryrden/templens-releases/issues/new) with your TempLens version, processor and graphics card.
Issues are public, so leave personal data out.

<div align="center">

### [⬇ Download TempLens for Windows](https://github.com/Ryrden/templens-releases/releases/latest/download/TempLens-win-x64.zip)

[Visit the website: templens.ryansouza.dev](https://templens.ryansouza.dev/en)

</div>
