# Active Learning for Surrogate Modeling in CFD

**FYP Thesis — Vora Yugam Jinesh, NUS Engineering Science, 2026**

This repository contains the final code and figures for my Final Year Project on applying Active Learning to Surrogate Modeling, specifically targeted toward Computational Fluid Dynamics (CFD) applications.

## Project Overview
This project implements a spectral active learning framework designed to intelligently sample data points and train robust surrogate models. 

### Key Features:
* **Query Criterion:** Uses **UEigV** (Normalised graph Laplacian eigenvalue sum) to select the next best sampling locations based on surrogate uncertainty.
* **Model Management:** Employs **LCS (Largest Consistent Subset)** rejection ($\alpha=0.99$) to dynamically evaluate a committee of surrogate models and reject those deviating significantly from the ensemble mean.
* **Committee of Surrogates:** * Gaussian Process (GP-RBF, GP-Matern)
  * Polynomial Chaos Expansion (PCE-d2, PCE-d3)
  * Random Forest (RF-50, RF-100)
  * Support Vector Regression (SVR-rbf)
  * Deep Neural Networks (DNN-H64, DNN-H128)

### Benchmarks
The framework is evaluated across 9 different benchmark functions, divided into two regimes:
* **Group A (Framework-wins regime):** Physics (3-D), Borehole (8-D), Piston (7-D), Friedman (5-D), Nonstationary (3-D)
* **Group B (GP-competitive regime):** Branin (2-D), Hartmann3 (3-D), Ishigami (3-D), Schwefel (3-D)

## Repository Structure
* `FYP_Active_Learning_Final.ipynb` — The main Jupyter Notebook containing the full implementation, experiments, and plotting routines.
* `figures/` — Directory where the generated benchmark plots, trajectories, and heatmaps are automatically saved for LaTeX integration.
* `README.md` — Project documentation.

## Usage Instructions
1. Clone the repository and install the required dependencies (e.g., `numpy`, `torch`, `matplotlib`, `scikit-learn`, `scipy`, `pyDOE`).
2. Open `FYP_Active_Learning_Final.ipynb` in Jupyter or VS Code.
3. **Run cells top-to-bottom.** 4. *Note on Runtime:* A full run takes approximately **2-3 hours** on a Ryzen 5900. Increasing the number of trials will linearly affect runtime, and increasing the sample budget ($N$) will increase time by roughly $O(N^3)$ due to Gaussian Process scaling.
5. All experimental results are auto-saved to an `all_results` dictionary, and visualizations are output directly to the `figures/` folder.
