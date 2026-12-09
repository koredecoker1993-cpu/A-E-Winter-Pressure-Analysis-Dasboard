
# A&E Winter Pressure Analysis (Interactive Dashboard using Excel & Power BI)

## KEY METRICS SUMMARY

| Metric | Value |
| --- | --- |
4-Hour Performance (Full Year)	| 68.1% (NHS target: 78%)|
Worst Month (Dec 2025)	| 51.0% |
12-Hour Waits	| 200 (181 in winter)|
Peak Avg Bed Wait (Jan 2026)	|8.5 hours (normal: ~2 hours)|
Total Attendances | 6,080 |

## PROJECT OBJECTIVES

The goal of this project is to diagnose a collapse in A&E 4-hour performance during winter at a fictional NHS trust, identify its root causes, and quantify its impact on patients using Excel and Power BI. It focuses on profiling and cleaning messy raw data, building KPI analyses, and delivering a stakeholder ready interactive dashboard.

## DATASET USED
- <a href="https://github.com/koredecoker1993-cpu/A-E-Winter-Pressure-Analysis-Dasboard/blob/main/AE_Winter_Pressure_Dataset%20-.xlsx">Dataset</a>

## QUESTIONS (KPIs)
- What is the monthly 4-hour performance trend, and when did it drop?
- Which patients and sites were most affected during the winter drop?
- Why did performance collapse: more patients arriving, or patients waiting longer for ward beds?
- What was the impact of the winter drop on patients, in long waits and bed-wait hours

## PROCESS
- Data Preparation: imported 6,152 raw A&E attendance records containing arrival and departure times, site, age, gender, triage category, outcome and admitting specialty, and profiled all 14 columns on the full data set to find problems before changing anything.
- Data Cleaning: removed 72 duplicate visits, standardised inconsistent text casing and spacing in Site and Outcome, normalised eight spelling variants of Gender into Male/Female, blanked impossible ages, and excluded 14 records where patients appeared to leave before they arrived (found with a cross-column logic check).
- Data Transformation: created derived columns including TimeInDept_Hours, Within4Hours, Over12Hours, BedWait_Hours, ArrivalMonth, AgeBand and Season; built DAX measures in Power BI for total attendances, 4-hour performance, 12-hour waits and average bed wait.
- Dashboard Build: designed an interactive Power BI dashboard with four KPI pages and a summary dashboard page featuring headline cards, trend, comparison and combo charts, an impact table, and slicers by Site and Age Band.

## DASHBOARD
<img width="900" alt="A&E Winter Pressure Dashboard" src="Screenshot%20%28936%29%20A%26E%20Dashboard.png" />

## PROJECT INSIGHT
- A&E 4-hour performance collapsed in winter, falling from a steady 72–77% baseline to a low of 51.0% in December 2025, before recovering to 73.3% by March 2026. No month met the 78% NHS target.
- Admitted patients were the group most affected, with 4-hour performance falling from 40.5% to just 12.3% in winter, while discharged patients held steady at around 87%. Patients aged 75+ and ambulance arrivals were also hit hardest.
- Bed availability, not demand, was the main driver: attendances rose only about 20% in December and January, but the average wait for a ward bed rose from around 2 hours to a peak of 8.5 hours.
- The winter drop caused 181 of the year's 200 twelve-hour waits and nearly double the bed-wait hours of the other eight months combined, highlighting the direct cost to patients.

## FINAL CONCLUSION
This A&E analysis project successfully diagnosed the root cause and patient impact of a winter collapse in 4-hour performance using Excel and Power BI. The findings reveal that bed availability, not a rise in attendances, was the primary driver of the decline, disproportionately affecting admitted, older and ambulance patients who depend most on a ward bed. By quantifying the impact in 12-hour waits and bed-wait hours and identifying the most affected groups, this project demonstrates a complete analytics workflow from messy raw data through profiling, cleaning and root-cause investigation to a stakeholder-ready, interactive dashboard that supports data-driven winter planning decisions.


![Visitor Count](https://komarev.com/ghpvc/?username=koredecoker1993&label=Profile%20Views&color=0e75b6&style=flat)
