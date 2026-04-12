# Statistical Analysis of the Quantum Delayed Choice Experiment ⚛️

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Qiskit](https://img.shields.io/badge/IBM_Qiskit-Enabled-purple.svg)
![SciPy](https://img.shields.io/badge/SciPy-Statistics-lightblue.svg)
![LaTeX](https://img.shields.io/badge/LaTeX-Beamer-green.svg)

## Overview
This repository contains the code, data, and presentation materials for a rigorous statistical analysis of Wheeler's Delayed Choice *gedankenexperiment*. The project bridges theoretical quantum optics with empirical data science, mathematically falsifying classical local realism.

This work was developed for the **PHY3003: Statistics and Data Analysis in Physical Sciences** course at the **Indian Institute of Science Education and Research (IISER), Thiruvananthapuram**.

## Project Architecture

The analysis is divided into four distinct phases:

1. **Theoretical Framework:** Formalisation of a single-photon Mach-Zehnder Interferometer (MZI) using density matrices ($\rho$) and unitary $SU(2)$ operators, augmented with experimental imperfections ($\eta$, dark counts, visibility).
2. **Data Acquisition (Monte Carlo):** Generation of a synthetic dataset utilising a Poisson Point Process to accurately model single-photon shot noise ($\pm \sqrt{N}$) across continuous phase shifts.
3. **Core Statistical Analysis:**
   * **Non-Linear Regression:** Application of the Levenberg-Marquardt algorithm (`scipy.optimize.curve_fit`) to extract empirical fringe visibility.
   * **Hypothesis Falsification:** Execution of Pearson’s $\chi^2$ Goodness-of-Fit tests to formally reject classical particle mechanics ($p \ll 0.01$).
4. **Hardware Validation:** Mapping the optical apparatus to a quantum logic circuit (Hadamard, Phase, and Controlled-Hadamard gates) using **IBM Qiskit** to validate the classical simulation against a true state-vector backend.

## Repository Structure

```text
├── images/                     # High-resolution matplotlib plots and circuit graphs
├── src/
│   └── da_project.py           # Main Python execution script
├── presentation/
│   ├── main.tex                # LaTeX Beamer source code
│   └── Presentation.pdf        # Compiled presentation slides
└── README.md
