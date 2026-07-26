# DAX Notes — Explained From Zero

Everything we built in `healthcare-patient-flow.pbix`, explained piece by piece.
Read it top to bottom once — each section builds on the one before it.

---

## Part 1: The one idea everything depends on

### Columns vs. Measures

We created two kinds of formulas, and they behave completely differently:

**A calculated column** runs ONCE, when the data loads. It goes row by row down
the table, computes a value for each row, and SAVES it — like adding a new
column in Excel and filling it down. After that, the values just sit there.

**A measure** runs EVERY TIME a visual draws on screen. It is never stored.
It recalculates live, and — this is the magic — it only "sees" the rows that
the current visual is showing.

### What does "only sees the rows the visual is showing" mean?

Take our simplest measure:

```dax
Total Encounters = COUNTROWS ( FactEncounters )
```

`COUNTROWS` does exactly what it sounds like: counts the rows of a table.

- Put it on a lonely card → it sees ALL rows → shows ~53,000
- Put it in a bar chart split by Year → for the "2020" bar, Power BI
  secretly filters the table to only 2020 rows BEFORE the measure runs →
  that bar shows only 2020's count
- Add a slicer for Gender = F → now it sees only female patients' rows

**The formula never changed. The rows it was allowed to see changed.**

This invisible "which rows am I allowed to see right now" is called the
**filter context**. Every measure question you'll ever debug comes down to:
*what was the filter context when this number was computed?*

That's Part 1. Everything below is just applications of it.

---

## Part 2: DimDate — why we built a whole calendar table

### The problem it solves

Later we want things like "rolling 3-month trend". DAX's time functions need a
date list that is:
1. **Gapless** — every single day present, even days with zero encounters
2. **Unique** — each date appears exactly once

Our fact table is neither: quiet days are missing, busy days repeat. So we
generate a clean calendar ourselves.

### The formula, line by line

```dax
DimDate =
ADDCOLUMNS (
    CALENDAR ( DATE ( 2010, 1, 1 ), DATE ( 2022, 12, 31 ) ),
    "Year", YEAR ( [Date] ),
    "Month Number", MONTH ( [Date] ),
    "Month", FORMAT ( [Date], "MMM" ),
    "Year-Month", FORMAT ( [Date], "YYYY-MM" ),
    "Quarter", "Q" & QUARTER ( [Date] ),
    "Day of Week", FORMAT ( [Date], "ddd" ),
    "Weekday Number", WEEKDAY ( [Date], 2 )
)
```

- `DATE(2010, 1, 1)` — builds the date January 1st, 2010. Just a safe way to
  write a date without worrying about regional formats (is 01/02 Jan 2 or Feb 1?).
- `CALENDAR(start, end)` — produces a table with ONE column called `Date` and
  one row per day between start and end. That's our gapless, unique backbone.
- `ADDCOLUMNS(table, "name", formula, "name", formula, ...)` — takes a table
  and adds extra columns to it. Each pair is: the new column's name in quotes,
  then the formula to fill it. The formula runs once per row.
- `YEAR([Date])` / `MONTH([Date])` / `QUARTER([Date])` — extract the number
  2020, 3, 1 etc. from each date.
- `FORMAT([Date], "MMM")` — turns a date into TEXT using a pattern:
  `"MMM"` → "Jul", `"YYYY-MM"` → "2026-07", `"ddd"` → "Mon".
- `"Q" & QUARTER([Date])` — the `&` glues text together: "Q" + 3 → "Q3".
- `WEEKDAY([Date], 2)` — day of week as a number; the `2` means "Monday = 1".

### The two follow-up clicks and why they mattered

**"Sort by column"** — the Month column is text ("Jan", "Feb"...), and text
sorts alphabetically: Apr, Aug, Dec, Feb... Setting Month to sort by Month
Number makes charts show Jan → Dec.

**"Mark as date table"** — tells Power BI "this is my official calendar,
trust its Date column." Time functions can silently give wrong answers
without it.

---

## Part 3: Encounter Date — one column to fix a join

```dax
Encounter Date = DATEVALUE ( FORMAT ( FactEncounters[START], "YYYY-MM-DD" ) )
```

### The problem

Relationships in Power BI match values EXACTLY.

- `START` is a datetime: `2020-03-01 14:32`
- `DimDate[Date]` is a pure date: `2020-03-01` (internally midnight, 00:00)

`14:32` is not `00:00`, so nothing would ever match. We need START with the
time chopped off.

### How the formula chops it

Inside-out (DAX always evaluates inside-out):

1. `FORMAT(START, "YYYY-MM-DD")` → converts the datetime to the TEXT
   `"2020-03-01"`. The pattern has no hours/minutes, so the time is gone.
2. `DATEVALUE("2020-03-01")` → parses that text back into a real date value.

