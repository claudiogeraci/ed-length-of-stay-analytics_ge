# ed-length-of-stay-analytics_ge
Power BI analytics
# NHS A&E 4-Hour Breach Rate Analysis (2020–2025)

## Overview
An interactive Power BI report analysing Accident & Emergency (A&E) patient attendances and 4-hour operational target breaches across hospital specialties from 2020 to 2025. The dashboard pairs visual trend comparison with exact cross-tabulated figures to highlight where patient flow bottlenecks occur.

## Methodology & Data Preparation
* **Data Structuring:** Cleaned and shaped historical attendance records (`Raw_Data`) across departure years (`2020–2025`), clinical specialties, attendance counts, and 4-hour breach indicators (`Y`/`N`).
* **Visual Strategy:** 
  * **Clustered Column Chart:** Compares independent specialty breach percentages on a shared `0%–90%` baseline with direct data labels, avoiding the distortion of stacked percentage bars.
  * **Year-by-Specialty Matrix:** Provides exact percentage lookups across years and departments for operational review.

## DAX Calculation
To ensure accurate percentage calculations across any active slicer, row, or column filter context, the `Breach Rate` measure was written using explicit filter modification and safe division:

```dax
Breach Rate = 
VAR Breaches = 
    CALCULATE(
        COUNT('Raw_Data'[Attendances]),
        'Raw_Data'[4HourBreach] = "Y"
    )
VAR TotalAttendances = 
    CALCULATE(
        COUNT('Raw_Data'[Attendances]),
        REMOVEFILTERS('Raw_Data'[4HourBreach])
    )
RETURN
    DIVIDE(Breaches, TotalAttendances, 0)
```

## Key Operational Insights
* **Downstream Inpatient Bottlenecks:** Specialties reliant on inpatient bed availability show the highest breach rates—led by **Medicine** (peaking at **89%** in 2022–2023 and moderating to **76%** in 2025) and **Trauma & Orthopaedics** (**88%** in 2022 to **72%** in 2025).
* **Front-Door Pathways:** Direct emergency and paediatric streams maintain consistently lower breach rates across the same period (**Emergency Department:** `3%–18%`; **Paediatrics:** `1%–13%`), indicating that delays concentrate primarily at specialty referral and inpatient admission stages rather than initial triage.

## Tools Used
* **Power BI Desktop** (Data Modeling, DAX, Data Visualization)
* **Power Query (M)** (Data Cleaning & Type Formatting)



<img width="1990" height="1133" alt="image" src="https://github.com/user-attachments/assets/4ef193f7-0819-4573-81cb-94910e1d48e4" />


**Ambulance arrivals experience substantially higher 4-hour breach rates than walk-ins, patients arriving with ambulance are more likely to need an inpatient bed, exposing them to downstream flow bottlenecks (ward bed availability, specialty review delays, and discharge/admission decision queues).

<img width="1979" height="1174" alt="image" src="https://github.com/user-attachments/assets/847e1862-2434-44fd-88c6-4db886d99a10" />

**a clean star schema, modular DAX measures, tidy small multiples, and clear report documentation
