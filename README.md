# Research Summary — Gas–Liquid–Solid Coupling · Multiphase LBM · Wet Granular Rheology · HPC

**Baolin Han** · PhD student in fluid mechanics, Sun Yat-sen University · `hanblin@mail2.sysu.edu.cn`  
Advised by Prof. Qinghe Yao and Assoc. Prof. Gengchao Yang

> **Live Webpage (with HD 3D videos):** [https://bl201112.github.io/taichilb-showcase/](https://bl201112.github.io/taichilb-showcase/)

---

## 1. How does pore structure affect gas-driven liquid displacement?

**Higher porosity allowed air to spread laterally and displace more water before breakthrough.** I used a free-surface lattice Boltzmann method (LBM) to simulate air injection into 2D packings of circular grains.

I tested five porosities (0.458–0.695) and 30 pressure differences (1–30 kPa). For each combination, I averaged the results over five independent packings.

As the capillary number increased, a compact front gave way to preferential channels and then viscous fingers (Fig. 1). Air reached the outlet sooner and displaced less water. I developed empirical scaling laws relating displacement efficiency and the fractal dimension of the invaded region to capillary number and porosity.

*First-author manuscript under review at the **International Journal of Multiphase Flow**.*

<p align="center">
  <img src="assets/displacement_5x5.png" width="72%" alt="Selected patterns at breakthrough" />
</p>
<p align="center"><em><b>Fig. 1</b> Selected patterns at breakthrough. Pressure increases from left to right. Porosity decreases from top to bottom.</em></p>

---

## 2. From liquid bridges to wet granular flows (3D Results)

I developed `TaichiLB`, a GPU framework for 2D and 3D simulations in Python and Taichi. It couples free-surface or Allen–Cahn phase-field LBM with the discrete element method (DEM). I use the 3D free-surface solver to study how capillary forces draw grains together and how wet grains spread after release (Fig. 2).

| (a) Dam break (3D): wave impact and splashing | (b) Capillary rise (3D): 9.38 mm vs. 9.34 mm Young–Laplace (0.43%) |
| :---: | :---: |
| ![3D Dam Break](assets/dambreak_3d.gif) | ![3D Capillary Rise](assets/capillary_3d.gif) |

| (c) Wet granular column collapse (3D): t = 0.24 s, 2,198 grains, 4% water ratio | (d) 3D Wetting validation vs. spherical-cap theory (30°–150°) |
| :---: | :---: |
| ![3D Wet Granular Column Collapse](assets/wet_column_3d.png) | ![3D Wetting Validation](assets/theory_comparison.png) |

| (e) Liquid bridge coalescence (3D): Step 300 | Step 500 | Step 2,500 |
| :---: | :---: | :---: |
| ![Step 300](assets/triplet_300.png) | ![Step 500](assets/triplet_500.png) | ![Step 2500](assets/triplet_2500.png) |

| (f) 3D Two-sphere liquid bridge cross-section | 3D Two-sphere capillary force vs. Young–Laplace & exp. |
| :---: | :---: |
| ![3D Bridge Section](assets/bridge_2p_section.png) | ![3D Capillary Force](assets/bridge_2p_3d.png) |

| (g) 3D Single-sphere settling process | 3D Single-sphere settling velocity vs. PIV (Re = 1.5–31.9) |
| :---: | :---: |
| ![3D Settling Process](assets/settling_3d_process.png) | ![3D Settling Result](assets/settling_3d_result.png) |

---

## 3. Additional 2D Multiphase & Particle-Resolved Animations

| 2D Wet granular column collapse | Droplet impact on mobile sand bed (We = 4.4, θ = 90°) | Three-particle self-assembly |
| :---: | :---: | :---: |
| ![2D Wet Collapse](assets/wet_collapse_2d.gif) | ![Droplet on Mobile Sand](assets/droplet_sand_2d.gif) | ![Three-Particle Self-Assembly](assets/three_particle_assembly.gif) |

| Single-particle two-phase settling | Dynamic wetting (θ = 30°) | Dynamic wetting (θ = 150°) |
| :---: | :---: | :---: |
| ![Single-Particle Settling](assets/single_particle_settling.gif) | ![Wetting 30 deg](assets/wetting_30deg.gif) | ![Wetting 150 deg](assets/wetting_150deg.gif) |

---

## 4. Proposed research visit (Sep 2027 – Aug 2028)

**How can we achieve stable and mass-conserving simulations of gas–liquid–solid flows with multiple moving particles?** My current research focuses on addressing numerical instabilities and liquid mass conservation errors arising from the interaction of moving particles with evolving gas–liquid interfaces, particularly in densely packed granular systems where liquid bridges, moving contact lines, and complex particle interactions coexist.

I am particularly interested in advancing the theoretical foundations and numerical formulations of three-phase LBM, including free-surface and phase-field approaches, conservative moving-boundary treatments, and accurate hydrodynamic and capillary force evaluation. I also aim to explore high-performance GPU computing, with an emphasis on memory-efficient data structures, parallel algorithms, and scalable particle-resolved simulations of complex multiphase flows.

I would welcome the opportunity to develop a research project together that builds on these shared interests and contributes to your group's ongoing research during a proposed 12-month visit supported by the China Scholarship Council (CSC).

---

## 5. Reproducible GPU Performance & Selected Publications

| Benchmark | Lattice | Grid Size | Precision | Hardware | Measured Throughput |
| :--- | :---: | :---: | :---: | :--- | :---: |
| 2D Single-Phase LBM | D2Q9 | 512 × 512 | FP32 | Single NVIDIA RTX 2060 | **~773 MLUPS** |
| 3D Single-Phase LBM | D3Q19 | 128 × 128 × 128 | FP32 | Single NVIDIA RTX 2060 | **~106 MLUPS** |

1. **B. Han**, G. Yang\*, L. Fei, B. Dai, Q. Yao, Q. Li, and H. Yu. *"From compact invasion to viscous fingering in porous media: porosity-dependent scaling of displacement efficiency and morphology."* **International Journal of Multiphase Flow** (Under review).
2. K. Wang, **B. Han**, H. Peng, and Z.-C. Hu\* (2024). *"Influence of resonator length and temperature configuration on the performance of a supercritical CO2 thermoacoustic engine."* **Applied Thermal Engineering**, 250, 123462. [doi.org/10.1016/j.applthermaleng.2024.123462](https://doi.org/10.1016/j.applthermaleng.2024.123462)
3. **Oral presentation (15 minutes):** *"Lattice Boltzmann simulations of gas–liquid displacement in porous media and scaling laws for invasion morphology,"* 14th National Symposium on the Lattice Boltzmann Method and Its Applications, Wuhan, China (25 Oct 2026).
