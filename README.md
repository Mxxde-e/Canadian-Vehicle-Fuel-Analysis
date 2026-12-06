# Canadian Vehicle Fuel Analysis

An analysis of engine size, vehicle class, and rated fuel consumption among gasoline vehicle configurations offered in Canada, model years 2015–2024. Created for CSCI 2227.

## Findings

- Engine size and combined consumption have a positive correlation (Pearson r = 0.831).
- SUVs average 11.16 L/100 km versus 9.29 for compacts: a 1.87 L/100 km unadjusted gap.
- Adjusting for engine size, model year, and fuel code gives an SUV–compact contrast of 1.23 L/100 km (make-model clustered 95% interval 1.05–1.40).
- SUVs have the higher mean in all ten model years. Configuration and influence sensitivity checks preserve the directions of the adjusted associations.

The hypothesis is supported for this source snapshot. These are descriptive and model-based associations, not causal effects or sales-weighted estimates of the Canadian fleet.

## Project structure

- `Phase1/phase1.pdf`: Submitted research proposal.
- `Phase2/phase2.ipynb`: Submitted data-wrangling notebook.
- `Phase2/README.md`: Phase 2 submission and reproduction notes.
- `Phase3/phase3.ipynb`: Completed, executed final analysis, with linked contents, an overview, four main visualizations, statistical analyses, diagnostics, hypothesis assessment, and final insights.
- `Phase3/README.md`: Final submission details and instructions.
- `Phase3/requirements.txt`: Python analysis packages.
- `Data/my2015-2024-fuel-consumption-ratings.csv`: Original source snapshot.

## Reproduce the final analysis

Open `Phase3/phase3.ipynb` in Jupyter and run all cells from a restarted kernel. The relative path expects the folder structure above. Without the local CSV, the notebook reads the official public URL and requires internet access. The notebook records the source SHA256 and package versions. All charts and tables are embedded in the saved notebook, with no external image or script dependencies.

Use Python with pandas, NumPy, Matplotlib, SciPy, statsmodels, IPython and Jupyter. Dependencies are listed in `Phase3/requirements.txt`. No raw or cleaned dataset is written to the school server by the notebook.

## Data preparation and quality

The source has 10,060 records. The analysis retains 9,495 regular/premium gasoline records for 2015–2024, including conventional gasoline hybrids. Both original SUV classes map to SUV, while only Compact maps to Compact. Original class labels remain available.

The final notebook addresses Phase 2 feedback: 21 model labels have surrounding whitespace removed, before/after counts are shown, configuration repeats are audited beyond exact duplicates, legitimate fuel variants are preserved, and engine displacement bands are added and visualized. A one-record-per-configuration sensitivity check assesses the remaining gasoline repeats.

## Limitations

Records represent configurations, not sales or drivers. Ratings reflect standardized tests, not actual driving. Engine bands are analyst-defined; annual fuel estimates assume 15,000 km. Regression uses an additive common engine-size slope and omits factors such as weight and power. Residual structure and heavy tails limit the model. No out-of-sample forecasting accuracy is claimed.

## Source and licence

Natural Resources Canada fuel consumption ratings:
https://open.canada.ca/data/dataset/98f1a129-f628-4ce4-b24d-6f16bf24dd64

Contains information licensed under the Open Government Licence – Canada:
https://open.canada.ca/en/open-government-licence-canada/

The source-data licence applies to the dataset. No separate licence has been selected for the project code or writing.
