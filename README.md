# CPS Selective Enrollment High School Admissions Analysis

A comprehensive statistical analysis of the Chicago Public Schools (CPS) Selective Enrollment High School (SEHS) admissions process, combining Maximum Likelihood Estimation (MLE) for parameter recovery with Monte Carlo simulation for admission probability estimation.

## Overview

CPS publishes cutoff scores and average scores for admitted students, but these statistics are **truncated**—they only reflect students who were admitted, not the full applicant pool. This project reverse-engineers the hidden population parameters (mean μ and standard deviation σ) for each school and tier using MLE on truncated normal distributions.

### Key Findings

1. **The Tier System Creates Massive Score Advantages (40-186 points)**
   - Lane Tech: Tier 1 cutoff is 113 points lower than Tier 4
   - Northside: Tier 1 cutoff is 186.5 points lower than Tier 4
   - This is the policy working as designed, but the magnitude is striking

2. **Published Averages Are Systematically Misleading (~100-300 points)**
   - CPS publishes the mean of *admitted* students, not all applicants
   - MLE reveals true applicant pool means are 100-300 points lower
   - A parent seeing "average: 876" might think their 800-scoring child is below average—in reality, 800 is likely well above the true population mean

3. **Two Distinct SEHS Systems Exist**
   - **Elite schools** (Payton, Northside, Young, Jones, Lane): T4 σ ≈ 15-25, extremely tight competition
   - **Regional schools** (Lindblom, King, South Shore, etc.): T4 σ ≈ 60-100, much wider distributions

4. **Northside T4 is the Most Competitive**
   - MLE-recovered σ = 3.4, meaning virtually all admitted T4 students score 890-897
   - This is the tightest distribution in the entire system

## Methodology

### MLE for Truncated Distributions

For a normal distribution $X \sim \mathcal{N}(\mu, \sigma^2)$ truncated to $[c, M]$ (where $c$ is the cutoff and $M = 900$), the expected value is:

$$\mathbb{E}[X \mid X \geq c] = \mu + \sigma \cdot \frac{\phi(\alpha)}{\Phi(-\alpha)}$$

where $\alpha = (c - \mu)/\sigma$, and $\phi$, $\Phi$ are the standard normal PDF and CDF.

We use **dual-constraint MLE**:
1. Match the observed truncated mean (published average)
2. Match the implied acceptance rate (seats / applicants)

This uniquely identifies both μ and σ.

### Monte Carlo Admission Simulator

The simulator estimates $P(\text{Admission to school } s \mid \text{Score} = x, \text{Tier} = t)$ by:

1. Generating ~2,000 simulated applicants with scores drawn from calibrated skew-normal distributions
2. Running the CPS serial dictatorship matching algorithm (30% rank-based, 70% tier-based)
3. Repeating 100 times per school to estimate admission probabilities

## Contents

- `sehs_analysis_notebook.ipynb` - Complete Jupyter notebook containing:
  - MLE parameter recovery for all 11 SEHS schools
  - Monte Carlo admission probability simulator
  - Statistical framework with formal notation
  - Animated visualization of the matching process
  - Key findings and policy implications
  - Publication-quality visualizations

## The 11 Selective Enrollment High Schools

| School | Seats | T4 Cutoff (2024) | MLE T4 μ | MLE T4 σ |
|--------|-------|------------------|----------|----------|
| Walter Payton | 350 | 898 | 770.0 | 81.9 |
| Northside | 300 | 893 | 887.7 | 3.4 |
| Whitney Young | 350 | 880 | 844.1 | 23.5 |
| Jones | 375 | 864 | 838.8 | 16.5 |
| Lane Tech | 1200 | 859 | 830.6 | 18.7 |
| Lindblom | 300 | 792 | 671.4 | 86.5 |
| Hancock | 250 | 773 | 659.2 | 81.6 |
| Brooks | 350 | 766 | 663.1 | 73.8 |
| King | 250 | 774 | 690.3 | 60.1 |
| Westinghouse | 300 | 737.5 | 603.1 | 96.4 |
| South Shore | 200 | 711 | 590.1 | 87.7 |

## Requirements

```
numpy
pandas
scipy
matplotlib
seaborn
```

## Usage

Open `sehs_analysis_notebook.ipynb` in Jupyter and run all cells. The Monte Carlo simulator will prompt for:
- Composite score (400-900)
- Tier (1-4)

It will output admission probabilities for all 11 schools.

## Mathematical Details

See the "Statistical Framework" section in the notebook for:
- Formal random variable definitions
- Skew-normal score distribution model
- Serial dictatorship mechanism formalization
- Monte Carlo estimator properties and confidence intervals
- Assumptions and limitations

## Data Sources

- **CPS Official**: "cps 2024 cutoffs.pdf" (released 3/14/2025)
- **Historical**: Chicago School Options forums, SelectivePrep
- **Geographic**: Google Maps, CPS school locator

## License

MIT

## Author

Andrew Hood
