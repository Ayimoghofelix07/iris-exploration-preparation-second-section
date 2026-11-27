# Explore and Prepare Flower Measurements — Week 2

This project explores and prepares the Iris flower measurement dataset from `scikit-learn` as part of the Week 2 Codar Tech Africa task, kept in its own repository separate from Week 1.

## Overview of the Work

The notebook starts by loading the Iris dataset into a DataFrame and saving an untouched copy (`df_original`) as the baseline reference. A separate working copy (`quality_demo`) is then created and used to introduce test data problems—a missing measurement, a non-positive value, and a duplicate row—verify detection checks, restore the original records, and confirm that `quality_demo` matches `df_original` again.

From there, the workflow moves into analysis on the clean data:
- Computing summary metrics with sample standard deviation (`ddof=1`)
- Grouping measurements by species
- Checking IQR spread and skewness, and mapping target codes to species names
- Generating 3 labeled plots (a histogram, a species-colored scatter plot, and a species box plot) while noting observations carefully without treating visual patterns as proof of causation
- Outlining a training-only data preparation plan (imputation, scaling, and avoiding data leakage) alongside key findings, limitations, out-of-dataset considerations, library versions, and acknowledgments

## Setup and How to Run

1. Create and activate a Python environment.
2. Install the required libraries:
   ```bash
   pip install -r requirements.txt