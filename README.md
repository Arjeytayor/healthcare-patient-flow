# Hospital Patient Flow & 30-Day Readmissions

A Power BI dashboard analyzing patient flow and 30-day readmission risk across ~53,000 hospital encounters, built on Synthea synthetic EHR data — demonstrating complex row-context DAX, drillthrough analysis, and what-if scenario modeling with zero real patient data involved.

## The problem

Thirty-day readmissions cost hospitals money and quality scores. Leadership needs to know the readmission rate, which organizations and cohorts drive it, and what a reduction initiative would actually be worth.

## Data

- **Source**: [Synthea](https://synthea.mitre.org/) synthetic patient generator (CSV export) — realistic but entirely artificial EHR data, so no PHI anywhere in this project
- **Scale**: 53,346 encounters across patients, organizations, and encounter classes
- **Grain**: one row per encounter

## Architecture

**Star schema**: `FactEncounters` + `DimPatient`, `DimOrganization`, `DimDate` — all single-direction, many-to-one relationships. `DimDate` is a DAX calculated table (`CALENDAR` + `ADDCOLUMNS`), marked as the official date table.

## The core logic: detecting a readmission

The business rule — *an inpatient stay counts as a readmission if the same patient was discharged from another inpatient stay within the prior 30 days* — requires each row to search the rest of the fact table for a qualifying earlier stay:

```dax
IsReadmission =
VAR CurrentPatient = FactEncounters[PATIENT]
VAR CurrentStart = FactEncounters[START]
VAR CurrentId = FactEncounters[Id]
RETURN
IF (
    FactEncounters[ENCOUNTERCLASS] = "inpatient"
        && NOT ISEMPTY (
            FILTER (
                FactEncounters,
                FactEncounters[PATIENT] = CurrentPatient
                    && FactEncounters[ENCOUNTERCLASS] = "inpatient"
                    && FactEncounters[Id] <> CurrentId
                    && FactEncounters[STOP] < CurrentStart
                    && FactEncounters[STOP] >= CurrentStart - 30
            )
        ),
    1, 0
)
```

**Validated externally**: the resulting `Readmission Rate %` measure returns **33.08%**, and an independent Python recount of the raw CSV found 1,838 inpatient stays and 608 readmissions — 33.08%. Exact match between two entirely separate toolchains.

Other measures include a midnight-crossing-safe average length of stay (`DATEDIFF` in minutes ÷ 1440, since day-level DATEDIFF counts midnights, not elapsed time), a rolling 3-month encounter trend (`DATESINPERIOD`), and DIVIDE-safe ratios throughout.

## Report pages

### Executive Overview
KPI cards with conditional formatting (readmission rate turns red at ≥30%), encounter volume + readmission rate trend, encounter-class breakdown, year/gender slicers, and the what-if scenario cards.

![Executive Overview page](images/executive-overview.png)

### Readmission Drivers
Decomposition tree for cohort root-cause exploration and an organization × encounter-class matrix heatmap — Mount Auburn Hospital's 63.6% inpatient readmission rate jumps straight out.

![Readmission Drivers page](images/readmission-drivers.png)

### Organizational Detail
Drillthrough page — right-click any organization anywhere in the report to get its KPIs, top diagnoses, and trend. Shown here drilled into Mount Auburn Hospital.

![Organizational Detail page](images/organizational-detail.png)

**What-if scenario**: a "Readmission Reduction %" parameter (0–50%) drives `Readmissions Avoided` and `Projected Cost Savings` — leadership can drag a slider and watch the business case update. (Data limitation, stated honestly: Synthea's average claim cost per readmission is unrealistically low at ~$128, so the savings figure demonstrates the mechanism, not a real-world dollar value.)

## A bug worth telling

The trend chart grew a **"(Blank)" axis category**. Diagnosis: the calendar table spanned 2010–2022, but Synthea generates each patient's *entire life history* — the real data runs 1912–2020, and 43% of encounters (22,824 of 53,346) predated the calendar, so they lumped into Blank. Fix: widen the calendar so every fact row has a matching dimension row, then focus visuals on recent years with filters — never by deleting the Blank, which would silently drop 43% of the data.

Lesson: a "(Blank)" on an axis almost always means fact rows with no matching dimension row. Fix the dimension; don't mask the symptom.

## Tech stack

Power BI Desktop, DAX (row context, iterators, time intelligence, what-if parameters), Synthea.

Full beginner-level walkthrough of every formula in this model: [DAX-NOTES.md](DAX-NOTES.md).
