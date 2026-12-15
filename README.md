# Improving Moving Operations Through Data Analysis

Data science capstone | Business analytics project | Action for Refugee Life (AReL) | December 2026

An evidence-based analysis of why residential moving jobs in Nairobi take longer than planned, and how a moving company can estimate duration and plan crews and vehicles more reliably.

> **Note:** The dataset is synthetic and was created for this learning project. It does not represent records from any real company, and the findings should not be read as facts about the Nairobi moving industry.



## Business problem

Moving companies must estimate how long each relocation will take and decide what crew size and vehicle type to use. When a job's demands are underestimated, the move runs long, may need different resources and costs more, and disrupts other customers' schedules.

This project investigates:

- Which job characteristics are associated with longer actual durations
- How property access (stairs, lifts, parking) relates to duration
- How closely planned durations reflect actual durations
- Where planned and actual crew sizes and vehicle types differ
- How duration and resources relate to operating cost
- What practical changes would improve estimation and planning

## Key findings

Results are based on 20,483 completed jobs (20,308 with valid planned and actual duration).

| Area | Finding |
|---|---|
| Estimate accuracy | Actual duration averaged 7.39 h against 6.93 h planned, a 0.46 h (about 27 minute) overrun. 65.9% of jobs overran and 30.5% overran by more than an hour. |
| What the plan captures | Plans track actual hours closely (r = 0.92) and already reflect job size. Overrun is about 0.45 h for every service type and property size. |
| What the plan misses | Overrun is 0.90 h for high packing complexity (0.33 h for low), 0.84 h where the origin lift is unavailable (0.38 h at ground floor) and about 0.7 h for long-carry parking (0.38 h near the entrance). |
| Compounding difficulty | Average overrun rises from 0.03 h with no difficulty flags to 0.42, 0.88, 1.26 and 1.78 h with one, two, three and four or more flags. |
| Crew | 64.6% of jobs matched planned crew; 23.1% used a larger crew and 12.4% a smaller one, at similar rates for easy and hard jobs. |
| Vehicles | No vehicle changes are recorded, and the planned 5-Tonne category appears as 7-Tonne in the actual field. Fleet utilisation cannot be assessed from this data. |
| Cost | Actual duration and total cost are strongly correlated (r = 0.87). Estimated labour on hours beyond plan is about KES 12.6M, roughly 6% of total job cost (assumes about KES 230 per crew-hour, inferred from the records). |
| Data reliability | Recorded item volume has no relationship with duration (r = 0.00), so it should be reviewed before use. Estimated item count is a moderate signal (r = 0.60). |

## Recommendations

1. **Add a difficulty uplift to every estimate.** Add about 0.4 h per difficulty flag: high packing complexity, lift unavailable or restricted, or long-carry or restricted parking at either end. Tested on 2026 jobs, this removed the average bias (+0.45 h to 0.00 h), cut average error from 0.93 h to 0.81 h and raised the share of jobs within one hour of the estimate from 62% to 68%.
2. **Capture the right information at assessment.** Record packing complexity, lift status, parking carry distance, floors and estimated item count before quoting.
3. **Plan crews with the same flags,** and log a reason for every crew or vehicle change.
4. **Fix the records.** Clarify the 5-Tonne and 7-Tonne categories, review how item volume is calculated, and avoid text such as "TBC" in numeric fields.
5. **Review quoting.** Quotes correlate with planned duration (r = 0.78), so corrected estimates should flow into quotes.
6. **Recalibrate quarterly,** tracking average bias, average error and the share of jobs within one hour. A gradient boosting model matched the simple rule (0.81 h average error), so modelling is not justified at present.

## Data

The workbook `nairobi_moving_operations_dataset.xlsx` covers January 2024 to November 2026. Tables connect through `job_id`.

| Sheet | Contents |
|---|---|
| `Jobs` | Booking and move dates, service type, property type, locations, estimated distance, item count, volume, packing complexity and job status |
| `Property_Details` | Floor levels, lift access, parking access and estate access rules at origin and destination |
| `Household_Items` | Item categories, sizes, quantities, fragile or special handling flags and estimated volume (many rows per job) |
| `Job_Timing` | Planned and actual start and completion, duration, crew size and vehicle type |
| `Job_Costs` | Quoted amount and actual labour, fuel, packing material and total costs |
| `READ_ME_FIRST`, `Data_Dictionary` | Dataset notes and selected field definitions |

**Data quality issues handled**

| Issue | Treatment |
|---|---|
| 22 duplicate rows in `Jobs` | Removed |
| Inconsistent service type labels and "unknown" parking values | Standardised or set to missing |
| "TBC" in the quoted amount field | Set to missing |
| Zero or negative distance, item count and duration | Set to missing, not estimated |
| No actuals for cancelled, rescheduled and no-show jobs | Outcomes analysed for completed jobs only |
| 118 completed jobs dated after 15 December 2026 | Kept; headline results unchanged without them |


## Reproducing the analysis

**Requirements:** Python 3.10 or later with `pandas`, `numpy`, `openpyxl`, `plotly`, `matplotlib`, `seaborn` and `jupyter`.

```bash
pip install pandas numpy openpyxl plotly matplotlib seaborn jupyter
cd notebooks
jupyter notebook
```

Run the notebooks in order: 01, 02, then 03. Notebook 02 writes the cleaned workbook that notebook 03 reads.

**Known cleaning gaps to fix before final submission**

- Normalise service type labels case-insensitively so `" packing & moving"` merges into "Packing & Moving".
- Write the parking clean-up back to the original `destination_parking_access` column rather than a new column.
- Set the "unknown" destination parking values to missing.

## Limitations

- The data is synthetic; findings come from a simulated business case.
- Results are associations in observational data. Crew size, vehicle type and duration are confounded by job size.
- The labour cost impact uses a rate inferred from the records, and the quote-versus-cost gap compares customer revenue with internal cost, so it is not a margin.
- No dispatch schedules or vehicle availability data are provided, so no claims are made about fleet utilisation.

## Deliverables

| Deliverable | Status |
|---|---|
| Python notebooks (inspection, cleaning, EDA) | Notebooks 01 to 03 complete; a consolidated notebook is optional |
| Analytical report | Complete |
| Short presentation | Complete (7 slides) |

## Acknowledgements

Prepared for the AReL Data Science Capstone, Action for Refugee Life, Kakuma Refugee Camp, Kenya. Contact: office@refugeelife.org
