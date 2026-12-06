# Phase 3 Visualization and Analytics

Author: Matthew Meede

This submission is complete and addresses all Phase 3 sections. No required sections are missing.

## Submission
- phase3.ipynb: Executed notebook with title, linked contents, overview dashboard, four main visualizations with purpose and interpretation, correlation and multiple regression, diagnostic plots and sensitivity analysis, explicit hypothesis assessment, final insights, limitations, and sources.

- requirements.txt: Optional package list for reproducing the analysis locally; it is not required to view saved notebook outputs.

## Phase 2 feedback addressed
The notebook shows whitespace change counts and before/after category frequencies; audits configurations repeated on make, model, year, engine size and transmission; identifies varying fields and consumption-only differences; preserves legitimate fuel variants; and introduces engine size bands used in a visualization.

## Running
Use Python with pandas, NumPy, Matplotlib, SciPy, statsmodels, IPython, and Jupyter. Restart the kernel and run all cells. The notebook first reads ../Data/my2015-2024-fuel-consumption-ratings.csv. If unavailable it reads the official public download URL (internet required). No datasets are written to disk by the notebook and none need be uploaded to the school account. Saved outputs include all charts and results. No supporting scripts are required. Runtime versions and the source SHA256 are recorded inside the notebook.

## Method
Gasoline codes X and Z, model years 2015–2024, including conventional gasoline hybrids. Both SUV classes map to SUV; only Compact maps to Compact. Original class labels are preserved. Correlation describes association; regression adjusts for engine size, class, year and fuel code with uncertainty clustered by make and model name. Findings are not causal and records are not weighted by sales.

## Sources
Natural Resources Canada: https://open.canada.ca/data/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64

Contains information licensed under the Open Government Licence – Canada:
https://open.canada.ca/en/open-government-licence-canada/

## Main findings
The hypothesis is supported for the analysed snapshot. Pearson r is 0.831. The unadjusted SUV–compact mean gap is 1.87 L/100 km; the adjusted contrast is 1.23 L/100 km (clustered 95% interval 1.05–1.40). These are associations, not causal effects. See the notebook for sensitivity results and limitations.
