# infant-allergy-supplementation-meta-analysis
R Markdown pipeline for random-effects meta-analysis of maternal and early-life nutritional supplementation and offspring allergic outcomes.
# Maternal and Early-Life Nutritional Supplementation and Offspring Allergic Outcomes

This repository contains the reproducible R Markdown pipeline for a random-effects meta-analysis of maternal and early-life nutritional supplementation and allergic outcomes in offspring.

The analysis includes:

- outcome-family random-effects meta-analysis
- follow-up-stratified random-effects meta-analysis
- supplement-specific random-effects meta-analysis
- exploratory three-level multilevel meta-analysis
- evidence maps and summary forest plots

## Files

- `public_github_meta_analysis_pipeline.Rmd`: main reproducible analysis pipeline
- `data/MA_ready_infant_supplementation_allergy.xlsx`: analysis-ready extracted dataset

## Software

Analyses were conducted in R using `metafor`, `clubSandwich`, `dplyr`, `ggplot2`, `readxl`, and related packages.
