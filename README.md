# Historical Lottery Drawings: Exploratory Power BI Analysis

**Amber Marquiss**

## Overview
This project uses historical Powerball, Mega Millions and New York Pick 10 drawing records to demonstrate data transformation, exploratory visualization and statistical reasoning. The central question is whether historical frequencies provide evidence of predictive value in the selected comparisons. It is an educational descriptive analysis, not a prediction model or gambling strategy.

## Original dashboard scope

| Game | Drawing records |
| --- | ---: |
| Mega Millions | 2,285 |
| New York Pick 10 | 13,570 |
| Powerball | 1,617 |
| Total | 17,472 |

These are the totals displayed in the original dashboard, not counts from a current live data pull. Detailed Powerball comparisons cover 2022–2023.

## Deliverables
- [Dashboard preview (PDF)](dashboard_preview.pdf) — report pages viewable without Power BI.
- [Power BI Desktop report](lottery_analysis_dashboard.pbix) — interactive original model and visualizations.
- [Analysis report (PDF)](reports/lottery_analysis_report.pdf) — the original narrative, methods, findings and limitations.
- [Data source instructions](data/README.md) — official historical dataset links and reproducibility notes.

## Data and methods
Original public historical records were course-supplied extracts attributed to the New York state open data portal. See the [data instructions](data/README.md) for official data links. The exact original extracts are not bundled; refreshed data can have different dates, counts or structures.

Power Query transforms dates and numeric fields, separates special balls from main numbers, and builds drawing-level and number-level tables. The Power BI report compares birthday-range and odd/even counts, visualizes Powerball main-number frequencies in 2022–2023, and explores paired drawing averages.

## Findings
The selected games exhibit different descriptive distributions. In the 2022–2023 Powerball comparisons, frequent numbers did not consistently remain frequent, and consecutive recorded drawing averages show no obvious visual relationship. These are exploratory visual comparisons, not formal tests, evidence of predictability, or predictions of winning numbers.

## Open and refresh
1. Open the PDF preview to review the three original report pages.
2. If you have Power BI Desktop on Windows, open the PBIX to inspect its data model, visuals, and Power Query transformations.
3. To reproduce or refresh, obtain the historical extracts (see data instructions). Inspect the existing queries and change the source paths as needed via Transform data or Data source settings.
4. Review game-rule changes, draw dates, missing records and duplicate handling. Validate counts at drawing level and confirm main-number definitions before interpreting the refreshed charts.

The PBIX was renamed but the original model was not modified or refreshed. Imported data may be viewable without connecting to the original file paths.

## Limitations and ethical interpretation
Games differ in number pools, drawing size and historical rules. Main-number comparisons exclude special balls. A previous recorded drawing need not be the immediately preceding official drawing when source records are missing. The analysis does not establish independence, measure prediction performance on held-out drawings, or provide evidence of an advantage or a betting strategy. Historical counts do not describe how individual players choose numbers or spend money.

## Portfolio notes
Adapted from original graduate coursework. The Word narrative was converted to PDF, with its original charts and analysis retained and the week-number subtitle removed. Data sources are documented separately; raw data are not bundled.