Datetime → text without time → date. A slightly roundabout trick, but easy
to read. With this column made, FactEncounters[Encounter Date] →
DimDate[Date] matches perfectly.

---

## Part 4: IsReadmission — the hardest formula, slowest walkthrough

### The business rule in plain English

> An encounter counts as a readmission if:
> (a) it is an inpatient stay, AND
> (b) the SAME patient was discharged from ANOTHER inpatient stay
>     no more than 30 days before this one started.

Notice what checking rule (b) requires: while sitting on one row, we must
search the REST of the table for a matching earlier row. That's what makes
this formula harder than the others.

### The formula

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

### Step 1 — the VARs (the part that confuses everyone)

`VAR name = value` stores a value in a named box. `RETURN` marks where the
real answer begins.

Why do we need boxes at all? Because this is a calculated column, so it runs
once per row — call the row it's currently computing "MY row." The `FILTER`
below is going to walk through EVERY row of the table looking for matches.
**Inside that FILTER, a plain column reference like `FactEncounters[PATIENT]`
means "the row being walked over" — NOT my row.** My row's identity would be
lost the moment we enter the FILTER.

So before entering, we photocopy my row's three key values:

- `CurrentPatient` — who my row's patient is
- `CurrentStart` — when my row's stay began
- `CurrentId` — my row's own ID

Inside the FILTER we can then compare "the row being walked" against the
photocopies.

### Step 2 — the outer IF skeleton

```dax
IF ( condition, 1, 0 )
```

