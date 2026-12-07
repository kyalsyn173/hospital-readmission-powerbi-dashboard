# Hospital Readmission Dashboard (Power BI)

Interactive Power BI dashboard analyzing 30-day hospital readmission among patients with diabetes: 100,114 encounters across 130 US hospitals, 1999-2008.

## Video walkthrough
- Play the file in this repository: [Watch the walkthrough](video/walkthrough.mp4)

## Key findings
- Readmission within 30 days rises from 8.6% (no inpatient visits in the prior year) to 40.3% (6 or more). The overall rate is 11.3%.
- Diabetes as the primary diagnosis has the highest rate by diagnosis group (13.1%).
- Medication and insulin changes are associated with higher rates, likely reflecting illness severity. These are associations, not causes.

## Screenshots
![Readmission risk](images/readmission_risk.png)
![Key insights](images/key_insights.png)
![Overview](images/overview.png)
![Utilization](images/utilization.png)
![Data and methods](images/methods.png)

## Files
- `dashboard/`: Power BI file (.pbix) and PDF export
- `data/`: source data
- `video/`: screen recording walkthrough

## How to open the dashboard
1. Install Power BI Desktop (free) and open the .pbix file.
2. Update the data path: Transform data → Data source settings → Change Source, and point it to the CSV in `data/`.

## Methods in brief
Excluded 1,652 encounters where the patient died during the stay. The 30-day readmission rate is encounters marked `<30` divided by all encounters. Diagnoses and prior-year inpatient visits are grouped into broad categories, and groups with fewer than 100 encounters are hidden. See the Data & Methods page in the dashboard for limitations.

## Data source
Clore, J., Cios, K., DeShazo, J., & Strack, B. (2014). Diabetes 130-US Hospitals for Years 1999-2008. UCI Machine Learning Repository. https://doi.org/10.24432/C5230J
