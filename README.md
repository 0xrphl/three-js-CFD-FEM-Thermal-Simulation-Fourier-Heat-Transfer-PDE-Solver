# 🔥 CFD/FEM Thermal Simulation — Fourier Heat Transfer 3D PDE Solver

[![React](https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black)](https://react.dev/)
[![Three.js](https://img.shields.io/badge/Three.js-WebGL-black?logo=three.js)](https://threejs.org/)
[![React Three Fiber](https://img.shields.io/badge/React_Three_Fiber-8.17-white?logo=react)](https://docs.pmnd.rs/react-three-fiber/)
[![KaTeX](https://img.shields.io/badge/KaTeX-LaTeX_PDE-007A5A?logo=latex)](https://katex.org/)
[![Live Demo](https://img.shields.io/badge/▶_Live_Simulation-0xraphael.com-FF6F00)](https://0xraphael.com/college/heat-transfer)

🌐 *Español: Lee la documentación en español en [README.es.md](README.es.md).*

🚀 **Live Interactive WebGL Simulation:** [https://0xraphael.com/college/heat-transfer](https://0xraphael.com/college/heat-transfer)

---

## 📊 Visual Showcase

| Case A — Solid Insulating Cube (Embedded Heater) | Case B — Hollow Refractory Furnace (Shell + Cavity) |
| :---: | :---: |
| ![Solid Cube Mode](docs/images/heat-transfer-solid-cube.jpg) | ![Hollow Furnace Mode](docs/images/heat-transfer-furnace.jpg) |

---

## 🔬 Overview

An interactive 3D WebGL computational heat transfer solver built with **React**, **Three.js / React Three Fiber**, **Web Workers**, **KaTeX**, and **Leva**. It integrates the general three-dimensional **Fourier heat conduction Partial Differential Equation (PDE)** in real time on a finite-difference grid up to $40^3$ ($64{,}000$ volumetric voxels) off the main UI thread:

$$\frac{\partial T}{\partial t} = \nabla \cdot \left(\kappa(\mathbf{x})\,\nabla T\right) + \frac{\dot{q}(\mathbf{x})}{\rho c_p}$$

At steady state ($\partial T/\partial t \to 0$), the solver converges to the exact **Poisson energy balance** ($\dot{Q}_{\text{in}} = \dot{Q}_{\text{out}}$ across all 6 Dirichlet boundary faces).

---

## ✨ Key Engineering Features

- **Dual Physical Regimes:**
  1. **🧱 Case A — Solid Cube:** Homogeneous insulating medium (*Ceramic fiber blanket, Mineral wool, Insulating firebrick, Refractory brick, Fused silica, Concrete*) with a spherical volumetric heat source $\dot{q}$ and isothermal Dirichlet walls $T_{\text{wall}}$.
  2. **🔥 Case B — Hollow Furnace:** Composite domain with outer refractory shell thickness $D$ and configurable interior cavity effective conductivity $k_{\text{eff}} = \text{Nu}\cdot k_{\text{fluid}}$ (*Still air, Air + natural convection, Air + hot-furnace radiation, Argon, Vacuum*).
- **Volumetric GLSL Ray-Marching:** Custom 3D texture ray-marcher with live **X-axis clip plane**, **isothermal contour bands**, **MIP (Maximum Intensity Projection)** mode, gamma contrast, and density transfer controls.
- **Inverse Calibration Solver:** Dedicated `🎯 Solve q for target` button that solves for the exact heater wattage $q$ required to achieve any target core temperature ($100\text{–}1200\,^\circ\text{C}$).
- **Off-Thread Web Worker Physics (`solverWorker.js`):** Explicit finite-difference time-stepping with automatic CFL stability enforcement running asynchronously inside a dedicated Web Worker for locked 60 FPS rendering.
- **Live Analytical Derivation Panel (`KaTeX`):** Real-time LaTeX mathematical derivation of separation of variables, triple Fourier sine eigenvalues $\lambda_{nmp} = \pi^2(n^2+m^2+p^2)/L^2$, thermal time constant $\tau = L^2/(3\pi^2 K)$, and boundary heat-flux verification.

---

## 🗂 Project Structure

```text
├── docs/images/             # Solid Cube & Hollow Furnace simulation screenshots
├── public/                  # Static favicon & public assets
├── src/
│   ├── HeatTransferSim.jsx  # Main UI, HUD telemetry, Leva physics & visual controls
│   ├── CubeScene.jsx        # Three.js / R3F volumetric 3D ray-marched cube & clip planes
│   ├── solverWorker.js      # Dedicated Web Worker 3D finite-difference PDE & inverse solver
│   ├── DerivationPanel.jsx  # Live KaTeX PDE mathematical derivation & Fourier analysis
│   ├── derivation.js        # Parametric symbolic/numerical PDE derivation builder
│   ├── colormap.js          # Scientific thermal colormaps
│   └── main.jsx             # Standalone React 18 entry point
├── index.html
├── package.json
└── vite.config.js
```

---

## 🚀 Quick Start

```bash
git clone https://github.com/0xrphl/three-js-CFD-FEM-Thermal-Simulation-Fourier-Heat-Transfer-PDE-Solver.git
cd three-js-CFD-FEM-Thermal-Simulation-Fourier-Heat-Transfer-PDE-Solver
npm install
npm run dev
```

Build for production:
```bash
npm run build
npm run preview
```

---

## 👤 Author

**Raphael Rueda (`0xraphael`)** — [0xraphael.com](https://0xraphael.com) · [GitHub `@0xrphl`](https://github.com/0xrphl)
