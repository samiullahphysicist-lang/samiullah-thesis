# samiullah-thesis
Sami Ullah - Final Year Thesis Project
# Development and Optimization of AI-Assisted Slack Model's Python Workflow for Computing Lattice Thermal Conductivity with meta-GGA Functional

**By Sami Ullah — M.Phil Physics, Government College University Faisalabad (2026)**

## About

This project predicts lattice thermal conductivity (κL) of semiconductor materials in a fast and cheap way.

Instead of running heavy phonon calculations, it uses the semi-empirical Slack model, which needs only the Debye temperature and the Grüneisen parameter.

The whole workflow is automated in Python, and calculations are done at the accurate meta-GGA (r²SCAN) level using WIEN2k. It covers 39 binary compounds across rocksalt, zincblende, and wurtzite structures.

## Problem

Calculating lattice thermal conductivity from first principles (full anharmonic phonon calculations) is very slow and expensive.

The Slack model is a much cheaper option, but existing versions were only tuned for older GGA-PBE calculations. Nobody had properly tested or optimized it for the newer and more accurate meta-GGA (r²SCAN) level. Also, doing this by hand for dozens of materials takes a lot of time and is prone to mistakes.

**Goal:** Build an automated Python workflow, test different Slack model variants at the meta-GGA level, and find out which combination gives results closest to experiments.

## Method

- **DFT engine:** WIEN2k (full-potential LAPW method) with r²SCAN meta-GGA functional for accurate structures and elastic constants.
- **Elastic constants:** Calculated with IRelast package using energy-strain approach (3 constants for cubic, 5 for hexagonal).
- **Debye temperature and Grüneisen parameter:** Derived from bulk and shear moduli using Voigt-Reuss-Hill averaging.
- **Slack model variants tested:** Old coefficient A (Jia et al. 2017), refitted coefficient A (Qin et al. 2022), and Wang et al. 2024 formula.
- **Automation:** Python workflow (using pexpect and file patching) runs WIEN2k strain calculations and extracts results automatically.
- **Cross-check:** MACE-MATPES-r²SCAN machine-learned interatomic potential (MLIP) used as a fast independent check.
- **Validation:** All predictions compared against available experimental data.

## Results

- **r²SCAN gave better lattice parameters than PBE** for most compounds — 12 out of 13 rocksalt and 17 out of 20 zincblende materials were closer to experiment.
- **Bulk modulus predicted best by r²SCAN**, with mean absolute deviation of about 4.2%.
- For lattice thermal conductivity, **refitted "new-A" coefficient + r²SCAN gave best overall agreement** with experiments.
- **Wang formula gave smallest errors (MAE under 20%)** and is simplest to use — best for quick screening.
- DFT-r²SCAN and MLIP both produced lower errors than older PBE-based results (MAE above 35%).
- **Main lesson:** meta-GGA improves structural and elastic predictions, but choice of Slack formula and coefficient still matters a lot. Wide-bandgap wurtzite materials (AlN, GaN, InN) remained hard to capture accurately.
