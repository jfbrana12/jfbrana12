<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg" />
  <img alt="Juan Fernández Braña — Theoretical & Computational Chemistry" src="./assets/banner-dark.svg" width="100%" />
</picture>

<br />

[![University of Oviedo](https://img.shields.io/badge/University_of_Oviedo-M.Sc._TCCM-4f46e5?style=flat-square&logo=academia&logoColor=white)](https://www.uniovi.es/)
[![Google Antigravity for Science](https://img.shields.io/badge/Google_Antigravity-Science_Program-4285F4?style=flat-square&logo=google&logoColor=white)](https://antigravity.google/use-cases/science)
[![Research Focus](https://img.shields.io/badge/Focus-QCT_%C2%B7_Electronic_Structure_%C2%B7_HPC-0284c7?style=flat-square)](#current-research--masters-thesis-tfm)
[![Location](https://img.shields.io/badge/Asturias-Spain-334155?style=flat-square&logo=googlemaps&logoColor=white)](#academic-background)
<br />
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Juan_Fern%C3%A1ndez_Bra%C3%B1a-0A66C2?style=flat-square&logo=data%3Aimage%2Fsvg%2Bxml%3Bbase64%2CPHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCIgZmlsbD0id2hpdGUiPjxwYXRoIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDAxLTIuMDYzLTIuMDY1IDIuMDY0IDIuMDY0IDAgMTEyLjA2MyAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyMiAwaC4wMDN6Ii8%2BPC9zdmc%2B)](https://www.linkedin.com/in/juan-fern%C3%A1ndez-bra%C3%B1a-a6b972336/)
[![ORCID](https://img.shields.io/badge/ORCID-0009--0001--1157--8938-A6CE39?style=flat-square&logo=orcid&logoColor=white)](https://orcid.org/0009-0001-1157-8938)
[![Email](https://img.shields.io/badge/Contact-j.fbrana12%40gmail.com-c026d3?style=flat-square&logo=gmail&logoColor=white)](mailto:j.fbrana12@gmail.com)

</div>

---

### About Me

I am a **Theoretical & Computational Chemistry** graduate student pursuing the European interuniversity **M.Sc. in Theoretical Chemistry and Computational Modelling (TCCM)** at the **University of Oviedo**, following a **Bilingual B.Sc. in Chemistry**.

My work sits at the intersection of **quantum electronic structure theory**, **real-space quantum chemical topology (QCT)**, and **scientific software engineering** — ranging from first-principles numerical implementations in **C** and **Fortran** to multi-engine **Python** computational chemistry platforms and automated HPC workflows.

---

### Current Research — Master's Thesis (TFM)

> **Exhaustive Spatial Sampling, Electronic Correlation Effects, and Quantum Chemical Topology of the Exchange-Correlation Potential $V_{xc}(\mathbf{r})$ across the Chemical Bonding Spectrum**  
> *Department of Physical and Analytical Chemistry, University of Oviedo · QCT / IQA Ecosystem (`Promolden`)*  
> *Selected for the [**Google Antigravity for Science Program**](https://antigravity.google/use-cases/science)*

While Bader's QTAIM ($`\rho(\mathbf{r})`$) and the Molecular Electrostatic Potential ($`V_{\text{mep}}(\mathbf{r})`$) are classic real-space descriptors, they do not directly resolve two-body quantum exchange-correlation energetics. My thesis investigates the full 3D topology of the scalar exchange-correlation potential derived from the second-order reduced density matrix (2-RDM):

$$
V_{xc}(\mathbf{r}) = \int \frac{\rho_{xc}(\mathbf{r}, \mathbf{r}_2)}{|\mathbf{r} - \mathbf{r}_2|}\,\mathrm{d}\mathbf{r}_2
$$

- **Real-Space Covalent Channels**: Mapping critical points — $(3,-3)$ attractors, $(3,-1)$ bond critical points, non-nuclear maxima (NNMs), and zero-flux basins — to connect $V_{xc}(\mathbf{r})$ with **Interacting Quantum Atoms (IQA)** exchange channels ($V_{xc}^{AB}$) and the **Ehrenfest force field** ($\mathbf{F}_{xc}$).
- **Electronic Correlation & Bonding Regimes**: Systematic comparison of **HF**, **KS-DFT**, exact **2-RDM multiconfigurational wavefunctions (CASSCF / MRCI)**, and **RDMFT / Natural Orbital Functionals** across covalent, polar, charge-shift ($\text{F}_2$, $\text{H}_2\text{O}_2$), ionic ($\text{LiF}$), metallic/NNM ($\text{C}_2$, $\text{Li}_n$), multicentric, and non-covalent (`S66` / `IONIC-HB`) complexes.
- **Algorithmic & HPC Workflows**: Multiresolution bisection spatial sampling (`CRITVXC`) with Poincaré–Hopf topological verification and hybrid **3D Tricubic Interpolation (TIM) + analytical Newton–Raphson refinement** in **Promolden** (Fortran/OpenMP), coupled with **ORCA 6**, **GAMESS-US**, **Molpro**, and reproducible Python analysis pipelines.
- **Google Antigravity for Science Program**: M.Sc. thesis project selected among **10,000 scientists worldwide**, providing top-tier access to Google's frontier models at no cost to accelerate theoretical research, scientific software engineering, and automated computational workflows.

---

### Featured Projects

#### 1. [QuantumSuite Pro](https://github.com/jfbrana12/QuantumSuite) &nbsp; ![Status](https://img.shields.io/badge/Private-Active_Development-6366f1?style=flat-square&logo=github&logoColor=white) ![Python](https://img.shields.io/badge/Python-3.10--3.13-3776AB?style=flat-square&logo=python&logoColor=white) ![Engines](https://img.shields.io/badge/Engines-21_Integrated-0284c7?style=flat-square) ![Tests](https://img.shields.io/badge/Pytest-750%2B_Tests-16a34a?style=flat-square&logo=pytest&logoColor=white)

*Co-Founder & Lead Systems Architect (co-developed with Jaime Prieto Sanzo)*

A cross-platform computational chemistry workbench (web workspace + headless CLI `qs.py`) built with a decoupled MVC architecture to unify molecular *ab initio*, DFT, multireference, solid-state, spectroscopy, and QTAIM topology workflows under a single interface.

- **21 Integrated Engines**: Hardened native parsers, diagnostics, and builders across **ORCA 5/6, Gaussian 09/16, AMS/ADF, Q-Chem, Psi4, NWChem, TURBOMOLE, GAMESS-US, PySCF 2.x**, plus **OpenMolcas, Molpro, Newton-X, Quantum ESPRESSO, VASP, CP2K, Siesta, xTB, MOPAC, FEFF, Promolden, AIMAll, and Critic2**.
- **Universal I/O & Bidirectional Translation**: `O(1)` content-addressed dialect sniffer, 20+ declarative input/output grammars, and cross-engine conversion (including standalone runnable **PySCF 2.x** script synthesis).
- **Multimodal Spectroscopy & PES**: Automated **IR, Raman, UV-Vis, length-gauge ECD, 1D/2D NMR** (COSY, NOESY, HSQC), **XANES & EXAFS** (radial Fourier transforms), **3D Potential Energy Surfaces & Conical Intersections (MECI)**, ASE crystal/2D materials builder, and Schoenflies 3D point-group symmetry detection.
- **HPC Orchestration & Engineering Rigor**: Native **SLURM / PBS / SGE / LSF** + Dual-Pane SFTP cluster dispatch, detached local execution across 10 engines, CI/CD, `ruff`, and 750+ automated unit, integration, and fuzz-hardened tests.
- **Repository**: [`github.com/jfbrana12/QuantumSuite`](https://github.com/jfbrana12/QuantumSuite) *(Private repository while under active development — academic demo available upon request).*

---

#### 2. [ksdft-c — Kohn-Sham DFT & Hartree-Fock from Scratch in C](https://github.com/jfbrana12/ksdft-c) &nbsp; ![Status](https://img.shields.io/badge/Private-Completed-475569?style=flat-square&logo=github&logoColor=white) ![C11](https://img.shields.io/badge/C11-Zero_Dependencies-00599C?style=flat-square&logo=c&logoColor=white)

*Sole Author · TCCM M2 Computational Methods Module (University of Groningen)*

A self-contained **C11** electronic structure code implementing closed-shell **Hartree-Fock (HF)** and **Kohn-Sham Density Functional Theory (LDA / Slater + VWN5)** entirely from first principles, linking only against the standard C math library (`-lm`).

- **Analytical Molecular Integrals**: Closed-form 1-electron ($S$, $T$, $V$ via the zeroth-order Boys function $F_0$) and 2-electron repulsion integrals (8-fold permutation symmetry) over contracted $s$-type Gaussian basis functions.
- **Linear Algebra & SCF Driver**: Custom Jacobi symmetric eigensolver, Löwdin symmetric orthogonalization ($S^{-1/2}$), and density-damped HF / KS-DFT SCF loops converged to $\max|\Delta P| < 10^{-6}\text{ a.u.}$
- **Molecular Numerical Quadrature**: Real-space integration grid combining **Mura–Knowles** radial shells, **266-point Lebedev** angular quadrature, and **Becke** atomic partitioning for exact SVWN5 exchange-correlation potentials and energies.
- **Verification**: Benchmarked across 8 test molecules ($\text{H}_2$, $\text{HeH}^+$, $\text{H}_4$, $\text{H}_6$, $\text{He}_8$, $\text{Be}_2\text{H}_4$, $\text{Li}_4\text{H}_4$) matching reference total energies and numerical electron counts ($\int \rho(\mathbf{r})\,\mathrm{d}\mathbf{r}$).
- **Repository**: [`github.com/jfbrana12/ksdft-c`](https://github.com/jfbrana12/ksdft-c) *(Currently private — coursework implementation).*

---

### Previous Research

- **Spin-Crossover Nanomaterials (B.Sc. Thesis & Congress Abstract, 2025–2026)** — <em>Size-Dependent Cooperativity and Hysteresis Broadening in &#91;Fe(Htrz)<sub>2</sub>(trz)&#93;(BF<sub>4</sub>) Nanoparticles</em> (Dept. of Organic & Inorganic Chemistry, University of Oviedo; Grade: 9/10; abstract submitted to *MultiChem PhD Multidisciplinary Chemical Congress / RSEQ Asturias 2026*). Controlled nanoscale particle synthesis via reverse micelles, IR and DSC characterization, demonstrating a **10 °C broadening of the thermal hysteresis loop** toward bistable molecular memory devices.

---

### Computational Stack & Scientific Toolbox

| Domain | Technologies & Software |
| :--- | :--- |
| **Languages** | `Python` · `C (C11)` · `Fortran (F77/F90/OpenMP)` · `Bash` · `LaTeX` |
| **Scientific Python** | `NumPy` · `SciPy` · `PySCF` · `RDKit` · `ASE` · `Plotly` · `Matplotlib` · `Streamlit` · `Pytest` |
| **Electronic Structure** | `ORCA` · `Gaussian` · `GAMESS-US` · `Molpro` · `OpenMolcas` · `PySCF` · `xTB` |
| **Topology & Visualization** | `Promolden` (QTAIM / IQA / $V_{xc}$) · `AIMAll` · `Critic2` · `VMD` · `Molden` · `Gnuplot` |
| **HPC & Dev Tooling** | `Linux` · `SSH / SFTP` · `SLURM / PBS` · `Git` · `GitHub Actions` · `Ruff` · `uv` |

---

### Academic Background

| Period | Degree / Program | Institution | Highlights |
| :--- | :--- | :--- | :--- |
| **2025 – 2027** | **M.Sc. in Theoretical Chemistry and Computational Modelling (TCCM)** | University of Oviedo *(European Interuniversity Master's)* | Intensive modules across the TCCM consortium (incl. University of Groningen); M.Sc. Thesis on $V_{xc}(\mathbf{r})$ QCT — **selected for the Google Antigravity for Science Program** |
| **2021 – 2025** | **B.Sc. in Chemistry (Bilingual English / Spanish)** | University of Oviedo | Thesis on Spin-Crossover Nanoparticles (9/10); *Matrícula de Honor* in Biochemistry & Toxicology |

**Languages**: Spanish *(Native)* · English *(Advanced — bilingual B.Sc. & academic year in Ireland)* · German *(Working knowledge)*

---

<div align="center">

<sub>Open to research collaborations in <b>Quantum Chemical Topology</b>, <b>Electronic Structure Methods</b>, and <b>Scientific Software Engineering</b>.</sub><br />
<sub>📫 <a href="mailto:j.fbrana12@gmail.com">j.fbrana12@gmail.com</a> &nbsp;·&nbsp; <a href="https://www.linkedin.com/in/juan-fern%C3%A1ndez-bra%C3%B1a-a6b972336/">LinkedIn</a> &nbsp;·&nbsp; <a href="https://orcid.org/0009-0001-1157-8938">ORCID</a></sub>

</div>
