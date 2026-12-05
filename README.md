 # OSHA Severe Injury Analysis (2015–2025)

## Project Overview

This end-to-end data analytics project examines 106,827 OSHA severe injury reports to identify occupational injury patterns, industry concentrations, geographic distributions, and temporal trends.

The project integrates Python, SQL, SQLite, and Power BI with structured data quality assurance and cross-platform validation.

## Project Objectives

- Identify industries with high reported injury counts.
- Analyze injury types, events, and affected body parts.
- Evaluate geographic and seasonal injury patterns.
- Develop interactive Power BI dashboards.
- Validate reporting consistency across analytical platforms.
- Provide data-driven workplace safety recommendations.

## Tools and Technologies

| Tool | Application |
|---|---|
| Python | Data preparation and exploratory analysis |
| Pandas | Data cleaning and transformation |
| Google Colab | Notebook development |
| SQL | Data aggregation and analytical queries |
| SQLite | Database management and reporting views |
| Power BI | Interactive dashboards and reporting |
| DAX | KPI calculations and analytical measures |
| GitHub | Project documentation and version control |

## Dataset Overview

- Source: OSHA Severe Injury Reports
- Reporting period: 2015–2025
- Records analyzed: 106,827
- Original variables: 28
- Prepared reporting variables: 33

[Official OSHA Data Source](https://www.osha.gov/severe-injury-reports)

## Project Methodology

1. Data collection and exploratory analysis
2. Missing-value and duplicate investigations
3. Data cleaning and transformation
4. SQLite database development
5. SQL analysis and reusable reporting views
6. Power BI dataset preparation
7. Interactive dashboard development
8. Data validation and corrective action
9. Executive reporting and recommendations

## Key Findings

| Metric | Result |
|---|---:|
| Severe Injury Reports | 106,827 |
| Hospitalizations | 87,214 |
| Amputations | 28,160 |
| Eye Loss | 35 |
| Manufacturing Injury Reports | 34,686 |
| Highest Reporting State | Texas — 17,605 |
| Highest Reporting Year | 2018 — 11,156 |
| Highest Reporting Month | July — 9,888 |

Manufacturing accounted for approximately 32.5% of all severe injury reports. Texas and Florida collectively accounted for approximately 27.5% of reported incidents.


## Power BI Dashboards

### Industry & Injury Analysis

![Industry and Injury Analysis Dashboard](OSHA_Industry_Injury_Dashboard.png)

- Injury severity KPIs
- Industry sector analysis
- Injury type distribution
- Injury event analysis
- Affected body part analysis
- Interactive slicers
- Workplace safety insights

### Geographic & Injury Trends

![Geographic and Injury Trends Dashboard](OSHA_Geographic_Trends_Dashboard.png)

- Annual severe injury trends
- Top 10 states by reported injuries
- Monthly injury patterns
- Annual hospitalization and amputation trends
- Geographic and temporal insights

[View Power BI Dashboard Report (PDF)](OSHA_Severe_Injury_Analysis.pdf)


## Data Quality and Validation

A structured quality assurance process was implemented to evaluate data integrity and reporting consistency.

| Validation Category | Checks Passed |
|---|---:|
| CSV Export Validation | 10 |
| Industry and Injury Analysis | 40 |
| Annual Severe Injury Reports | 11 |
| Annual Hospitalizations | 11 |
| Annual Amputations | 11 |
| Top 10 States | 10 |
| Monthly Severe Injury Reports | 12 |
| Total | 105 |

- Documented checks passed: 105
- Reported failures: 0
- Documented pass rate: 100%

The overall summary includes 40 previously documented industry validation results.

A corrective action process was documented to investigate reporting discrepancies, identify root causes, implement corrections, and reconcile SQL and Power BI results.

## SQL Database Development

Three reusable SQL reporting views were developed:

- vw_annual_trends
- vw_industry_summary
- vw_safety_kpis

These views support standardized aggregation, KPI reporting, and analytical validation.

## Recommendations

- Prioritize machinery safety and hand injury prevention.
- Investigate injury concentrations within manufacturing.
- Evaluate potential seasonal workplace injury patterns.
- Investigate geographic differences using workforce-adjusted injury rates.
- Maintain standardized data quality and reporting validation procedures.

## Project Files

- [Python and SQL Analysis Notebook](OSHA_Workplace_Safety_Analysis.ipynb)
- [Power BI Dashboard Report](OSHA_Severe_Injury_Analysis.pdf)

## Reproducibility

1. Download the original dataset from the OSHA website.
2. Open the project notebook in Google Colab.
3. Upload the required source dataset.
4. Update file paths as necessary.
5. Execute the notebook cells sequentially.

## Data Limitations

- The dataset covers federal OSHA jurisdiction.
- Workplace fatalities are excluded.
- Reported counts are not adjusted for workforce size or exposure.
- Reported injury counts should not be interpreted as injury rates.
- Full-year reporting completeness for 2025 has not been independently verified.
- Validation confirms consistency for the metrics tested rather than independent accuracy of every source record.

## Skills Demonstrated

Python | Pandas | SQL | SQLite | Power BI | DAX | Data Cleaning | Exploratory Data Analysis | Data Visualization | Data Quality Assurance | Root Cause Analysis | Corrective Action | Public Health Analytics | Occupational Safety Analytics

## Conclusion

This project demonstrates an end-to-end analytics workflow that combines technical analysis, business intelligence, data quality assurance, and actionable reporting to support occupational health and workplace safety decision-making.
