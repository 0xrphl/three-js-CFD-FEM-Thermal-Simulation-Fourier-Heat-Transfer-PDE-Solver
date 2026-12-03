# 🔥 Simulación Térmica CFD/FEM — Solver 3D de la EDP de Transferencia de Calor de Fourier

🌐 *English version available in [README.md](README.md).*

🚀 **Simulación WebGL Interactiva en Vivo:** [https://0xraphael.com/college/heat-transfer](https://0xraphael.com/college/heat-transfer)

| Caso A — Cubo Sólido Aislante | Caso B — Horno Refractario Hueco |
| :---: | :---: |
| ![Cubo Sólido](docs/images/heat-transfer-solid-cube.jpg) | ![Horno Hueco](docs/images/heat-transfer-furnace.jpg) |

---

## 🔬 Descripción Técnica

Simulador térmico computacional 3D en tiempo real construido con **React 18**, **Three.js / React Three Fiber**, **Web Workers**, **KaTeX** y **Leva**. Resuelve la ecuación diferencial parcial (EDP) general de conducción de calor de Fourier sobre una malla de diferencias finitas de hasta $40^3$ nodos:

$$\frac{\partial T}{\partial t} = \nabla \cdot \left(\kappa(\mathbf{x})\,\nabla T\right) + \frac{\dot{q}(\mathbf{x})}{\rho c_p}$$

- **Dos modos físicos:** Cubo sólido aislante con fuente volumétrica embebida y Horno hueco con paredes refractarias configurables y cavidad interior (*aire quieto, convección natural, radiación térmica, argón o vacío*).
- **Renderizado volumétrico 3D:** Ray-marching WebGL con plano de corte interactivo, bandas isotérmicas, proyección de máxima intensidad (MIP) y balance energético $\dot{Q}_{\text{in}} = \dot{Q}_{\text{out}}$.
- **Panel matemático KaTeX:** Derivación analítica completa con autovalores de Fourier $\lambda_{nmp}$ y constante de tiempo térmica $\tau = L^2/(3\pi^2 K)$.

## 🚀 Ejecución Local

```bash
npm install
npm run dev
```
