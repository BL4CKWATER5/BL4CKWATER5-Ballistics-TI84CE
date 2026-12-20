# BL4CKWATER5 BALLISTICS (TI-84 Plus CE)

Self-contained ballistics and DOPE calculator built for TI-84 Plus CE and TI-84 Plus CE Python calculators (OS 5.0+, including 2015-2016 units). Runs from a single `.8xp` file with no extra picture files, assembly hooks, or external apps required.

## Compatibility
- **Supported:** TI-84 Plus CE and TI-84 Plus CE Python (color 26x10 display, 8-9 item menus, OS 5.0+)
- **Not supported:** Monochrome TI-83, TI-84 Plus, or Silver Edition

## Screenshots
- **Title Screen:** ![Title Screen Screenshot](Title%20Screen%20Screenshot)
- **Main Menu:** ![Main Menu Screenshot](Main%20Menu%20Screenshot)
- **Range Setup (Example 1):** ![Example Screenshot 1](Example%20Screenshot%201)
- **Range Table:** ![Range Table Screenshot](Range%20Table%20Screenshot)
- **Windage Input:** ![Windage Screenshot](Windage%20Screenshot)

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
- `BL4CKWATER5 BALLISTICS TI-84 CE 2015-2016.8xp` - Compiled TI-BASIC program file
- `Title Screen Screenshot` - Title screen capture
- `Main Menu Screenshot` - Main menu capture
- `Example Screenshot 1` - Range setup example (.223 Rem 55gr, 100-600 yd)
- `Range Table Screenshot` - Range table output capture
- `Windage Screenshot` - Wind input screen capture
- `LICENSE` - MIT License
- `README.md` - Project documentation

## Installation
1. Connect your TI-84 Plus CE / CE Python calculator to your computer and open TI Connect CE.
2. Open Calculator Explorer (or the Send to Calculators workspace).
3. Drag and drop `BL4CKWATER5 BALLISTICS TI-84 CE 2015-2016.8xp` from the repository root onto your calculator.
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
