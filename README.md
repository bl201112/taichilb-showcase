# TaichiLB — GPU-Accelerated Multiphase & Particle-Resolved LBM Showcase

**Baolin Han** · PhD Student in Fluid Mechanics · Department of Mechanics, School of Aeronautics and Astronautics, Sun Yat-sen University (Shenzhen, China)  
**Email:** `hanblin@mail2.sysu.edu.cn` · **Lab:** Multiscale Computational Mechanics Laboratory (MSCM Lab)

> **Note on Source Code:** This repository hosts public simulation demonstrations, validation benchmarks, and performance metrics for `TaichiLB` (independently architected and implemented in Python/Taichi). Core solver source code will be released upon publication of ongoing manuscripts, and is available to prospective academic collaborators upon request.

---

## 1. Research Overview

My doctoral research focuses on **gas–liquid–solid coupling** in free-surface and phase-field Lattice Boltzmann Methods (LBM), with emphasis on:
- **Moving-boundary conservation & coupling:** conservative mass and momentum transfer schemes (*cover/refill*), Momentum Exchange Method (MEM), Partially Saturated Cells (PSC), and Discrete Element Method (DEM).
- **Dynamic wetting & capillary physics:** contact-line dynamics ($\theta \in [30^\circ, 150^\circ]$), capillary bridges, and pore-scale gas–liquid displacement.
- **Wet granular rheology:** bridging pore-scale liquid-bridge mechanics to macroscopic constitutive behavior of unsaturated granular media.
- **GPU scientific computing:** Structure-of-Arrays (SoA) GPU LBM kernels in Taichi and Sim2Real transfer for granular flows.

---

## 2. Representative Simulations

### 2.1 3D Free-Surface LBM (Blender Renders)

| 3D Dam-Break Wave Impact & Splashing | 3D Capillary Rise in a Vertical Tube (`+9.35 mm`, `0.43%` vs. Young–Laplace) |
| :---: | :---: |
| ![3D Dam Break](assets/dambreak_3d.gif) | ![3D Capillary Rise](assets/capillary_3d_blender.png) |

### 2.2 Particle-Resolved Multiphase LBM–MEM–DEM (Ongoing Studies)

| 2D Free-Surface LBM–MEM–DEM: Preliminary Wet Granular Column Collapse | 2D Phase-Field LBM–MEM–DEM: Droplet Impact on Mobile Sand Bed ($\mathrm{We}=4.4, \theta=90^\circ$) |
| :---: | :---: |
| ![Wet Granular Collapse](assets/wet_collapse_2d.gif) | ![Droplet on Mobile Sand](assets/droplet_sand_2d.gif) |

### 2.3 Pore-Scale Free-Surface LBM: Gas–Liquid Displacement in Porous Media

<p align="center">
  <img src="assets/displacement_5x5.png" width="72%" alt="5x5 Porous Media Displacement Matrix" />
</p>

*Transition from compact invasion (blue) to preferential channeling (green) and viscous fingering (red) across 5 porosities ($\phi \in [0.458, 0.695]$) and 30 driving pressure differences. First-author manuscript currently under review at **International Journal of Multiphase Flow**.*

---

## 3. Solver Architecture & Reproducible GPU Performance

`TaichiLB` is built in Python/Taichi with Structure-of-Arrays (SoA) GPU memory layouts, supporting D2Q9 / D3Q19 / D3Q27 lattices, BGK / MRT / Smagorinsky-LES collision operators, Free-Surface (VOF) and Allen–Cahn Phase-Field models, and MEM/PSC–DEM particle coupling.

| Benchmark Case | Lattice | Grid Resolution | Precision | Hardware | Measured Throughput |
| :--- | :---: | :---: | :---: | :--- | :---: |
| 2D Single-Phase LBM | D2Q9 | $512 \times 512$ | FP32 | Single NVIDIA RTX 2060 | **~773 MLUPS** |
| 3D Single-Phase LBM | D3Q19 | $128 \times 128 \times 128$ | FP32 | Single NVIDIA RTX 2060 | **~106 MLUPS** |

---

## 4. Selected Publications & Presentations

1. **B. Han**, G. Yang\*, L. Fei, B. Dai, Q. Yao, Q. Li, and H. Yu. *"From compact invasion to viscous fingering in porous media: porosity-dependent scaling of displacement efficiency and morphology."* **International Journal of Multiphase Flow** (Under review).
2. K. Wang, **B. Han**, H. Peng, and Z.-C. Hu\* (2024). *"Influence of resonator length and temperature configuration on the performance of a supercritical $\mathrm{CO}_2$ thermoacoustic engine."* **Applied Thermal Engineering**, 250, 123462. [DOI: 10.1016/j.applthermaleng.2024.123462](https://doi.org/10.1016/j.applthermaleng.2024.123462)
3. **Oral Presentation (15 min):** *"Lattice Boltzmann simulations of gas–liquid displacement in porous media and scaling laws for invasion morphology,"* 14th National Symposium on the Lattice Boltzmann Method and Its Applications, Wuhan, China (25 Oct 2026).