If the condition is true write 1, otherwise write 0. (Why 1/0 instead of
TRUE/FALSE? Because later we can COUNT readmissions by simply SUMMING the
column. You can't sum TRUEs.)

The condition has two halves joined by `&&`, which means AND — both must
be true:

- Half 1: `ENCOUNTERCLASS = "inpatient"` — my row must be an inpatient stay.
- Half 2: the "does an earlier qualifying stay exist?" check.

### Step 3 — FILTER: the search party

```dax
FILTER ( FactEncounters, <five conditions> )
```

`FILTER(table, condition)` walks the table row by row and returns a smaller
table containing only rows where the condition is true. Think of it as a
search party sent through all ~53,000 rows. Each candidate row must pass
ALL five checks (`&&` = AND):

1. `PATIENT = CurrentPatient` — same patient as my row
2. `ENCOUNTERCLASS = "inpatient"` — the earlier stay was also inpatient
3. `Id <> CurrentId` — it isn't literally my own row (`<>` means "not equal")
4. `STOP < CurrentStart` — it ENDED before my stay began (it's in the past)
5. `STOP >= CurrentStart - 30` — it ended no more than 30 days before

On check 5: DAX stores dates as numbers where adding 1 = one day later.
So `CurrentStart - 30` literally means "30 days before my admission."
Checks 4+5 together form the window: *discharged sometime in the 30 days
before I arrived.*

### Step 4 — ISEMPTY: we only need a yes/no

The FILTER hands back a table of qualifying earlier stays. We don't care if
there are 1 or 5 — only whether there are ANY.

- `ISEMPTY(table)` → TRUE if the table has zero rows
- `NOT ISEMPTY(table)` → TRUE if at least one row exists

So: *"if my row is inpatient AND at least one qualifying earlier discharge
exists → 1, else → 0."* That's the whole formula.

---

## Part 5: The seven measures, one at a time

### 1. Total Encounters

```dax
Total Encounters = COUNTROWS ( FactEncounters )
```

Counts visible rows. "Visible" = whatever the filter context allows
(see Part 1). This is the base ingredient other measures reuse.

### 2. Inpatient Admissions

```dax
Inpatient Admissions =
CALCULATE ( [Total Encounters], FactEncounters[ENCOUNTERCLASS] = "inpatient" )
```

New function, big deal: **CALCULATE**.

`CALCULATE(measure, filter)` re-runs a measure with the filter context
CHANGED. Here it says: "whatever filters the visual already applied
(year, department, slicers...), ADD one more: class must be inpatient."

Analogy: the visual hands the measure a pair of tinted glasses (its filters).
CALCULATE lets you add another lens on top before looking.

Why not just count a pre-filtered column instead? Because CALCULATE composes
with everything: this measure automatically works per-year, per-department,
per-anything, without us writing separate versions.

### 3. Readmissions 30d

```dax
Readmissions 30d = CALCULATE ( SUM ( FactEncounters[IsReadmission] ) )
```

The hard work was done in Part 4 — each row already carries a 1 or 0.
Summing 1s = counting readmissions. (Honest note: the CALCULATE wrapper here
does nothing extra — `SUM(...)` alone would give the same answer. It's there
purely for stylistic consistency.)

### 4. Readmission Rate %

```dax
Readmission Rate % = DIVIDE ( [Readmissions 30d], [Inpatient Admissions] )
```

Two things to notice:

- **It's built from other measures** (the square brackets = a measure
  reference). Change how admissions are counted someday → the rate updates
  automatically. This reuse is what clean DAX looks like.
- **Why DIVIDE instead of `/`?** If some department has zero inpatient
  admissions, `a / 0` throws an ERROR and can break the whole visual.
  `DIVIDE(a, b)` returns BLANK instead — the department just shows an empty
  cell. Always use DIVIDE for ratios.

Validated: this measure shows **33.08%**, and an independent recount of the
raw CSV in Python got 1,838 inpatient stays, 608 readmissions = 33.08%.
Exact match.

### 5. Avg Length of Stay (days)

```dax
Avg Length of Stay (days) =
AVERAGEX (
    FILTER ( FactEncounters, FactEncounters[ENCOUNTERCLASS] = "inpatient" ),
    DATEDIFF ( FactEncounters[START], FactEncounters[STOP], MINUTE ) / 1440
)
```

Problem: "length of stay" isn't a column in the data — it must be computed
per encounter, THEN averaged. Enter the **iterators**: the X-functions
(SUMX, AVERAGEX, MAXX...). `AVERAGEX(table, formula)` walks the table row by
row, evaluates the formula for each row, then averages the results.

- The `FILTER(...)` gives it only inpatient rows to walk.
- `DATEDIFF(start, end, unit)` measures time between two moments.

**Why MINUTE / 1440 instead of just DATEDIFF in DAYS?** Because DATEDIFF in
DAYS counts *midnight crossings*, not elapsed time:
- Admitted 11 PM, discharged 10 PM next day (23 hours) → crosses one
  midnight → "1 day" ✓ sort of
- Admitted 1 AM, discharged midnight same day (23 hours) → crosses zero
  midnights → "0 days" ✗

Same stay length, different answers. Counting MINUTES and dividing by 1440
(minutes in a day) gives the true fractional duration either way.

### 6. Total Claim Cost

```dax
Total Claim Cost = SUM ( FactEncounters[TOTAL_CLAIM_COST] )
```

Nothing clever — a plain sum. The filter context (Part 1) makes it useful:
drop it in any visual and it becomes cost per year / department / patient
automatically.

### 7. Encounters Rolling 3M

```dax
Encounters Rolling 3M =
CALCULATE (
    [Total Encounters],
    DATESINPERIOD ( DimDate[Date], MAX ( DimDate[Date] ), -3, MONTH )
)
```

Goal: at every point in a monthly chart, show that month PLUS the two
before it — a smoothed trend that irons out single-month spikes.

Inside-out:

- `MAX(DimDate[Date])` — "the latest date currently visible." On the
  March 2020 data point, the visible dates are March 2020, so this returns
  March 31, 2020. Each chart point gets its own anchor. (This is filter
  context again — MAX only sees that point's dates.)
- `DATESINPERIOD(dates, anchor, -3, MONTH)` — builds a list of dates
  starting at the anchor and reaching back 3 months: Jan 1 → Mar 31.
- `CALCULATE([Total Encounters], <that list>)` — re-runs the count with the
  visual's date filter REPLACED by the 3-month window.

So the "March 2020" point quietly counts Jan+Feb+Mar. This is why DimDate
had to be gapless and marked as a date table — DATESINPERIOD depends on it.

---

## Part 5b: Bug found & fixed — the "(Blank)" axis category (README material)

While building the trend chart, the X-axis showed a "(Blank)" category. Diagnosis:
DimDate originally spanned 2010–2022, but Synthea generates each patient's full
life history — the real data runs **1912 → 2020**, and 22,824 of 53,346 encounters
(43%) fell before 2010. Fact rows with no matching DimDate row get lumped into Blank.

Fix: widened `CALENDAR ( DATE ( 1912, 1, 1 ), DATE ( 2020, 12, 31 ) )` so every
encounter date has a calendar row. Recent years are then focused per-visual with
filters/slicers — never by deleting or hiding the Blank, which would silently
drop 43% of the data.

Lesson: a "(Blank)" category on an axis almost always means *fact rows that
don't match any dimension row*. Diagnose by checking the data's true range;
fix the dimension, don't mask the symptom.

## Part 6: Self-test

You understand this file when you can answer these:

1. `Total Encounters` never mentions a year. Why does each bar in a
   by-year chart show a different number?
   *(Answer: filter context — each bar filters the table before the measure runs.)*
2. In IsReadmission, what would go wrong without the VARs?
   *(Answer: inside FILTER, column references mean "the row being scanned,"
   so we'd compare every row with itself — my row's values would be lost.)*
3. Why DIVIDE instead of `/`?
   *(Answer: division by zero gives BLANK instead of an error.)*
4. Why is DATEDIFF in DAYS wrong for length of stay?
   *(Answer: it counts midnights crossed, not elapsed time.)*
5. What two properties must DimDate have for Rolling 3M to work?
   *(Answer: gapless daily dates, and marked as the official date table.)*
