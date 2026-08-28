# River Length Trend Validation (Monte Carlo Bootstrapping)

[![Language](https://img.shields.io/badge/Language-R-blue)](https://www.r-project.org/)

## Overview
This is an R script I wrote to validate historical river length trends using a Monte Carlo bootstrapping simulation. Because historical spatial datasets often have small sample sizes, a standard linear regression can sometimes be overly sensitive to outliers. 

To see how robust the trend actually is, this script resamples the data 10,000 times to build an empirical probability distribution of the river's rate of change (km/year).

## How the Script Works
The workflow is designed to test the stability of the baseline trend:

* **Baseline Model:** It starts by reading the raw data from an Excel file and fitting a standard linear model.
* **Bootstrapping (10,000 Iterations):** The script randomly resamples the dataset with replacement 10,000 times. For every single iteration, it recalculates the linear slope. (I set a random seed so the results are perfectly reproducible).
* **Confidence Intervals:** Instead of assuming the data follows a normal bell curve, it calculates the strict empirical 95% Confidence Intervals directly from the distribution of those 10,000 slopes.
* **Outputs & Plotting:** It exports all 10,000 simulated slopes and the summary statistics to an Excel file. It also uses `ggplot2` to generate a high-resolution histogram showing the slope distribution, the mean, and the 95% CI boundaries.

## How to Run It
You will need R and RStudio installed, along with these packages:
```r
install.packages(c("readxl", "writexl", "ggplot2", "dplyr", "broom"))
