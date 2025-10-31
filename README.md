# HIV Transmission Simulation Project

## Overview

This project simulates HIV transmission dynamics among Men Who Have Sex with Men (MSM) in Chongqing, China, using compartmental models. The study compares three different simulation approaches (deterministic and two stochastic models) with real-world epidemiological data from 2011 to 2018.

## Background

HIV transmission among MSM has become a significant public health concern in China, particularly in Chongqing municipality, which has one of the highest HIV prevalence rates among MSM in the nation (13.8%, ranging from 10% to 23% between 2001 and 2018). This project focuses on modeling HIV progression in this high-risk population using the SI (Susceptible-Infectious) compartmental model framework.

## Objectives

- Model HIV transmission dynamics among MSM in Chongqing from 2011 to 2018
- Compare deterministic and stochastic modeling approaches
- Validate simulation results against real-world epidemiological data
- Investigate the factors affecting HIV transmission patterns

## Model Description

### Population Parameters

- **Total Population (N)**: 16,767 (estimated MSM population in Chongqing in 2011)
- **Initial Infectious (I₀)**: 2,263 (13.4% of total population)
- **Initial Susceptible (S₀)**: 14,504
- **Simulation Period**: 96 months (2011-2018)

### Key Parameters

- **λₜ**: Probability of transitioning from Susceptible (S) to Infectious (I) compartment
- **kₛ**: Number of sexual contacts per unit time (0.66-1.16, mean 0.91 per month)
- **pcₜ**: Probability of infection per contact (0.01-0.2, mean 0.105 per month)
- **Mortality Rate**: 0.057-0.082 per year (first 2 years), 0.082-0.143 per year (subsequent years)

### Models Implemented

1. **Deterministic Model**: Uses fixed mean parameter values to model average population behavior
2. **Stochastic Model 1**: Incorporates randomness in compartment transitions using binomial distributions while keeping parameters fixed
3. **Stochastic Model 2**: Introduces parameter uncertainty by sampling parameters from uniform distributions at each time step

## Model Equations

### Transmission Rate
$$\lambda_t = 1 - \exp\left\{- k_s \times pc_t \times \frac{I_{t-1}}{N}\right\}$$

### Compartment Updates
- $S[t] = S[t - 1] - \lambda_t[t] \cdot S[t - 1]$
- $I[t] = I[t - 1] + \lambda_t[t] \cdot S[t - 1] - D_{ID}[t]$
- $Dea[t] = Dea[t - 1] + D_{ID}[t]$

Where $D_{ID}[t]$ represents deaths from the infectious compartment.

## File Structure

```
HIV_Project/
├── StatFinaVersionlProject.Rmd    # Main R Markdown file with complete analysis
├── StatFinaVersionlProject.pdf    # Compiled PDF report
└── README.md                      # This file
```

## Requirements

### R Packages

The project requires the following R packages:

- `magrittr`: Pipe operator for R
- `dplyr`: Data manipulation
- `ggplot2`: Data visualization
- `gridExtra`: Arrange multiple plots

Install packages using:
```r
install.packages(c("magrittr", "dplyr", "ggplot2", "gridExtra"))
```

## Usage

1. Open `StatFinaVersionlProject.Rmd` in RStudio or your preferred R environment
2. Install required packages (see Requirements section)
3. Knit the document to generate the PDF report or HTML output
4. The code includes:
   - Deterministic simulation function
   - Stochastic simulation functions (Model 1 and Model 2)
   - Data visualization code
   - Comparison with real-world data

## Key Findings

The simulations revealed several important patterns:

- All three models show an initial peak in new infections followed by a declining trend
- This differs from real-world data, which shows consistently increasing new infections
- Potential reasons for discrepancies include:
  - Fixed population size in simulations vs. growing/changing population in reality
  - Challenges in accurately capturing real-world transmission patterns
  - Parameter uncertainty and model limitations

## Authors

- Yifei Chen
- Lily Huang

## Date

May 5, 2024

## References

Key references include:

1. Lu et al. (2020). Trends of HIV, Syphilis and Hepatitis C infections among Men Who have Sex with Men (MSM) in Chongqing, China
2. Li et al. (2016). Mortality among people living with HIV and AIDS in China
3. Guo et al. (2013). Estimating the size of HIV key affected populations in Chongqing, China
4. Zhao (2011). A survey of BED HIV-1 incidence among MSM in Chongqing of China

For complete references, see the full report in `StatFinaVersionlProject.Rmd`.