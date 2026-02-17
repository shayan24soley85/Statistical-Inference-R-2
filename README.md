# Statistical-Inference-R-2
Practical applications of statistics in System Scaling (CPU/Memory analysis) and Financial Forecasting (USD/IRR) using Bootstrapping methods in R.

# Statistical Computing: Scaling & Financial Forecasting

This repository contains statistical analysis projects implemented in **R**, focusing on predictive scaling for system resources and financial market forecasting using simulation methods.

## 📂 Project Overview

### 1. Predictive Scaling Analysis (`PS_Practical2_NB1.ipynb`)
Investigating the relationship between CPU and Memory usage to optimize server scaling.
- **Goal:** Analyze if high memory usage correlates with high CPU load using conditional probability.
- **Method:**
  - Probability Density Function (PDF) estimation using Kernel Density Estimation (KDE).
  - Visualization of conditional distributions ($P(CPU | Memory > 0.8)$).
- **Key Insight:** Determining whether memory spikes can predict CPU spikes for auto-scaling triggers.

### 2. Financial Forecasting with Bootstrapping (`PS_Practical2_NB2.ipynb`)
Predicting USD to IRR exchange rates using historical data and non-parametric simulation.
- **Data:** Historical exchange rates from `USD2Rials.csv`.
- **Method:**
  - **Bootstrapping:** Resampling daily returns to simulate thousands of potential future price paths.
  - **Prediction Intervals:** Calculating 95% confidence intervals for future prices.
- **Outcome:** A probabilistic forecast of currency fluctuation risks.

## 🛠 Technologies
- **Language:** R
- **Libraries:** `ggplot2`, `dplyr` (implied within notebooks).

## 🚀 How to Run
1. Clone the repository.
2. Ensure `USD2Rials.csv` is in the same directory as the notebooks.
3. Open files in Jupyter Notebook (with R kernel) or RStudio.

---
*Developed as part of the Probability & Statistics course (Fall 1404) at Sharif University of Technology.*
