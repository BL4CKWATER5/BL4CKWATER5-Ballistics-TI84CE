# BL4CKWATER5 BALLISTICS (TI-84 Plus CE)

Self-contained ballistics calculator built for TI-84 Plus CE and TI-84 Plus CE Python calculators (OS 5.0+). Runs from a single `.8xp` file with no extra picture files, assembly hooks, or external apps required.

## Compatibility
- **Supported:** TI-84 Plus CE and TI-84 Plus CE Python (color 26x10 display, 8-9 item menus, OS 5.0+)
- **Not supported:** Monochrome TI-83, TI-84 Plus, or Silver Edition

## Screenshots

<table>
  <tr>
    <td align="center"><strong>Title Screen</strong><br><img src="https://github.com/user-attachments/assets/cc7f9f24-dee1-40e7-9f88-a18ac0564403" alt="Title Screen" width="320" /></td>
    <td align="center"><strong>Main Menu</strong><br><img src="https://github.com/user-attachments/assets/a5c81ed4-5954-4460-bf54-8de6ba198b2d" alt="Main Menu" width="320" /></td>
  </tr>
  <tr>
    <td align="center"><strong>Range Setup (.223 Rem 55gr)</strong><br><img src="https://github.com/user-attachments/assets/0d80b2d9-7747-42d5-8578-afcc9d1eac0d" alt="Range Setup (.223 Rem 55gr)" width="320" /></td>
    <td align="center"><strong>Range Table</strong><br><img src="https://github.com/user-attachments/assets/5b9f6032-892c-4340-8815-3448f03ff6d8" alt="Range Table" width="320" /></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><strong>Windage Input</strong><br><img src="https://github.com/user-attachments/assets/91695645-e9a3-4bad-8b5b-bcc4456730b9" alt="Windage Input" width="320" /></td>
  </tr>
</table>

## Features
- 15 rifle presets + Custom profile (16 total) with editable zero range and sight height, organized across Rimfire/AR-15, Short Action/Brush, Long Action/Magnum, and Standard/High Velocity categories:
  1. .22 LR
  2. .22 WMR
  3. .17 HMR
  4. 5.56 NATO / .223 Rem
  5. .300 BLK
  6. .243 Win
  7. 6.5 Creedmoor
  8. .308 Win
  9. .350 Legend
  10. .45-70 Gov't
  11. .270 Win
  12. .30-06 Springfield
  13. 7mm Rem Mag
  14. .300 Win Mag
  15. .338 Lapua Mag
  16. Custom (user-defined profile)
- 4 firing modes: Single Shot, Shot Angle (10-60 deg presets or custom 0-89 deg), Moving Lead, and paged Range Table (MOA / MIL / clicks)
- Atmosphere (ENV) solver: Mach-scaled piecewise G1 drag, air density ratio, and speed of sound for altitudes from 0-20,000 ft and temperatures from -60F to 140F
- 4-page Field Guide: Speed status, clicks, wind clock angles, shot angles, and moving leads (press CLEAR to exit from any page)

## Repository Files
- `BL4CKWATER5 BALLISTICS TI-84 CE.8xp` - Compiled TI-BASIC program file
- [`src/BL4CKWATER5 Ballistics v2.8.txt`](src/BL4CKWATER5%20Ballistics%20v2.8.txt) - Readable plain-text TI-BASIC source code (for auditing, reference, or pull requests; use the `.8xp` binary to install on a calculator)
- `LICENSE` - MIT License
- `README.md` - Project documentation

## Installation
Download the latest ready-to-transfer `.8xp` file (`BL4CKWATER5.BALLISTICS.TI-84.CE.v2.8.8xp`) from the [Releases](https://github.com/BL4CKWATER5/BL4CKWATER5-Ballistics-TI84CE/releases/latest) page. To inspect the math and code without downloading the binary, open [`src/BL4CKWATER5 Ballistics v2.8.txt`](src/BL4CKWATER5%20Ballistics%20v2.8.txt).

1. Connect your TI-84 Plus CE / CE Python calculator to your computer and open TI Connect CE.
2. Open Calculator Explorer (or the Send to Calculators workspace).
3. Drag and drop `BL4CKWATER5.BALLISTICS.TI-84.CE.v2.8.8xp` (or `BL4CKWATER5 BALLISTICS TI-84 CE.8xp` from the repository root) onto your calculator.
4. Select `QUIT` from the main menu after running to restore default graph settings (`AxesOn`, `FnOn`, `ZStandard`, and background).

## Controls
- **ENTER:** Select / return to menu
- **Left arrow:** Back to range setup
- **Right arrow:** Re-enter wind
- **Up arrow:** Change angle (Shot Angle mode)
- **CLEAR:** Exit Field Guide
- **-1 / 0:** Cancel or go back at prompts

## Disclaimers
- Firearm safety is your responsibility. Follow basic firearm safety rules, know your target and what is beyond it, and comply with all applicable laws.
- Preset velocities, ballistic coefficients, and zeros are starting references only. Always verify chronograph data, zero, and DOPE on target before hunting or competing.
- Calculations use a piecewise G1 drag model with wind-lag drift and the Improved Rifleman's Rule; spin drift and Coriolis effect are not modeled.
- Provided "as is" under the MIT License without warranty or liability.

## Author & License
Created by BL4CKWATER5. Licensed under the [MIT License](LICENSE).
