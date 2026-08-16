# Quantum Machine Learning Attacks on Quantum Key Distribution Protocols

## Overview
This repository contains the codebase and experimental outputs for my Master's seminar paper on Applications of Quantum Computing in IT-Security, exploring the vulnerabilities of the BB84 Quantum Key Distribution (QKD) protocol. Specifically, this codebase demonstrates how an eavesdropper (Eve) can utilize Quantum Circuirt Learning (QCL) to optimize collective attacks, bypassing the limitations of standard physical individual attacks (like the Phase-Covariant Cloning Machine).

By using the advantages of a parameterized Hardware-Efficient Ansatz (HEA) and classical side-channel data (Cascade parity bits), the neural network iteratively tunes its quantum gates to approach the theoretical maximum information extraction limit: the Helstrom Bound.

## Repository Structure

The codebase is divided into a series of progressive Jupyter Notebook experiments:

*   **`00_setup_verification.ipynb`**: Environment checks and quantum simulator validation.
*   **`01_scenario1_noiseless_cloning.ipynb`**: Baseline implementation of individual attacks in an idealized, noiseless environment.
*   **`02_scenario2_noisy_channels.ipynb`**: Evaluation of attack effectiveness when standard quantum channel noise is introduced.
*   **`03_scenario3_collective_attacks.ipynb`**: The core QML implementation. Simulates a collective attack on block size $N=2$ using a parameterized quantum circuit to reach the Helstrom bound.
*   **`04_scenario4_sensitivity_scalability_barren_plateau.ipynb`**: Analysis of the machine learning optimizer's performance, exploring gradient vanishing (Barren Plateaus) and scaling limits.
*   **`05_scenario5_fidelity_sweep.ipynb`**: A parameter sweep evaluating Eve's information gain against varying strictness of Bob's fidelity requirements.

### Artifacts (`/artifacts`)
This folder contains the visual and mathematical outputs generated in the process:
*   `/animations`: GIF visualization of the optimizer traversing the loss landscape.
*   `/plots`: PNGs of fidelity matrices, error rates, and parameter sweeps.
*   `/quantikz`: Raw LaTeX code (`.tex`) generating vector circuits used in the experiments.




