# Modelling Lightning-Land Interaction and Feasibility of Energy Harvesting

**Author:** Godfred Ablosu  
**Institution:** Kwame Nkrumah University of Science and Technology (KNUST)  
**Degree:** BSc Physics (Applied Mathematics Option) — First Class Honours (2026)

---

## 📌 Overview
This repository presents my final-year undergraduate thesis investigating **lightning-land interactions** and evaluating the **technical and physical feasibility of harvesting energy from lightning strikes**. The work combines computational physics modeling with quantitative analysis of energy dissipation, capture mechanisms, and real-world system constraints.

> **Status:** Thesis defended (August 2026). Full report, simulation scripts, and key figures will be organized below as they are cleaned for public release.

---

## 🎯 Research Objectives
1. Model the physical interaction between lightning discharge events and terrestrial surfaces (ground/land properties).
2. Estimate the energy budget and spatial/temporal distribution associated with lightning-land coupling.
3. Evaluate the engineering and physical feasibility of harvesting, conditioning, and storing lightning energy.
4. Identify key technical bottlenecks and design constraints limiting practical deployment.

---

## 🛠️ Tools & Methodology
* **Conceptual 3D Modeling:** Blender v5.2
* **Mesh Generation:** Gmsh
* **Multiphysics & FEA Simulation:** Elmer Multiphysics (`ElmerGUI`, UMFPack direct solver, custom `MATC` functions)
* **Visual Post-Processing & Data Extraction:** ParaView
* **Data Analysis & Plotting:** Python v3.14 (`Pandas`, `NumPy`, `Matplotlib`)
* **Documentation & Typesetting:** LaTeX

---

## 📊 Key Results & Highlights
* **Idealized Linear Baseline:** Peak potential of **10.2 MV** at the coil locus with a theoretical upper-bound yield of **149.7 MJ** (assuming a 50 Ω load over 100 μs).
* **Non-Linear Ionized Soil Reality:** Dielectric breakdown ($E_c = 300\text{ kV/m}$) clips the peak potential to **1.08 MV**, reducing the realistic harvestable energy yield to **1.92 MJ** (a **98.7%** reduction).
* **Engineering Takeaway:** Soil ionization acts as an intrinsic energy-dampening layer, establishing **1.92 MJ** as a physically grounded baseline for sizing future inductive coils and high-voltage capacitors.

## 📂 Repository Structure
```text
lightning-energy-harvesting-thesis/
├── docs/                  # Thesis PDF, presentation slides, or summary brief
├── simulations/           # Model files, meshes, and parameter scripts
├── src/                   # Python analysis and plotting scripts
├── figures/               # Key plots, diagrams, and simulation visualizations
└── README.md
