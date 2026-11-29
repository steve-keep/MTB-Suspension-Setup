# MTB Suspension & Tyre Setup Helper (FOX & RockShox)

A single-file, zero-dependency web app that calculates starting air pressures, coil spring rates, target sag, volume spacers, damper dial clicks, and tubeless/tubed tyre pressures for **FOX** and **RockShox** mountain bike suspension.

## Features

- **Rider Weight & Feel:** Enter kitted weight in `kg` or `lbs`, toggle **E-Bike**, and choose between **Softer / Grip**, **Balanced**, and **Firmer / Fast** presets.
- **FOX Forks & Shocks:**
  - **Forks:** 32 Taper-Cast, 32 Step-Cast, 32 Rhythm, 34 Step-Cast, 34 FLOAT, 34 Rhythm, 36 FLOAT/Rhythm, 38 FLOAT/Rhythm, and 40 FLOAT (`GRIP`, `GRIP SL`, `GRIP X`, `GRIP X2`, `GRIP2`).
  - **Shocks:** FLOAT X2, FLOAT X, FLOAT SL / DPS, DHX2 Coil, and DHX Coil.
- **RockShox Forks & Shocks:**
  - **Forks:** SID SL, SID, Pike, Lyrik, ZEB, and BoXXer (`Charger 3 / 3.1 RC2`, `Charger RC`, `Rush RC`, `Charger Race Day 2`, `Charger RL`).
  - **Shocks:** SIDLuxe, Deluxe, Super Deluxe, Vivid Air, and Super Deluxe / Vivid Coil.
- **Interactive Dials & Fine-Tuning:** Color-coded rotary dials (blue = compression, red = rebound) showing exact clicks out from closed, with `−` / `+` fine-tune buttons, **Travel & Stroke** overrides, and **Copy Setup** for the trailhead.
- **Tyre Pressure Calculator:** Front and rear `PSI` / `bar` recommendations based on rider weight, tyre width (`2.2"`–`2.6"` or `40–45mm` gravel), casing (`Trail EXO` vs `Enduro / DH`), and setup (`Tubeless`, `Tubeless + Insert`, `Inner Tubes`).
- **Auto-Save:** Automatically remembers your last-entered setup in your browser's local storage, plus lets you save multiple bike profiles.

## Deploy to GitHub Pages

Because the entire app lives in one self-contained `index.html` file, no build tools or server are required:

1. Create a new public repository on [GitHub](https://github.com/).
2. Upload `index.html` (and this `README.md`) to the root of the `main` branch.
3. Open your repository's **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to **Deploy from a branch**, choose `main` and `/ (root)`, and click **Save**.
5. After a minute or two, your live calculator will be available at your GitHub Pages URL.

## Run Locally

Download `index.html` and open it directly in any modern desktop or mobile browser.

## Reference Sources

- [FOX 32mm / 34mm Owner's Manual](https://tech.ridefox.com/bike/owners-manuals/2978/fork--2025-32mm--or-34mm-(including-step-cast-and-taper-cast))
- [FOX 36mm / 38mm Owner's Manual](https://tech.ridefox.com/bike/owners-manuals/2979/fork--2025-36mm-or-38mm)
- [FOX 40mm Owner's Manual](https://tech.ridefox.com/bike/owners-manuals/2980/fork--2025-40mm)
- [FOX FLOAT SL & FLOAT X Owner's Manual](https://tech.ridefox.com/bike/owners-manuals/2983/shock--2025-float-sl-and-float-x)
- [FOX FLOAT X2 Owner's Manual](https://tech.ridefox.com/bike/owners-manuals/2984/shock--2025-float-x2)
- [FOX DHX2 / DHX Owner's Manual](https://tech.ridefox.com/bike/owners-manuals/3090/shock--2026-dhx2)
- [RockShox Suspension Welcome Guide](https://www.sram.com/en/rockshox/learn/suspension-welcome-guide)
- [RockShox Fork Pressure Charts](https://clicks-mtb.de/en/fork-pressure.html)
- [ENDURO-MTB Tire Pressure Chart](https://enduro-mtb.com/en/what-mtb-tire-pressure/)

> **Note:** Chart pressures and click counts are manufacturer starting baselines. Always verify sag in open mode while dressed in your full riding kit.
