# Cognifyz Data Visualization Internship

## Project Overview
This repository contains the work completed for the Cognifyz Technologies Data Visualization internship tasks using Microsoft Excel. The project explores a sample investment-preferences dataset and presents findings through charts, correlation analysis, and an interactive dashboard.

## Tools Used
- Microsoft Excel
- PivotTables and PivotCharts
- Excel formulas
- Slicers and dashboard filters

## Project Structure
```text
Cognifyz_Data_Visualization_Internship/
├── 01_Dataset/
│   ├── Data_set 2.csv
│   └── Data_set 2_Original_Backup.csv
├── 02_Level_1_Beginner/
│   ├── Task_1_Gender_Analysis.xlsx
│   └── Task_2_Investment_Preferences.xlsx
├── 03_Level_2_Intermediate/
│   ├── Task_3_Savings_Objectives.xlsx
│   └── Task_4_Duration_Expectations.xlsx
├── 04_Level_3_Advanced/
│   ├── Task_5_Correlation_Analysis.xlsx
│   └── Task_6_Interactive_Dashboard.xlsx
├── 05_Final_Submission/
│   ├── Screenshots/
│   └── LinkedIn_Post/
│       ├── LinkedIn_Post.txt
│       └── Project_Description.txt
└── README.md
```

## Tasks Completed

### Level 1 – Beginner
1. **Gender Distribution:** Counted male and female participants and visualized the distribution.
2. **Investment Preferences:** Analyzed investment avenues and reasons for choosing them.

### Level 2 – Intermediate
3. **Savings Objectives and Information Sources:** Analyzed participants' savings goals and sources of investment information.
4. **Investment Duration and Expected Returns:** Examined investment time horizons and expected return categories.

### Level 3 – Advanced
5. **Correlation Analysis:** Explored relationships among age, investment duration, and expected returns using coded ordinal categories, scatter plots, and a bubble chart.
6. **Interactive Dashboard:** Created PivotCharts and connected slicers to filter the dashboard.

## Dataset Notes
- The dataset contains 40 respondent records.
- Duration and expected-return categories were represented with ordinal codes for correlation analysis.
- Correlations involving these codes should be interpreted cautiously because the categories are ordinal, not continuous measurements.
- Correlation does not establish causation.

## Key Findings
- Gender: 25 male respondents (62.5%) and 15 female respondents (37.5%).
- Savings objectives: Retirement Plan 24 (60%), Health Care 13 (32.5%), Education 3 (7.5%).
- Information sources: Financial Consultants 16 (40%), Newspapers and Magazines 14 (35%), Television 6 (15%), Internet 4 (10%).
- Investment duration: Less than 1 year 2 (5%), 1–3 years 18 (45%), 3–5 years 19 (47.5%), More than 5 years 1 (2.5%).
- Expected returns: 10%–20% 3 (7.5%), 20%–30% 32 (80%), 30%–40% 5 (12.5%).

## Correlation Results
| Variable Pair | Correlation |
|---|---:|
| Age vs. Investment Duration | +0.0765 |
| Age vs. Expected Returns | -0.0896 |
| Investment Duration vs. Expected Returns | +0.2715 |

These values indicate very weak relationships for the first two comparisons and a weak positive relationship for investment duration versus expected returns. They should not be interpreted as evidence of causation.

## How to View
Open the relevant `.xlsx` workbook in Microsoft Excel. For the interactive dashboard, open `04_Level_3_Advanced/Task_6_Interactive_Dashboard.xlsx` and use the slicers to filter the PivotCharts.

## Acknowledgement
This work was completed as part of the Cognifyz Technologies Data Visualization internship tasks.
