![Header Image](github-header-image.png)

<!-- SEO: Computational Chemist · Machine Learning Interatomic Potentials (MLIPs) · Graph Neural Networks · Nonadiabatic Molecular Dynamics · Scientific Software Engineering · High-Performance Computing · Drug & Materials Discovery -->

## 🌟 About Me

📩 [Email](mailto:quantphobia@gmail.com) | 💼 [LinkedIn](https://www.linkedin.com/in/ajay-khanna/) | 🌐 [Portfolio](https://ajaykhanna.github.io/) | 🐦 [Twitter](https://twitter.com/Samdig) | 📄 [Google Scholar](https://scholar.google.com/citations?user=qJM0sOIAAAAJ&hl=en)

👋 A Postdoctoral Research Associate at **Los Alamos National Laboratory (LANL)** 🚀, working at the intersection of **machine learning interatomic potentials (MLIPs)**, **graph neural networks (GNNs)**, and **nonadiabatic molecular dynamics**.

I build **AI surrogates and research-grade scientific software** that make quantum-chemistry simulations tractable at scale: replacing expensive ab initio calculations with **uncertainty-aware ML models** for ground- and excited-state dynamics, then taking those models from prototype to **reproducible, GPU-distributed production pipelines**.

**What I work on:**

- 🤖 **MLIPs & Active Learning**: HIP-NN / hippynn architectures with uncertainty quantification for automated nonadiabatic AI-MD (I contribute to the **hippynn** ecosystem)
- ⚡ **Excited-State Dynamics**: Trajectory surface hopping (FSSH), multi-state PES, phase tracking for nonadiabatic coherence
- 🔬 **Hybrid QM/MM & Spectroscopy**: Absorption and fluorescence spectroscopy in explicit environments; ensemble Franck-Condon methods (contributor to the **MolSpecPy** spectroscopy package)
- 💊 **Drug Discovery**: Protein-ligand binding free-energy pipelines (QM/MM, MM-PBSA), BTK inhibitor modeling at Frontier Medicines
- 📐 **Materials Discovery**: Excitonic coupling in π-stacked aggregates; energy/charge transfer via Marcus, Förster, and Redfield theories
- 🖥️ **Scientific Software & HPC**: Research-to-production pipelines: high-throughput excited-state dataset generation across multiple quantum backends, distributed GPU training (Ray), containerization (Docker · Singularity · HPC Container Maker), and SLURM orchestration

**Stack:** HIP-NN · hippynn · PyTorch · NEXMD · CUDA · Ray · Ray Tune · Ax · PySEQM · GPU4PySCF · Q-Chem · OpenMM · TeraChem · ORCA · AMBER · ASE · RDKit · SLURM · Docker · Singularity

## 🗂️ Research Repositories

| 📁 Repository | 📋 What's Inside | 🔧 Key Tools & Methods |
| --- | --- | --- |
| [Machine Learning Potentials](https://github.com/Ajaykhanna/Machine_Learning_with_Chemistry) 🤖 | Graph neural networks (GNNs) and MLIPs for molecular property prediction, active learning pipelines, and uncertainty quantification | HIP-NN · hippynn · PyTorch · GNNs · Active Learning · Uncertainty Quantification |
| [Nonadiabatic Molecular Dynamics](https://github.com/Ajaykhanna/Molecular_Dynamics_101) ⚡ | Trajectory surface hopping (FSSH), multi-state excited-state dynamics, phase tracking across S0–S3 states | NEXMD · FSSH · Python · NumPy |
| [Molecular Dynamics](https://github.com/Ajaykhanna/Molecular_Dynamics_101) 🔬 | Classical MD, ab initio MD (AIMD), and enhanced sampling methods for biomolecular and materials systems | AMBER · OpenMM · GROMACS · ASE |
| [Quantum Chemistry & Spectroscopy](https://github.com/Ajaykhanna/Quantum_Mechanics_101) ⚛️ | QM/MM hybrid workflows, TDDFT, Franck-Condon spectroscopy, absorption and fluorescence spectra in explicit solvent | TeraChem · Gaussian · ORCA · CAM-B3LYP · TDDFT |
| [Drug Discovery](https://github.com/Ajaykhanna/drug_discovery) 💊 | Protein-ligand binding free-energy calculations, BTK inhibitor screening, ligand docking and conformational sampling | OpenMM · MOE · RDKit · QM/MM · MM-PBSA |
| [Cheminformatics](https://github.com/Ajaykhanna/Cheminformatics) 🧬 | Molecular fingerprinting, similarity search, SMILES processing, and chemical data pipelines | RDKit · OEChem · Open Babel · Pandas |
| [ML for Chemistry](https://github.com/Ajaykhanna/Machine_Learning_with_Chemistry) 📈 | Decision trees, random forests, GNNs, and generative models applied to chemical datasets | Scikit-learn · PyTorch · RDKit |
| [GPU & HPC Computing](https://github.com/Ajaykhanna/cuda_with_coffee) 🖥️ | CUDA-accelerated scientific computing, SLURM automation, and HPC workflow optimization | CUDA · Python · Bash · SLURM |
| [Data Analysis](https://github.com/Ajaykhanna/PythonProjects) 📊 | High-throughput chemical data analysis, molecular property visualization, and statistical benchmarking | NumPy · Pandas · Matplotlib · Plotly · MDTraj |

## 💼 Work Experience

### 🔬 Postdoctoral Research Associate · Los Alamos National Laboratory (LANL)

📍 Los Alamos, NM · 📅 November 2024 – Present · Advisor: Dr. Sergei Tretiak

Building next-generation **AI surrogates and machine learning interatomic potentials (MLIPs)** to overcome computational bottlenecks in **nonadiabatic molecular dynamics** — enabling energy-transfer simulations in large-scale molecular systems previously beyond the reach of quantum chemistry.

**Key contributions:**

- 🤖 **Uncertainty-Aware MLIPs:** Active learning pipelines built on **HIP-NN / hippynn / GNN architectures** for automated ground, adiabatic, and nonadiabatic AI-MD with out-of-distribution detection and **data-efficient training** that approaches ab initio accuracy from far fewer sampled configurations
- ⚡ **Surrogate Models for Multi-State Dynamics:** ML surrogates for excited-state PES using **trajectory surface hopping (FSSH)** with rigorous phase tracking across S0–S3 states
- 📚 **High-Throughput Dataset Generation:** Author of a molecule-agnostic, SLURM-aware workflow engine that builds excited-state MLIP training datasets across three interchangeable quantum backends (semiempirical AM1, DFT/TDDFT) with multi-GPU parallelism and restart-safe scheduling
- 🖥️ **Research-to-Production Software:** Distributed GPU training with Ray, containerized environments (Docker · Singularity · HPC Container Maker), and SLURM-orchestrated campaigns across multiple HPC clusters
- 🧪 **Excitonic Coupling in PDI Aggregates:** Quantitative structure-property relationships in **perylene diimide (PDI) trimers** — covalent tethering controls electronic coupling for organic electronics. Published in ***Nano Letters*** (Top 10%, 2026)
- 🌀 **X-ray Circular Dichroism:** Mechanistic framework for chiroptical signal design in azobenzene derivatives. ***J. Phys. Chem. Lett.*** (Cover Article, Top 15%, 2025)
- 🎙️ **MLCM Conference:** Co-organized [MLCM-26](https://mlcm-26.github.io) — Machine Learning in Chemical & Materials Sciences (Santa Fe, NM · May 2026 · $50K+ raised · 40 speakers · 100 participants); co-organizing **MLCM-2027** (upcoming)

`HIP-NN` `hippynn` `PyTorch` `NEXMD` `CUDA` `Ray` `FSSH` `GNNs` `Active Learning` `SLURM` `Docker`

---

### 🧪 Doctoral Researcher · University of California, Merced

📍 Merced, CA · 📅 August 2018 – August 2024 · Advisor: Prof. Christine Isborn

Engineered high-fidelity **QM/MM computational workflows** for simulating absorption and fluorescence spectra of chromophores in explicit solvent — solving the long-standing challenge of capturing both vibronic coupling and environmental broadening simultaneously.

**Key contributions:**

- 📊 **Ensemble Franck-Condon Spectroscopy:** First extension of E-FC methods to **fluorescence spectra**; first direct comparison of all three E-FC variants across NBD, Nile Red, and 7MC in explicit QM/MM solvent. Demonstrated Eopt-avgFTFC achieves gold-standard accuracy at **25% of computational cost**. Contributor to the **MolSpecPy** spectroscopy package. Published in ***J. Chem. Phys.*** (2024)
- 💡 **Polaritonic Chemistry ($7.5M DOD-funded):** Computed excited-state energies, transition dipole moments, and Franck-Condon spectra for J- and H-type molecular aggregates in collaboration with experimental groups at UC San Diego and Penn State. Published in ***Nature Communications*** (2022)
- 🔬 **Explicit-Solvent QM/MM Pipelines:** Full AIMD sampling using TeraChem + AMBER (GAFF2) with electrostatic embedding, CAM-B3LYP/6-31G(d) + TDA-TDDFT, 100 uncorrelated snapshots per trajectory

`QM/MM` `AIMD` `TeraChem` `AMBER` `TDDFT` `Franck-Condon` `Gaussian` `OpenMM` `Python`

---

### 💊 Computational Chemistry Intern · Frontier Medicines

📍 South San Francisco, CA · 📅 May 2023 – August 2023 · Manager: Monika Williams

Applied **hybrid QM/MM methods** to accelerate **structure-based drug discovery** pipelines at a leading targeted-protein-degradation biotech.

**Key contributions:**

- 🐍 **Automated Pipeline:** Python workflow for SMILES-to-desolvation energy calculations and conformational sampling for **BTK inhibitors** using OpenMM + TeraChem QM/MM interface
- ⚖️ **Binding Free Energy:** QM/MM free-energy pipelines for accurate rank-ordering of BTK inhibitors.
- 🔩 **Molecular Docking:** Biased and unbiased ligand-based docking using MOE across multiple BTK inhibitor scaffolds

`OpenMM` `TeraChem` `MOE` `RDKit` `QM/MM` `Python` `Free Energy` `Structure-Based Drug Design` `BTK`

---

### 🔭 Research Intern · Indian Institute of Science (IISc), Bangalore

📍 Bangalore, India · 📅 January 2018 – July 2018 · Advisor: Prof. Biman Bagchi

Investigated **Förster Resonance Energy Transfer (FRET)** beyond the classical point-dipole approximation — targeting a fundamental limitation in how excitation energy transfer is modeled in biological imaging and solar-energy systems.

**Key contributions:**

- 🔬 **Beyond Förster Theory:** Relaxed point-dipole and fixed-orientation-factor constraints for more realistic energy-transfer modeling in donor-acceptor systems
- 🌈 **Spectral Benchmarking:** TDDFT excited-state geometry optimization and absorption/fluorescence spectra for **AlexaFluor-488/594** (bioimaging) and **Triphenylamine-Rhodamine** (dye-sensitized solar cells) in DMSO and DCM
- 📐 **DFT Functional Benchmarking:** Demonstrated basis-set effects were minimal for rigid dye systems; identified B3LYP as optimal functional achieving close agreement with experimental spectra

`Gaussian` `TDDFT` `B3LYP` `DFT` `Python` `Implicit Solvent` `FRET` `Excited-State`

## 🌟 Featured Publications

📊 [Google Scholar](https://scholar.google.com/citations?user=qJM0sOIAAAAJ&hl=en) ·
🔬 [ResearchGate](https://www.researchgate.net/profile/Ajay-Khanna-2) ·
📄 [ORCID: 0000-0002-8313-1393](https://orcid.org/0000-0002-8313-1393)

---

**0.** **[Machine Learning for Non-Adiabatic Excited State Molecular Dynamics](https://doi.org/10.26434/chemrxiv.15012790/v1)**
![ChemRxiv](https://img.shields.io/badge/-ChemRxiv%20Preprint-8A2BE2?style=round-square)
![Year](https://img.shields.io/badge/Year-2026-blue?style=round-square)

<u>**Ajay Khanna**</u>, Patrick J. Lohr, Vishikh Athavale, Ilkwon Cho, Tomáš Karella, Victor M. Freixas, Sebastian Fernandez-Alberti, Niranjan Govind, Olexandr Isayev, Nicholas Lubbers, Marco Garavelli, Shaul Mukamel, and Sergei Tretiak,
*ChemRxiv*, 2026

> Uncertainty-aware MLIPs with active-learning pipelines built on GNN/MPNN architectures for automated ground, adiabatic, and nonadiabatic AI-MD — enabling reliable out-of-distribution detection for multi-state molecular dynamics simulations.

`MLIPs` `GNNs` `Uncertainty Quantification` `Active Learning` `Nonadiabatic MD` `HIP-NN`

---

**1.** **[Covalent Control of Excitonic Interactions in Perylene Diimide Trimers: A Computational Study](https://doi.org/10.1021/acs.nanolett.5c05802)**
![Nano Lett](https://img.shields.io/badge/-Nano%20Letters-4fbdd4?style=round-square)
![Top 10%](https://img.shields.io/badge/Top-10%25-gold?style=round-square)

<u>**Ajay Khanna**</u>, Jean-Hubert Olivier, Sebastian Fernandez-Alberti, and Sergei Tretiak,
*Nano Letters*, 2026

> Established quantitative structure-property relationships in π-stacked PDI trimers (Free, Sandwich, Zigzag configurations), demonstrating how covalent tethering strategies control electronic coupling heterogeneity — a design blueprint for next-generation organic electronics and photovoltaics.

`Excitonic Coupling` `PDI Aggregates` `π-Stacking` `Organic Electronics` `TDDFT` `Energy Transfer`

---

**2.** **[Deconstructing Chirality: Probing Local and Non-local Effects in Azobenzene Derivatives with X-ray Circular Dichroism](https://doi.org/10.1021/acs.jpclett.5c02638)**
![JPCL Letters](https://img.shields.io/badge/-J.%20Phys.%20Chem.%20Lett.-41537b?style=round-square)
![Cover Article](https://img.shields.io/badge/Journal-Cover-purple?style=round-square)
![Top 15%](https://img.shields.io/badge/Top-15%25-gold?style=round-square)

<u>**Ajay Khanna**</u>, Victor M. Freixas, Lei Xu, Niri Govind, Jeremy R. Rouxel, Marco Garavelli, Shaul Mukamel, and Sergei Tretiak,
*Journal of Physical Chemistry Letters*, Cover Article, 2025

> Developed a site-specific X-ray spectroscopy framework to decouple local vs. non-local chiroptical contributions in azobenzene derivatives — a mechanistic foundation for the rational design of functional molecular machines and chiral materials.

`X-ray Circular Dichroism` `Chirality` `Azobenzene` `Molecular Machines` `Chiroptical` `NEXMD`

---

**3.** **[Calculating Absorption and Fluorescence Spectra for Chromophores in Solution with Ensemble Franck-Condon Methods](https://doi.org/10.1063/5.0217080)**
![J Chem Phys](https://img.shields.io/badge/-J.%20Chem.%20Phys.-B31B1B?style=round-square)

<u>**Ajay Khanna**</u>, Sapana V. Shedge, Tim J. Zuehlsdorff, and Christine M. Isborn,
*Journal of Chemical Physics*, 2024

> **First** extension of ensemble Franck-Condon (E-FC) methods to fluorescence spectra; **first direct comparison** of all three E-FC variants across NBD, Nile Red, and 7MC in explicit QM/MM solvent. Key finding: Eopt-avgFTFC achieves gold-standard accuracy at 25% of the computational cost.

`QM/MM` `Franck-Condon` `Fluorescence` `Absorption Spectroscopy` `AIMD` `Vibronic Effects` `TeraChem`

---

**4.** **[Exciton Dynamics and Charge Diffusion in Supramolecular Porphyrin Polymers](https://doi.org/10.1021/acs.chemmater.6c02703)**
![Chem Mater](https://img.shields.io/badge/-Chem.%20Mater.-B31B1B?style=round-square)
![Year](https://img.shields.io/badge/Year-2026-blue?style=round-square)

Tsironi, Orcutt, <u>**Ajay Khanna**</u>, Maleszka, King, Jones, Darbah, Tretiak, Grumstrup, and Olivier,
*Chemistry of Materials*, 2026

> Resolved exciton dynamics and charge diffusion in supramolecular porphyrin polymers, linking molecular architecture to energy and charge transport in these self-assembled systems.

`Exciton Dynamics` `Charge Diffusion` `Porphyrin Polymers` `Energy Transfer` `Materials Discovery`

## 🎓 Education

| Degree | Institution | Focus |
| -------- | ------------- | ------- |
| 🔬 Ph.D., Computational Chemistry | University of California, Merced ![UCM](https://img.shields.io/badge/-UC%20Merced-002856?style=flat-square) | Hybrid QM/MM · AIMD · Fluorescence Spectroscopy · Excited-State Dynamics · Resonance Energy Transfer |
| ⚗️ M.Sc., Chemistry | National Institute of Technology, Rourkela ![NIT](https://img.shields.io/badge/-NIT%20Rourkela-00529b?style=flat-square) | Computational Chemistry · Zintl Clusters · Advanced Experimental Chemistry |
| 🔭 B.Sc. (Hons.), Chemistry | University of Delhi ![Delhi](https://img.shields.io/badge/-Delhi%20University-8B0000?style=flat-square) | Physical · Organic · Inorganic Chemistry |

## 🏅 Certifications

| Certification | Issuing Organization | Year | Skills |
| --------------- | ---------------------- | ------ | -------- |
| 🤖 Microsoft AI & ML Engineering | ![Coursera](https://img.shields.io/badge/-Coursera-0056D2?style=flat-square&logo=coursera&logoColor=white) Coursera | 2026 | AI Engineering · ML Pipelines · Model Deployment |
| 🧪 Introduction to Cheminformatics & Medicinal Chemistry | ![Udemy](https://img.shields.io/badge/-Udemy-EC5252?style=flat-square&logo=udemy&logoColor=white) Udemy | 2023 | Cheminformatics · Drug Discovery · QSAR · RDKit |
| 📊 Data Science with Python | ![Simplilearn](https://img.shields.io/badge/-Simplilearn-0073AA?style=flat-square) Simplilearn | 2022 | Python · Data Analysis · Scikit-learn · Pandas |
| 🚀 Fundamentals of Accelerated Computing with CUDA Python | ![NVIDIA](https://img.shields.io/badge/-NVIDIA-76B900?style=flat-square&logo=nvidia&logoColor=white) NVIDIA | 2022 | CUDA · GPU Programming · Parallel Computing · Numba |

## 💰 Grants & Allocations

| Award | Resource | Purpose |
| --- | --- | --- |
| 🖥️ **NSF ACCESS Allocation** | $10,000 · 17,000 GPU-hours + 2 TB storage · PSC Bridges-2 | Machine learning interatomic potential development |
| 🔬 **CINT User Proposal** | LANL Chicoma cluster (Center for Integrated Nanotechnologies) | First-principles dataset development |
| ⚡ **XSEDE/ACCESS National HPC Grant** | 8,000 GPU-hours + 3,000 CPU-hours (~$5,263) · San Diego Supercomputer Center | Scaling high-throughput computational jobs |

## 🚀 Featured Projects

### 📦 `mlip_benchmark`

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![Status](https://img.shields.io/badge/Status-Releasing%20with%20publication-orange?style=flat-square)

A modular Python engine for **multi-trajectory NVE/NVT molecular-dynamics benchmarking of MLIPs against quantum-chemistry references**, built on **ASE** and **PySEQM**. Designed for systematic evaluation of machine learning interatomic potentials across ground and excited states. Releasing as open source alongside an upcoming publication.

**Key features:**

- Multi-trajectory NVE/NVT ensemble comparison against ab initio references
- Quantitative agreement metrics: KL divergence, Wasserstein distance
- Validated at scale: 1,000-trajectory production campaigns per system across PSC Bridges-2 and LANL clusters; surfaced a cross-platform cuSOLVER batched-eigensolver fault that had masqueraded as a physics error
- Publication-quality plotting pipeline
- Modular architecture for extension to new MLIP frameworks

`MLIPs` `ASE` `PySEQM` `Benchmarking` `NVE/NVT` `Python` `NumPy` `Matplotlib`

---

### 🧠 `ml_namd` — Excited-State Machine-Learned Dynamics

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/-PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![hippynn PR](https://img.shields.io/badge/hippynn-PR%20%23214-6e5494?style=flat-square&logo=github&logoColor=white)

A 109-file package for **machine-learned nonadiabatic excited-state dynamics**, proposed for upstream integration into **hippynn** (PR #214, BSD-3-Clause).

**Key features:**

- Two-model design: an energy-and-force model plus a dedicated network predicting **gap-scaled nonadiabatic coupling vectors** from the frozen energy-and-force model
- Composed into a **trajectory surface-hopping** engine that propagates excited-state dynamics with no electronic-structure calculation during propagation (100 ps microcanonical trajectories held total-energy drift below 0.5 meV)
- **Gap-stratified** train/validation/test splits that assess accuracy in rare near-degeneracy regions
- Active-learning data efficiency: roughly 4x fewer configurations than a pooled baseline

`MLIPs` `Nonadiabatic MD` `Surface Hopping` `hippynn` `PyTorch` `Active Learning` `Uncertainty Quantification`

---

### 🎙️ [MLCM: Machine Learning in Chemical & Materials Sciences](https://mlcm-26.github.io)

![Conference](https://img.shields.io/badge/Conference-Co--Organizer-blueviolet?style=flat-square)
![MLCM-26](https://img.shields.io/badge/MLCM--26-Santa%20Fe%2C%20NM%20%C2%B7%20May%202026-orange?style=flat-square)
![Funding](https://img.shields.io/badge/Funding-$50K+-gold?style=flat-square)

Co-organized **MLCM-26** (Santa Fe, NM · May 2026), and co-organizing **MLCM-2027** (upcoming).

- 40 invited speakers from academia, national labs, and industry
- 100 participants · intentionally small for deep scientific exchange
- Rising Star ⭐ talks for early-career researchers
- GPU compute awards + SCM Research Excellence Awards
- $50K+ raised in funding and sponsorship (MLCM-26)

`MLCM` `LANL` `MLIPs` `GNNs` `Materials Science` `Computational Chemistry` `Conference`

---

### 📚 `dataset_workflow` — High-Throughput Excited-State Dataset Generation

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![CUDA](https://img.shields.io/badge/-CUDA-76B900?style=flat-square&logo=nvidia&logoColor=white)
![SLURM](https://img.shields.io/badge/-SLURM-2C3E50?style=flat-square)
![Status](https://img.shields.io/badge/Status-Releasing%20with%20publication-orange?style=flat-square)

A **molecule-agnostic, SLURM-aware workflow engine** (author-built) that generates machine-learning interatomic potential training datasets for multistate, multitask excited-state prediction — from an unoptimized geometry all the way to assembled dataset arrays. Releasing as open source alongside an upcoming project.

**Key features:**

- End-to-end orchestration: Gaussian ground-state optimization and TDA/CAM-B3LYP excited-state screening → NEXMD AM1 dynamics → frame extraction → excited-state single points → dataset assembly
- **Three interchangeable quantum backends** behind one interface: PySEQM (CIS/AM1 semiempirical, GPU), Q-Chem (DFT/TDA, CPU SLURM arrays), and GPU4PySCF (DFT/TDA/NACV, multi-GPU) — all emitting the same canonical dataset arrays
- Multi-GPU parallelism with per-device workers, including MIG-partitioned A100 support; restart-safe SLURM arrays and job monitoring (`sbatch`/`sacct`/`squeue`)
- Config-driven CLI with dry-run, per-stage restart (`--continue`), and transparent, inspectable generated SLURM files

`Python` `CUDA` `SLURM` `HPC` `PySEQM` `GPU4PySCF` `Q-Chem` `NEXMD` `DFT/TDDFT` `MLIP Datasets`

## 🤝 Peer Review & Service

Reviewer for ***JACS***, ***Nature Communications Chemistry***, ***Journal of Chemical Physics***, ***Nanoscale***, ***Dalton Transactions***, ***Small Structures***, and ***Advanced Theory and Simulations***.

`Peer Review` `JACS` `Nature Communications Chemistry` `Journal of Chemical Physics` `Scientific Service`

---

![Profile Views](https://komarev.com/ghpvc/?username=Ajaykhanna&style=for-the-badge&color=blue)
[![GitHub followers](https://img.shields.io/github/followers/Ajaykhanna?style=for-the-badge&logo=github)](https://github.com/Ajaykhanna)

*Last updated: December 2026*
