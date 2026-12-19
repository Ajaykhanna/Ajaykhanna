# Ajay Khanna, PhD · Computational Chemist and Machine Learning Scientist

<img src="github-header-image.png" alt="Ajay Khanna: machine learning interatomic potentials, graph neural networks and molecular dynamics">

**Machine learning interatomic potentials (MLIPs) · Graph neural networks · Nonadiabatic molecular dynamics · Hybrid QM/MM · GPU and HPC workflows · Drug and materials discovery**

💼 [LinkedIn](https://www.linkedin.com/in/ajay-khanna/) | 🌐 [Portfolio](https://ajaykhanna.github.io/) | 🐦 [X (Twitter)](https://x.com/Samdig) | 📄 [Google Scholar](https://scholar.google.com/citations?user=qJM0sOIAAAAJ&hl=en) | 🆔 [ORCID](https://orcid.org/0000-0002-8313-1393)

I am a computational chemist and machine learning scientist at Los Alamos National Laboratory (LANL). I build machine learning interatomic potentials and graph neural networks in PyTorch that replace quantum chemistry calculations in molecular dynamics, along with the GPU and HPC software needed to train, test and run them at scale.

## Highlights

- Led a project that built HIP-NN graph neural network potentials for nonadiabatic excited state molecular dynamics ([ChemRxiv 2026](https://doi.org/10.26434/chemrxiv.15012790/v1)); the code is in an [open pull request to lanl/hippynn](https://github.com/lanl/hippynn/pull/214)
- Active learning and uncertainty quantification that build MLIP training sets with roughly 8x less data than a pooled baseline
- Applied and benchmarked the MACE-POLAR-1 and UMA-S foundation potentials; the computed 3.40 Å stacking distance matched X-ray diffraction ([Chem. Mater. 2026](https://doi.org/10.1021/acs.chemmater.6c02703))
- 9 publications and preprints · 80+ citations · 5,000+ article downloads, including Nano Letters, a J. Phys. Chem. Lett. cover article and J. Chem. Phys.
- Co-organizing [MLCM-27](https://mlcm-27.github.io/), Machine Learning in Chemical and Materials Sciences (Santa Fe, June 21 to 24, 2027); co-organized [MLCM-26](https://mlcm-26.github.io)

**Stack:** PyTorch · hippynn (HIP-NN) · ASE · PySEQM · GPU4PySCF · CUDA · Ray · OpenMM · Gaussian · TeraChem · Q-Chem · ORCA · AMBER · RDKit · SLURM · Docker · Singularity

## 🚀 Featured Projects

### 🧠 [ML-NAMD: machine learned nonadiabatic excited state dynamics](https://github.com/Ajaykhanna/hippynn_NAMD)

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square)
![hippynn PR](https://img.shields.io/badge/hippynn-PR%20%23214-6e5494?style=flat-square)

Code for the ChemRxiv 2026 preprint, in an [open pull request to lanl/hippynn](https://github.com/lanl/hippynn/pull/214) (BSD-3-Clause).

- Two model design: an energy and force model, plus a network that predicts gap scaled nonadiabatic coupling vectors
- Drives trajectory surface hopping with no electronic structure calculation during propagation; 100 ps microcanonical trajectories hold total energy drift below 0.5 meV
- Gap stratified train, validation and test splits that measure accuracy in rare near degeneracy regions
- Active learning that reaches the same accuracy with roughly 8x less data than a pooled baseline

`MLIPs` `Nonadiabatic MD` `Surface Hopping` `hippynn` `PyTorch` `Active Learning` `Uncertainty Quantification`

### 🎨 [PlotSmith: interactive Matplotlib studio for publication figures](https://github.com/Ajaykhanna/PlotSmith)

![Matplotlib](https://img.shields.io/badge/-Matplotlib-11557c?style=flat-square)
![Pyodide](https://img.shields.io/badge/-Pyodide%20%2F%20WASM-654ff0?style=flat-square)
![TypeScript](https://img.shields.io/badge/-TypeScript-3178C6?style=flat-square)
![React](https://img.shields.io/badge/-React-20232a?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)

A browser based visual editor for Matplotlib figures. It runs your existing `.py` plotting script with real Matplotlib inside the browser (Pyodide/WebAssembly), lets you edit the figure by dragging and clicking, and writes every edit back into the script as clean, standalone Python. No server and no install: data never leaves your machine. [Live app](https://plot-smith.ai.studio)

**Key features:**

- Non destructive code sync: edits compile into one fenced `PLOTSMITH` block placed before `savefig()`, so the downloaded script runs in plain Python and reopens with all edits restored
- Direct editing on the canvas: move subplots, insets, legends, labels, colorbars and reference lines; restyle any line, bar or scatter; LaTeX/MathText helper for axis labels
- Colorblind safe palettes (Okabe-Ito, Paul Tol, Viridis, Cividis) with live deuteranopia, protanopia, tritanopia and grayscale previews
- Publication export to PDF, SVG, EPS, PNG and TIFF at custom DPI, with a pixel parity check against the standalone script
- Loads local data files (CSV, NPY/NPZ, JSON, Parquet, Excel) and handles GridSpec, `twinx()`, insets and log scales

`Matplotlib` `Python` `Pyodide` `WebAssembly` `Data Visualization` `Scientific Figures` `TypeScript` `React`

### 📚 dataset_workflow (releasing with an upcoming publication)

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square)
![CUDA](https://img.shields.io/badge/-CUDA-76B900?style=flat-square)
![SLURM](https://img.shields.io/badge/-SLURM-2C3E50?style=flat-square)

A molecule agnostic, SLURM aware workflow engine that generates excited state MLIP training data, from an unoptimized geometry to assembled dataset arrays.

- Three interchangeable quantum backends behind one interface: PySEQM (semiempirical, GPU), Q-Chem (DFT/TDA) and GPU4PySCF (DFT/TDA/NACV, multi GPU)
- Multi GPU workers with MIG partitioned A100 support, restart safe SLURM arrays and a config driven CLI

`Python` `CUDA` `SLURM` `HPC` `GPU4PySCF` `Q-Chem` `DFT/TDDFT`

## 🌟 Featured Publications

📊 [Google Scholar](https://scholar.google.com/citations?user=qJM0sOIAAAAJ&hl=en) ·
🔬 [ResearchGate](https://www.researchgate.net/profile/Ajay-Khanna-2) ·
📄 [ORCID: 0000-0002-8313-1393](https://orcid.org/0000-0002-8313-1393)

---

**1.** **[Machine Learning for Non-Adiabatic Excited State Molecular Dynamics](https://doi.org/10.26434/chemrxiv.15012790/v1)**
![ChemRxiv](https://img.shields.io/badge/-ChemRxiv%20Preprint-8A2BE2?style=round-square)
![Year](https://img.shields.io/badge/Year-2026-blue?style=round-square)
![Code](https://img.shields.io/badge/Code-lanl%2Fhippynn%20PR-6e5494?style=round-square)

<u>**Ajay Khanna**</u>, Patrick J. Lohr, Vishikh Athavale, Ilkwon Cho, Tomáš Karella, Victor M. Freixas, Sebastian Fernandez-Alberti, Niranjan Govind, Olexandr Isayev, Nicholas Lubbers, Marco Garavelli, Shaul Mukamel, and Sergei Tretiak,
*ChemRxiv*, 2026

> Led the project. HIP-NN graph neural network potentials predict excited state energies, forces and nonadiabatic coupling vectors, and drive trajectory surface hopping with no electronic structure calculation during propagation. Active learning builds the training set with roughly 8x less data than a pooled baseline. Code: [open pull request to lanl/hippynn](https://github.com/lanl/hippynn/pull/214).

`MLIPs` `GNNs` `HIP-NN` `Nonadiabatic MD` `Surface Hopping` `Active Learning` `Uncertainty Quantification`

---

**2.** **[Covalent Control of Excitonic Interactions in Perylene Diimide Trimers: A Computational Study](https://doi.org/10.1021/acs.nanolett.5c05802)**
![Nano Lett](https://img.shields.io/badge/-Nano%20Letters-4fbdd4?style=round-square)
![Year](https://img.shields.io/badge/Year-2026-blue?style=round-square)
![Top 10%](https://img.shields.io/badge/Top%2010%25-Novelty-gold?style=round-square)

<u>**Ajay Khanna**</u>, Jean-Hubert Olivier, Sebastian Fernandez-Alberti, and Sergei Tretiak,
*Nano Letters* 26(1), 597-605, 2026

> Led the study. Established quantitative structure-property relationships in π-stacked PDI trimers (free, sandwich and zigzag configurations), showing how covalent tethering controls excitonic coupling and structural disorder: a design blueprint for organic electronics and photovoltaics.

`Excitonic Coupling` `PDI Aggregates` `π-Stacking` `Organic Electronics` `TDDFT` `Energy Transfer`

---

**3.** **[Exciton Dynamics and Charge Diffusion in Supramolecular Porphyrin Polymers](https://doi.org/10.1021/acs.chemmater.6c02703)**
![Chem Mater](https://img.shields.io/badge/-Chem.%20Mater.-B31B1B?style=round-square)
![Year](https://img.shields.io/badge/Year-2026-blue?style=round-square)

Tsironi, Orcutt, <u>**Ajay Khanna**</u>, Maleszka, King, Jones, Darbah, Tretiak, Grumstrup, and Olivier,
*Chemistry of Materials*, 2026

> Applied and benchmarked the MACE-POLAR-1 and UMA-S foundation potentials on supramolecular porphyrin polymers; the computed 3.40 Å stacking distance matched X-ray diffraction, grounding the exciton dynamics and charge diffusion picture.

`MLIPs` `Foundation Models` `MACE-POLAR-1` `UMA-S` `Porphyrin Polymers` `Exciton Dynamics` `Charge Diffusion`

---

**4.** **[Deconstructing Chirality: Probing Local and Non-local Effects in Azobenzene Derivatives with X-ray Circular Dichroism](https://doi.org/10.1021/acs.jpclett.5c02638)**
![JPCL Letters](https://img.shields.io/badge/-J.%20Phys.%20Chem.%20Lett.-41537b?style=round-square)
![Cover Article](https://img.shields.io/badge/Journal-Cover-purple?style=round-square)
![Top 15%](https://img.shields.io/badge/Top-15%25-gold?style=round-square)

<u>**Ajay Khanna**</u>, Victor M. Freixas, Lei Xu, Jérémy R. Rouxel, Niranjan Govind, Marco Garavelli, Shaul Mukamel, and Sergei Tretiak,
*Journal of Physical Chemistry Letters*, Cover Article, 2025

> Developed a site specific X-ray spectroscopy framework that separates local and non-local chiroptical contributions in azobenzene derivatives, a mechanistic basis for designing molecular machines and chiral materials.

`X-ray Circular Dichroism` `Chirality` `Azobenzene` `Molecular Machines` `Chiroptical` `NEXMD`

---

**5.** **[Calculating Absorption and Fluorescence Spectra for Chromophores in Solution with Ensemble Franck-Condon Methods](https://doi.org/10.1063/5.0217080)**
![J Chem Phys](https://img.shields.io/badge/-J.%20Chem.%20Phys.-B31B1B?style=round-square)
![Year](https://img.shields.io/badge/Year-2024-blue?style=round-square)

<u>**Ajay Khanna**</u>, Sapana V. Shedge, Tim J. Zuehlsdorff, and Christine M. Isborn,
*Journal of Chemical Physics*, 2024

> Led the work. **First** extension of ensemble Franck-Condon (E-FC) methods to fluorescence spectra, and the **first direct comparison** of all three E-FC variants across NBD, Nile Red and 7MC in explicit QM/MM solvent. Eopt-avgFTFC reaches gold standard accuracy at 25% of the computational cost.

`QM/MM` `Franck-Condon` `Fluorescence` `Absorption Spectroscopy` `AIMD` `Vibronic Effects` `TeraChem`

## 💼 Experience

**Postdoctoral Research Associate, Los Alamos National Laboratory** · Nov 2024 to present
MLIPs and graph neural networks for nonadiabatic excited state dynamics; active learning and uncertainty quantification; GPU and HPC data generation and training (Ray, SLURM, Docker, Singularity).

**PhD Researcher, University of California, Merced** · 2018 to 2024
Hybrid QM/MM absorption and fluorescence spectroscopy in solution (J. Chem. Phys. 2024); contributor to the MolSpecPy package; polariton chemistry with UC San Diego and Penn State (Nature Communications 2022).

**Computational Chemistry Intern, Frontier Medicines** · Summer 2023
QM/MM binding free energy and desolvation pipelines for BTK inhibitors (OpenMM, TeraChem); ligand docking in MOE.

**Research Intern, Indian Institute of Science, Bangalore** · 2018
TDDFT study of excitation energy transfer beyond the point dipole Förster (FRET) approximation.

Full experience and CV: [ajaykhanna.github.io](https://ajaykhanna.github.io/)

## 🗂️ Tutorials and Code

| Repository | What's inside |
| --- | --- |
| [Machine_Learning_with_Chemistry](https://github.com/Ajaykhanna/Machine_Learning_with_Chemistry) | ML for molecular property prediction: random forests, GNNs, generative models |
| [Molecular_Dynamics_101](https://github.com/Ajaykhanna/Molecular_Dynamics_101) | Classical MD, ab initio MD and enhanced sampling (AMBER, OpenMM, ASE) |
| [Quantum_Mechanics_Projects](https://github.com/Ajaykhanna/Quantum_Mechanics_Projects) | QM/MM, TDDFT and Franck-Condon spectroscopy (TeraChem, Gaussian, ORCA, Psi4) |
| [Cheminformatics](https://github.com/Ajaykhanna/Cheminformatics) | Virtual screening, similarity search, conformer generation (RDKit) |
| [drug_discovery](https://github.com/Ajaykhanna/drug_discovery) | Binding free energy, docking and conformational sampling |
| [cuda_with_coffee](https://github.com/Ajaykhanna/cuda_with_coffee) | CUDA C++ examples for scientific computing |

## 🎓 Education

- Ph.D., Computational Chemistry, University of California, Merced (2024)
- M.Sc., Chemistry and Chemical Biology, University of California, Merced (2022)
- M.Sc., Chemistry, National Institute of Technology, Rourkela (2017)
- B.Sc. (Hons.), Chemistry, University of Delhi (2015)

## 🤝 Grants and Service

- NSF ACCESS allocation: 17,000 GPU hours on PSC Bridges-2 for MLIP development
- CINT user proposal: LANL Chicoma cluster for first principles dataset development
- XSEDE/ACCESS allocation: 8,000 GPU hours at San Diego Supercomputer Center
- Reviewer for JACS, Communications Chemistry, J. Chem. Phys., Nanoscale, Dalton Transactions, Small Structures and Advanced Theory and Simulations
- Certifications: NVIDIA Fundamentals of Accelerated Computing with CUDA Python; Microsoft AI and ML Engineering (Coursera)

---

![Profile Views](https://komarev.com/ghpvc/?username=Ajaykhanna&style=for-the-badge&color=blue)
[![GitHub followers](https://img.shields.io/github/followers/Ajaykhanna?style=for-the-badge&logo=github)](https://github.com/Ajaykhanna)

*Last updated: December 2026*
