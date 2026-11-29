# ThermoTables Pro — Offline SI Property Tables & State Fixer

A zero-dependency, 100% offline Progressive Web App (PWA) built in pure HTML, CSS, and JavaScript that replaces manual textbook interpolation across **all 27 standard SI thermodynamic reference tables (Tables A-1 through A-27)** with an interactive two-property state solver, live SVG phase diagrams, and a generalized compressibility ($Z$-chart) engine.

**Live Demo:** [https://cheeseinatorog.github.io/ThermoTables-Pro/](https://cheeseinatorog.github.io/ThermoTables-Pro/)

<!-- Uncomment after uploading screenshots to docs/
![ThermoTables Pro State Fixer and T-s Diagram](docs/state_fixer_preview.png)
-->

---

## Why I Built This

Solving Rankine, Brayton, and vapor-compression refrigeration problems by hand requires repetitive double-interpolation across saturation, superheated, and compressed-liquid tables—especially when states are defined by non-standard pairs like $(P, h)$, $(P, s)$, $(h, s)$, or $(u, v)$. **ThermoTables Pro** packages the complete SI reference set and numerical solvers into a single self-contained HTML file that runs offline on Windows desktops and iOS devices (via Safari "Add to Home Screen").

---

## Key Engineering Features

* **Two-Property State Fixer (11 Working Fluids):**
  * **Real Fluids:** Water/Steam ($\text{H}_2\text{O}$), R-22, R-134a, Ammonia ($\text{NH}_3$), and Propane ($\text{C}_3\text{H}_8$) across **14 independent property pairs** (`P-T`, `P-x`, `T-x`, `P-h`, `P-s`, `h-s`, `u-v`, `h-v`, `P-v`, `P-u`, `T-h`, `T-s`, `T-v`, `T-u`).
  * **Ideal Gases:** Air, $\text{CO}_2$, $\text{CO}$, $\text{H}_2\text{O}$ vapor, $\text{O}_2$, and $\text{N}_2$ with temperature-dependent specific heats and relative pressure/volume ($p_r$, $v_r$) tracking.
  * Automatically detects phase regions (Compressed Liquid, Two-Phase Mixture with vapor quality $x$, Superheated Vapor, and Supercritical Fluid) and flags dependent pairs inside the saturation dome.
* **Extended Thermophysical & Transport Property Engine:**
  * Computes isobaric/isochoric heat capacities ($c_p$, $c_v$), specific heat ratio ($k = c_p/c_v$), acoustic speed ($w$), volume expansivity ($\alpha_v$), isothermal compressibility ($\kappa_T$), compressibility factor ($Z$), Helmholtz energy ($a$), and Gibbs function ($g$).
  * Implements **IAPWS-2008** dynamic viscosity ($\mu$) and **IAPWS-2011** thermal conductivity ($\lambda$) formulations for water, plus Sutherland correlations for gases, yielding kinematic viscosity ($\nu$), Prandtl number ($\text{Pr}$), and thermal diffusivity ($\alpha$).
* **Interactive SVG Phase Diagrams:**
  * Real-time plotting on **$T\text{–}s$**, **Textbook-Scaled $P\text{–}v$** (with constant-temperature isotherms and $v_f/v_g$ guides), **Linear $P\text{–}v$**, **$\log P\text{–}\log v$**, and **$h\text{–}s$ (Mollier)** diagrams with local-state auto-zoom and full-dome views.
* **Cycle State Pinner & CSV Export:**
  * Pin sequential states for Rankine, Brayton, or refrigeration cycles, overlay the cycle path directly on the live diagram, inspect step-by-step $\Delta h$ and $\Delta s$, and export states to CSV.
* **Complete 27-Table Interactive Catalog (A-1 – A-27):**
  * Searchable SI tables covering critical constants, saturation/superheated/compressed tables, solid-vapor sublimation, solids/liquids ($c_p, \rho, \kappa$), ideal gas polynomials, van der Waals / Redlich–Kwong constants, thermochemical formation/heating values, chemical exergy, and equilibrium constants ($\log_{10} K$). Clicking any state row loads it straight into the solver.
* **Real-Gas Compressibility ($Z$-Chart) & Auxiliary Tools:**
  * Live **Lee–Kesler / Soave–Redlich–Kwong (SRK)** corresponding-states solver for 15 gases solving $(P, T)$, $(P, v)$, or $(T, v)$ with an interactive $Z$ vs. $P_R$ chart, plus a 1D linear interpolator and engineering unit converter.

---

## Numerical Methodology

| Region / Task | Numerical Method Implemented |
| :--- | :--- |
| Saturation Envelope | Clausius–Clapeyron log-linear interpolation ($\ln P_{\text{sat}}$ vs. $T$) + lever rule $y = y_f + x(y_g - y_f)$ |
| Superheated Vapor | 2D bilinear interpolation across $(\ln P, T)$ with $Pv$ interpolation for specific volume accuracy |
| Compressed Liquid | 2D bilinear interpolation on Table A-5 (Water) or saturated-liquid enthalpy correction $h \approx h_f(T) + v_f(T)[P - P_{\text{sat}}(T)]$ |
| Implicit Pairs (`P-h`, `P-s`, `h-s`, `u-v`, `h-v`) | Bracketed 1D bisection root-finding (`solve1D`) with convergence tolerance $10^{-6}$ |
| Real-Gas Compressibility ($Z$) | Cubic SRK equation of state solved via Newton–Raphson across acentric factor $\omega$ |

---

## Quick Start & Offline Installation

No build step, server, or external libraries are required:

1. **Web:** Open the [GitHub Pages Live App](https://cheeseinatorog.github.io/ThermoTables-Pro/).
2. **Local Desktop:** Clone or download `index.html` and open it directly in Chrome, Edge, or Firefox (supports install-as-app mode).
3. **iOS Offline App:** Open the link in Safari $\rightarrow$ **Share** $\rightarrow$ **Add to Home Screen** (or use the built-in **App Install** guide in the top bar).

---

## Tech Stack

* **Languages:** HTML5, CSS3 (adaptive Light/Dark tokens & responsive iOS tab bar), Vanilla ES6 JavaScript
* **Graphics:** Native dynamic SVG generation (zero external charting libraries)
* **Architecture:** Single-file standalone PWA with embedded Web App Manifest and `localStorage` persistence
