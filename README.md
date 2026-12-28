# Chandrayaan-2 CLASS: Solar X-ray Spectral Analysis

**An ongoing planetary-science data analysis project exploring solar X-ray spectra from the Chandrayaan-2 mission.**

<escape>🚧</escape> **Project Status: Ongoing**

## About the Project

This project focuses on exploring and analysing solar X-ray spectral data associated with the **Chandrayaan-2 Large Area Soft X-ray Spectrometer (CLASS)**.

The aim is to understand spectral variations across observations, investigate elemental emission features, and explore how solar activity and observing conditions influence the recorded X-ray spectra.

Using Python-based scientific computing and data analysis techniques, the project involves spectral visualisation, energy calibration, data-quality assessment, and preliminary emission-line investigation.

This is an evolving project, with further analysis and validation currently in progress.

## Research Objectives

- Explore and understand solar X-ray spectral observations.
- Investigate variations in spectra across different orbits and observing conditions.
- Perform energy calibration using known spectral reference lines.
- Examine possible elemental emission features associated with Mg, Al, and Si.
- Investigate the relationship between solar X-ray flux and spectral characteristics.
- Develop and evaluate methods for continuum estimation and emission-line detection.
- Understand the challenges involved in processing and interpreting real scientific datasets.

## Technologies and Tools

| Category | Tools |
|---|---|
| Programming | Python |
| Numerical Computing | NumPy |
| Data Analysis | Pandas |
| Visualisation | Matplotlib |
| Environment | Google Colab, Jupyter Notebook |
| Version Control | Git and GitHub |

## Repository Structure

```text
Planetary-Sciences/
│
├── notebooks/
│   ├── Week1+2.ipynb
│   └── Week2.ipynb
│
├── results/
│   ├── week1_flare_catalog.csv
│   └── week2_ratios_catalog (1).csv
│
└── README.md
```
## Work Completed So Far

### 1. Dataset Exploration
- Explored 250 practice spectra and their associated metadata.
- Investigated orbit IDs, exposure times, solar zenith angles, and XSM flux.
- Visualised metadata distributions and identified patterns across observations.

### 2. Energy Calibration
- Investigated reference spectral peaks using Ti-Kα, Mn-Kα, and Mn-Kβ.
- Estimated the relationship between detector channels and photon energy.
- Applied the calibration to solar X-ray spectra.

The calibration model used:

\[
E = g \times channel + offset
\]

### 3. Spectral Visualisation
- Generated individual spectral plots.
- Created heatmaps to explore spectral variations across observations.
- Investigated high-XSM-flux observations and orbit-wise patterns.

### 4. Data Quality Assessment
- Identified observations containing missing values.
- Investigated possible spectral shifts using the Si peak region.
- Examined how data quality affects subsequent analysis.

### 5. Preliminary Emission-Line Analysis
- Investigated Mg, Al, and Si energy regions.
- Defined line windows and continuum sidebands.
- Developed a preliminary line-scoring function.
- Tested the method on practice spectra and benchmark observations.

### 6. Exploratory Classification
- Explored four observational categories: night, quiet day, weak flare, and strong flare.
- Used solar zenith angle and XSM flux to investigate differences between observations.
- Generated an initial spectral analysis catalog.

These categories are exploratory and are not yet independently validated physical flare classifications.
 ### 7. Week 2 – Advanced Spectral Analysis
# 7.1 Statistical Spectral Fitting
- Applied Cash-statistic (C-stat) fitting to model Mg, Al, and Si emission lines.
- Estimated elemental line counts and Mg/Si and Al/Si intensity ratios.
- Analysed real flare observations R1 and R2.
# 7.2 Uncertainty Estimation
- Used Hessian-based covariance matrices to estimate parameter uncertainties.
- Applied bootstrap resampling to validate uncertainty estimates.
- Investigated parameter degeneracy, boundary constraints, and fitting reliability.
- Compared covariance-based and bootstrap-based uncertainties.
# 7.3 Ca-Kα Emission Analysis
- Investigated Ca-Kα emission in the 3.0–4.5 keV energy range.
- Compared spectral fits with and without a Gaussian Ca-Kα component at 3.691 keV.
- Used the change in Cash statistic (ΔC) to evaluate improvements in spectral fitting.
- Investigated the relationship between fitted Ca-Kα counts and XSM flare flux.
# 7.4 Key Findings
- Observed a positive correlation of approximately 0.7078 between XSM flare flux and fitted Ca-Kα counts.
- Identified potential Ca-Kα candidates using a provisional ΔC threshold.
- Found that uncertainty estimation is essential for interpreting elemental ratios reliably.
Note: The Ca-Kα candidate threshold is exploratory and requires further validation using more extensive null simulations.



## Project Outputs

The repository currently includes:

- **Jupyter Notebook:** Exploratory analysis, calibration, visualisation, and preliminary spectral investigation.
- **CSV Catalog:** A structured catalog containing 250 observations, their exploratory classifications, data-quality information, and preliminary line scores.

## Acknowledgements

This project uses educational and practice data associated with Chandrayaan-2 CLASS solar X-ray spectral analysis.

Acknowledgement to the dataset organisers, the CLASS instrument team, and the Chandrayaan-2 mission team for the scientific data and resources.

---

**Note:** This is an ongoing learning and research project. The methods, interpretations, and results are preliminary and may be refined as further analysis is conducted.
