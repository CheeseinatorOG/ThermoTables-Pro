# ThermoTables Pro

# WARNING: BUGS FOUND WILL IMMEDIATELY WORK ON FIXES

An offline, single-file SI thermodynamic property calculator and reference table browser covering standard engineering thermodynamics tables (`A-1` through `A-27`).

## Why I Built This

Flipping back and forth between saturation, superheated, and compressed-liquid tables—and doing double-linear interpolation by hand—takes up a lot of time on thermodynamics problem sets and exams. I wanted a tool that could fix any valid two-property state immediately, plot where that state sits relative to the vapor dome, and still work reliably with zero internet connection.

Everything in this repository lives inside a single self-contained HTML file (`thermotables_offline.html`) with no external dependencies, CDN requests, or build steps.

## Features

- **Two-Property State Fixer**: Solves thermodynamic states across 11 working fluids:
  - **Real Fluids**: Water/Steam ($\text{H}_2\text{O}$), R-22, R-134a, Ammonia ($\text{NH}_3$), and Propane ($\text{C}_3\text{H}_8$)
  - **Ideal Gases**: Air, $\text{CO}_2$, $\text{CO}$, $\text{H}_2\text{O}$ (gas), $\text{O}_2$, and $\text{N}_2$
  - Supports 14 independent property pairs for real fluids (`P & T`, `P & x`, `T & x`, `P & h`, `P & s`, `h & s`, `u & v`, `h & v`, `P & v`, `P & u`, `T & h`, `T & s`, `T & v`, `T & u`) and 10 pairs for ideal gases.
- **Primary & Transport Properties**: Computes $P$, $T$, $v$, $u$, $h$, $s$, quality $x$, saturation envelope bounds ($v_f, v_g, h_f, h_{fg}, h_g, s_f, s_g$), and Air isentropic reference values ($p_r, v_r$). Also calculates 14 thermophysical and transport properties: $c_p$, $c_v$, $k$, speed of sound $w$, volumetric expansivity $\alpha_v$, isothermal compressibility $\kappa_T$, dynamic viscosity $\mu$, kinematic viscosity $\nu$, thermal conductivity $\lambda$, Prandtl number $\text{Pr}$, thermal diffusivity $\alpha$, compressibility factor $Z$, Helmholtz energy $a$, and Gibbs function $g$.
- **Live Property Diagrams**: Plots the active state and any pinned cycle states across five diagram views:
  - $T\text{–}s$ diagram
  - $P\text{–}v$ (Textbook) with skewed axes labeled in actual $\text{bar}$ and $\text{m}^3/\text{kg}$ units, constant-temperature isotherms, and saturation tie-lines
  - $P\text{–}v$ (Linear)
  - $\log P\text{–}\log v$
  - $h\text{–}s$ (Mollier)
  - Includes a toggle between **Zoom: State** (auto-scaled around the active state) and **Full Dome**.
- **Cycle / Process State Logger**: Pin consecutive states (`+ Pin State` or `Ctrl + Enter`) to track $\Delta h$ and $\Delta s$ between process steps, overlay the cycle path on the diagrams, and export the table to `.csv`.
- **All 27 SI Reference Tables (`A-1` to `A-27`)**: Searchable table browser covering critical constants, saturation/superheated/compressed liquid tables, solids and liquids, specific heat polynomials, ideal gas tables, van der Waals and Redlich-Kwong constants, thermochemical formation properties, standard chemical exergy, and equilibrium constants ($\log_{10} K$). Clicking any row in an interactive fluid table loads that exact state directly into the State Fixer.
- **Z-Chart, 1D Interpolator & Unit Converter**: Includes a Lee-Kesler corresponding-states compressibility ($Z$) solver with a live $Z$ vs. $P_R$ chart, a quick 1D linear table interpolator, and a unit converter for pressure, temperature, specific energy, entropy, and specific volume.

## Getting Started & Offline Usage

There is nothing to install or compile.

1. Download `thermotables_offline.html` (or click **Save HTML** in the top bar of the app).
2. Open the file in any modern web browser.

### Installing as a Standalone App

- **Windows / macOS (Chrome or Edge)**: Open the HTML file in the browser, open the browser menu, and choose **Apps > Install this site as an app** to run it in its own window.
- **iPhone / iPad**: Open the **App Install** sheet in the top bar, copy the self-contained app link, paste it into **Safari**, and tap **Share > Add to Home Screen**. This lets it launch full-screen from your Home Screen without browser or Files toolbars, even in Airplane Mode.

## Numerical Methods & Correlations

- **Saturation & Two-Phase Dome**: Uses Clausius-Clapeyron ($\ln P$ vs. $T$) interpolation along the saturation curve and standard lever-rule mixing ($y = y_f + x(y_g - y_f)$) inside the two-phase dome.
- **Single-Phase & Inverse Solvers**: Uses 2D bilinear interpolation ($\ln P$ vs. linear $T$ in superheated vapor; linear $P$ vs. linear $T$ in compressed liquid) paired with bracketed 1D root-finding to solve implicit pairs such as $(P, h)$, $(P, s)$, $(h, s)$, $(u, v)$, and $(h, v)$.
- **Transport Properties**: Uses IAPWS-2008 (dynamic viscosity) and IAPWS-2011 (thermal conductivity) formulations for $\text{H}_2\text{O}$, Sutherland's law for ideal gases, and Chung corresponding-states correlations for refrigerants and hydrocarbons.
- **Compressibility Chart**: Evaluates $Z(P_R, T_R, \omega)$ via a 3-parameter Lee-Kesler / Soave-Redlich-Kwong correlation initialized with Table A-1 critical constants ($T_c, P_c$) and acentric factors ($\omega$).

## Keyboard Shortcuts & Tips

- `Alt + 1` / `Alt + 2` / `Alt + 3`: Switch between **State Fixer**, **All 27 Tables**, and **Z-Chart & Tools**
- `Ctrl + Enter` (or `Cmd + Enter`): Pin the current state to the cycle table
- **Click any property card**: Copies the raw numeric value directly to your clipboard

## Scope & Caveats

- Tabulated data follows standard SI engineering thermodynamics conventions (`Tables A-1` through `A-27`). Input and output unit conversions are included for common US customary units (`psia`, `°F`, `Btu/lbm`, `ft³/lbm`), while the raw reference table browser displays SI values.
- Psychrometric (moist air) mixtures are not currently included.
- Intended for coursework, homework verification, and exam reference. For production equipment design, verify values against primary NIST REFPROP or IAPWS standards.

## License

MIT
