# Treatment Intensity and Functional Disability Trajectories in Adults with Diabetes

A longitudinal analysis investigating selective survival bias in ADL disability trajectories among adults with diabetes using Health and Retirement Study (HRS) data (2016-2022).

## 🔍 Project Overview

This study demonstrates that apparent improvements in functional disability over time among aging adults with diabetes are primarily artifacts of selective survival rather than true within-person functional change. Standard longitudinal models showed steep declines in disability, but when restricted to 6-year survivors, trajectories became flat, revealing stable disability levels.

### Key Findings

- **Differential mortality by treatment intensity**: 34% (insulin) vs 20% (oral medications) over 6 years
- **Baseline disability predicted mortality**: Decedents had mean ADL score of 1.70 vs 0.68 for survivors (p<0.001)
- **Selective survival bias**: Full-sample models showed -0.68 point improvement for insulin users over 6 years, but survivor-only models showed 0.00 change
- **Methodological implication**: Longitudinal disability research must account for informative censoring through mortality

## 📊 Methods

- **Data Source**: Health and Retirement Study (HRS) Waves 13-16 (2016-2022)
- **Sample**: 4,450 adults aged ≥40 with diagnosed diabetes
- **Outcome**: Activities of Daily Living (ADL) score (0-6 scale)
- **Analysis**:
  - Linear mixed-effects models with random intercepts and slopes
  - Kaplan-Meier survival analysis
  - Cox proportional hazards models
  - Sensitivity analysis comparing full sample vs 6-year survivors

## 🛠️ Technologies Used

- **R 4.3.1** with packages:
  - `lme4`, `lmerTest` - Linear mixed-effects models
  - `survival`, `survminer` - Survival analysis and Kaplan-Meier curves
  - `tidyverse` - Data manipulation and visualization
  - `ggplot2`, `patchwork` - Publication-quality figures

## 📁 Repository Structure
```
├── code/
│   └── analysis.Rmd           # Complete R Markdown analysis pipeline
├── figures/                    # Publication-ready figures
├── tables/                     # Summary tables (CSV format)
├── report/
│   └── Final_Report.pdf       # Complete analysis report
└── README.md
```

## 🔒 Data Availability

This analysis uses **restricted-use data** from the Health and Retirement Study (HRS), which cannot be publicly shared. The HRS is sponsored by the National Institute on Aging (grant number NIA U01AG009740) and conducted by the University of Michigan.

**To replicate this analysis:**
1. Apply for HRS data access at: https://hrs.isr.umich.edu/
2. Download the RAND HRS Longitudinal File
3. Run the provided R Markdown code with your authorized data access

## 📈 Key Visualizations

### Kaplan-Meier Survival Curves
Shows differential mortality by treatment intensity, with early divergence demonstrating that insulin users had significantly lower survival rates.

### Sensitivity Analysis
Compares ADL trajectories in full sample (solid lines) vs 6-year survivors only (dashed lines), revealing that apparent improvements in the full sample disappear when restricted to survivors.

## 💡 Clinical and Research Implications

1. **For clinicians**: Baseline functional status is a strong predictor of mortality in adults with diabetes
2. **For researchers**: Standard longitudinal models can produce misleading results when mortality is substantial and correlated with outcomes
3. **For methodology**: Sensitivity analyses comparing full-sample vs survivor-only estimates should be routine in aging research

## 📚 Citation

If you use methods or findings from this analysis, please cite:
```
Pitogo, R. M. (2024). Treatment Intensity and Functional Disability Trajectories 
in Adults with Diabetes: A Longitudinal Analysis of Selective Survival. 
UCLA Fielding School of Public Health, Biostatistics 203A.
```

## 🏥 About This Project

This project was completed as part of BIOSTAT 203A (Fall 2024) at UCLA Fielding School of Public Health, Master of Data Science in Health program.

**Skills Demonstrated:**
- Longitudinal data analysis with mixed-effects models
- Survival analysis and mortality risk assessment  
- Handling missing data and informative censoring
- Sensitivity analysis for robust inference
- Data visualization for statistical communication
- Working with large-scale restricted health survey data

## 📧 Contact

Rica Pitogo | ricapitogo@gmail.com | [LinkedIn](https://www.linkedin.com/in/rica-mae-pitogo-a7aa10193/)

---

*Note: This is an academic project demonstrating biostatistical methods. Findings should not be used for clinical decision-making without further validation.*