# Project Data: Sales Performance & Customer Conversion Analysis

An Excel analytics project exploring client lead outcomes and paid conversion patterns across sales representatives, customer demographics, product categories, inspection status, location, and time.

## Project objective

The objective is to understand how recorded payment outcomes vary across key business dimensions and identify areas that may warrant further investigation by the sales team.

The analysis uses the `sales_dataset` worksheet in the supplied workbook.

## Dataset overview

- **Records:** 225
- **Fields:** 9
- **Paid records:** 100
- **Not-paid records:** 125
- **Overall paid conversion rate:** 44.4%
- **Date coverage:** August 2023

Each row represents a client lead. The outcome field is `Sales`, with values `Paid` and `Not Paid`.

## Key findings

### Overall performance

The dataset contains 225 client records. 100 are marked Paid and 125 are marked Not Paid, resulting in an overall paid conversion rate of **44.4%**.

### Conversion by state

| State | Paid / Total | Paid conversion |
|---|---:|---:|
| Lagos | 67 / 132 | 50.8% |
| Rivers  | 33 / 93 | 35.5% |

### Conversion by product

| Product | Paid / Total | Paid conversion |
|---|---:|---:|
| Commercial | 36 / 104 | 34.6% |
| Industrial | 0 / 22 | 0.0% |
| Residential | 64 / 99 | 64.6% |

### Conversion by inspection status

| Inspection | Paid / Total | Paid conversion |
|---|---:|---:|
| No | 6 / 54 | 11.1% |
| Yes | 94 / 171 | 55.0% |

### Conversion by sales representative

| Sales representative | Paid / Total | Paid conversion |
|---|---:|---:|
| Ahmed | 5 / 22 | 22.7% |
| Chioma | 20 / 48 | 41.7% |
| Chukwudi | 18 / 43 | 41.9% |
| Funmi | 28 / 49 | 57.1% |
| Ngozi | 15 / 21 | 71.4% |
| Olumide | 14 / 42 | 33.3% |

### Conversion by client gender

| Client gender | Paid / Total | Paid conversion |
|---|---:|---:|
| Female | 27 / 124 | 21.8% |
| Male | 73 / 101 | 72.3% |

### Conversion by week of month

| Week | Paid / Total | Paid conversion |
|---|---:|---:|
| week 1 | 15 / 29 | 51.7% |
| week 2 | 23 / 53 | 43.4% |
| week 3 | 24 / 52 | 46.2% |
| week 4 | 19 / 44 | 43.2% |
| week 5 | 19 / 47 | 40.4% |

## Workbook contents

The original workbook is stored at [`workbook/PROJECT_DATA_ROSPER.xlsx`](workbook/PROJECT_DATA_ROSPER.xlsx).

It contains a dashboard, the main `sales_dataset` table, a `Detail1` sheet, and supporting analysis worksheets covering state, conversion rate, inspection decision, sales person, client gender, product, week data, and secondary hypotheses.

## Tools and techniques

- Microsoft Excel
- Data organization and review
- PivotTables and summary analysis
- Dashboard reporting and visual presentation
- Conversion-rate calculations
- Comparative analysis across business categories

This repository documents an Excel project. It does not claim that Python, SQL, or another tool was used to build the workbook.

## Repository structure

```text
Project_Data_Sales_Analysis/
├── README.md
├── .gitignore
├── workbook/
│   └── PROJECT_DATA_ROSPER.xlsx
├── data/
│   └── README.md
└── docs/
    ├── DATA_DICTIONARY.md
    └── FINDINGS_AND_LIMITATIONS.md
```

## How to use

1. Download or clone this repository.
2. Open `workbook/PROJECT_DATA_ROSPER.xlsx` in Microsoft Excel.
3. Start with the `DASHBOARD` worksheet.
4. Review the supporting worksheets to understand the breakdowns.
5. If the source data is updated, refresh relevant PivotTables and verify that dashboard calculations update correctly.

A desktop version of Microsoft Excel is recommended for best compatibility with workbook features such as PivotTables, slicers, charts, and dashboard formatting.

## Recommendations for further investigation

1. Investigate the Industrial product category, which has no Paid outcomes in the main dataset.
2. Review the difference in outcomes between leads with and without recorded inspections.
3. Compare sales representatives using both conversion rate and lead volume.
4. Investigate location-level differences in paid conversion.
5. Extend the analysis to additional months to determine whether the observed patterns persist.

## Limitations and responsible interpretation

- These results are descriptive associations, not proof of causation.
- The dataset covers one month only, so it cannot establish long-term trends.
- Differences between sales representatives may reflect lead assignment, customer mix, or other factors not included in the data.
- Large differences across demographic groups should be investigated for data quality, process differences, and potential bias before operational decisions are made.
- The workbook includes both `sales_dataset` and `Detail1`. They may contain overlapping records. Do not append them without checking for duplicates.
- Review the workbook for confidential or proprietary information and confirm permission before publishing it publicly.

## Author

**Rosper**

Add your professional name, LinkedIn profile, and contact details here before publishing.

## Disclaimer

This project is for educational and portfolio demonstration purposes. Findings reflect only the supplied dataset and should not be treated as a complete assessment of business performance.
