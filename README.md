# TARS desktop

TARS is an AI diagnostic assistant for automotive technicians. Connect an OBD-II adapter or open a saved scan, describe the symptom by voice or text, and compare the suggested tests with what the vehicle reports.

[Open TARS in your browser](https://www.asktarsai.com/workspace) · [Check adapter compatibility](https://www.asktarsai.com/compatibility) · [Watch TARS on YouTube](https://www.youtube.com/@RobertSloan-kd6jo)

## Download TARS

| Installer | Installation |
| --- | --- |
| **[Windows x64](https://github.com/RobertSloan22/TARS-Automotive-Repair-Specialist/releases/latest/download/TARS-Setup-win-x64.exe)** | Run the downloaded installer on a 64-bit Intel or AMD PC. |
| **[Mac with Apple silicon](https://github.com/RobertSloan22/TARS-Automotive-Repair-Specialist/releases/download/macos/TARS-mac-arm64.dmg)** | Open the disk image, drag TARS to Applications and launch it from there. |

Check **Apple menu → About This Mac** for your chip. The Mac installer is for M1 and newer. [View all releases](https://github.com/RobertSloan22/TARS-Automotive-Repair-Specialist/releases)

![TARS links a question about uneven idle to the upstream oxygen sensors on a 3D Cadillac SRX and graphs the voltage on both banks](docs/images/oxygen-sensors.png)

*In this simulated session, both oxygen sensors are switching. The technician can follow the highlighted sensor on the vehicle and compare both traces over the same 30 seconds.*

## Start your first diagnosis

1. **Choose the vehicle.** [Create an account](https://www.asktarsai.com/signup) or sign in, then confirm the year, make, model and engine for the session.
2. **Bring in the readings.** Choose **Connect** for a compatible adapter, or [import a saved scanner file](https://www.asktarsai.com/snap-on). TARS can open supported XML code scans, SCM recordings and screenshots.
3. **Describe when the symptom occurs.** Try asking “The idle gets rough when the engine warms up. How do the fuel trims on the two banks compare?” Pin the relevant readings to follow them together.
4. **Review the evidence.** Look at fault codes, freeze frames and onboard monitor results. Keep the readings that support each finding with the [session report](https://www.asktarsai.com/reports).

| Inspect a component | Review a test |
| --- | --- |
| ![The underhood fuse block selected in the digital twin, alongside related system readings](docs/images/twin-fuse-block.webp) | ![An EVAP diagnosis showing an inconclusive pressure check alongside engine readings](docs/images/module-readings-light.webp) |
| Select a part in the 3D view to see the readings associated with its system. | A module can accept a command while the result remains inconclusive. Check the response recorded for that step. |

Available modules, readings and controls depend on the vehicle, adapter and connection. A catalogue listing shows what may be available. Check the confidence label and the module’s reply before interpreting a result.

## Get help

Check the [connection guide](https://www.asktarsai.com/compatibility) or [open an issue](https://github.com/RobertSloan22/TARS-Automotive-Repair-Specialist/issues/new) with your operating system, app version, adapter model and the step that failed. Remove VINs, customer details and account information from screenshots and logs before posting.
