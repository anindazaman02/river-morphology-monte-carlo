# Monte Carlo Simulation and Bootstrap Validation of River Length Trends

[![Language](https://img.shields.io/badge/Language-R%20%2F%20RStudio-blue?logo=r&logoColor=white)](https://www.r-project.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## 📌 Project Overview
This repository hosts an advanced non-parametric statistical computing pipeline written in R to assess the robustness of historical river morphodynamic trend lines. To address uncertainties and prevent overfitting inherent in small historical datasets, the script executes a **Monte Carlo simulation via Empirical Bootstrapping (10,000 iterations)**. This setup resamples the river channel lengths with replacement to extract an empirical probability distribution of the true rate of change ($\text{km}/\text{year}$).

---

## 📊 Methodological Framework & Pipeline

The script implements a four-stage simulation and empirical uncertainty modeling pipeline:

### 1. Initial Trend Baseline
* Streams multi-temporal spatial data metrics from an Excel workbook (`River length.xlsx`) using the `readxl` library.
* Establishes a standard parametric baseline using an Ordinary Least Squares (OLS) linear model (`lm(Length ~ Year)`).

### 2. Monte Carlo Bootstrapping Routine
* **Iterative Sampling:** Executes $10,000$ independent simulations (`replicate(n_iter, ...)`) utilizing a randomized pseudo-random seed constraint (`set.seed(123)`) to guarantee replication stability.
* **Resampling Matrix:** Generates random permutations of the empirical dataset matching the original sample size ($N$) **with replacement**.
* **Slope Extraction:** Re-fits the linear trajectory for each generated variant, isolating the empirical slope parameter ($\beta_1$) to build a comprehensive risk distribution.

### 3. Non-Parametric Quantile Calculation
* Computes the empirical mean and standard deviation of the resampled slopes.
* Extracts the strict **95% Confidence Intervals (CI)** via exact non-parametric percentile mapping (`quantile(slopes, probs = c(0.025, 0.975))`), avoiding standard assumptions of normal distribution.

### 4. Publication-Ready Output Generation
* **Spreadsheet Consolidation:** Outputs the raw 10,000 simulated slope iterations alongside summary statistics into a organized Excel ledger.
* **Graphical Presentation:** Uses `ggplot2` to compile a high-resolution, academic-standard histogram (300 DPI, Times New Roman layout) mapping the frequency of the slopes, overlayed with empirical boundaries (Mean and 95% CIs).

---

## 💻 Repository Structure & Usage

### File Directory
* `river_monte_carlo_simulation.R` — Main simulation code containing the R structural workflow.

### Prerequisites & Dependencies
To run this script locally, ensure you have R or RStudio active alongside the following packages:
```r
install.packages(c("readxl", "writexl", "ggplot2", "dplyr", "broom"))
