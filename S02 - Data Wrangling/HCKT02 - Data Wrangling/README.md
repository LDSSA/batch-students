# The Missing Water
**LDSSA · Hackathon 2 · Data Wrangling**

| Deliverable | Deadline in Lisbon |
| --- | --- |
| Team CSV on the [Portal](https://portal.lisbondatascience.org/) under HCKT02 | 17:00 |
| Presentation PDF to the instructors through the channel announced at kickoff | 17:30 |
| Five-minute team presentation | From 18:00 |

Work from this directory in your existing [S02 environment](../requirements.txt). No extra packages or database server are needed. Keep your scripts, notebook, downloads and outputs separate from the original files. Use the event briefing for the date, team assignments and support channel.

## 1. Which zones need inspection?

A cooperative supplies irrigation water to farms around Lisbon. Each distribution zone has one inlet and serves several plots. A flow meter records how much water enters. A second instrument measures pressure near the far end of the pipe. Neither instrument tells the cooperative how much water each farmer actually used.

Every morning the cooperative surveys 160 zones from 06:00 to 12:00. At noon, it can send crews to **32 zones**. A high flow reading could mean a damaged pipe, or it could mean several farms are irrigating thirsty crops at the same time. A booking gives permission to draw water. It does not tell you whether the farmer opened the valve or how much water passed through it.

The cooperative ran a separate inspection campaign in which engineers checked every surveyed zone. It has released the results for some days and withheld the rest to evaluate your recommendations. Each zone appears once. Treat the exercise as a retrospective comparison of independent survey days under the same operating conditions.

**Your assignment** is to estimate the probability of a confirmed leak for every withheld zone. Show the cooperative how many leaks your proposed daily shortlist would have found on labelled days, which water uses are hardest to distinguish from leaks, and what the crew should do with your ranking.

A positive label means the field team confirmed a leak in the cooperative’s pipework during that survey. A negative label means the field team found no leak. A large draw by a farm is not itself a leak. The data cannot establish the exact volume lost or whether a particular farmer broke a rule.

### What the team must demonstrate

**You can train, validate and submit predictions for every zone without the FAO page.** Start with the cooperative’s standard planning factors in the workbook. Only 16 of each day’s 160 zones participate in a trial of crop-specific planning, and only one plot per participating zone uses it. You can apply the standard factors there too. Keep every zone in your analysis even if the website or your parser fails.

1. Retrieve the specified weather history with an HTTP GET. Use BeautifulSoup to look up crop coefficients for the cooperative’s irrigation trial. Keep your acquisition code. Cache successful responses. If extraction fails, document the issue and continue with the workbook. Successful scraping is not a condition for submission, ranking or prize eligibility.
2. Use SQL against the supplied SQLite file. Read both sensor exports, the plot workbook and the schedule pages. Explain how each source contributes to the decision.
3. Produce a reproducible table with one row per case. Quantify at least one issue with the raw records and show how a join or cleaning decision changed the result.
4. Compare a simple baseline with a second modelling approach on the same validation cases. Show the contribution of at least one additional source. Explain the daily inspection trade-off.
5. Upload probabilities for **all 800 test cases**. Present one validation-day shortlist example and the aggregate result across validation days. Retain the notebook or scripts so staff can reproduce the submitted file.

No knowledge of agronomy, geography or forecasting is assumed.

## 2. Domain guide and time conventions

| Term | Meaning in this exercise |
| --- | --- |
| Zone | An independently metered section of the distribution network. A zone contains two to five plots. |
| Plot | A piece of land with one crop and one growth stage for this survey. The register gives its irrigated area in square metres. |
| Slot | A ten-minute interval. Slot 0 covers 06:00–06:10. Slot 35 covers 11:50–12:00. Times use Europe/Lisbon. |
| Flow | Mean inlet rate during the slot. A rate and a volume have different units. |
| Pressure | Mean downstream pressure during the slot. Heavy legitimate use can also lower pressure. |
| ET₀ | Reference evapotranspiration, a weather-based measure of water demand in millimetres. |
| Kc | A dimensionless factor describing how crop type and growth stage affect water demand. |
| ETc | Estimated crop water need, in millimetres over the same period as ET₀. |

The cooperative uses the previous complete local day to plan the morning’s irrigation. Estimate daily demand with **ETc = ET₀ × Kc**. The cooperative supplies a standard Kc for each growth stage. For plots in the trial, you may refine that estimate using the crop-specific values in FAO Table 8. One millimetre over one square metre corresponds to one litre. For example, 5 mm of ET₀ and a coefficient of 1.15 give 5.75 mm, equivalent to 5,750 litres over 1,000 m². This describes a full day’s crop demand. The morning booking may supply only a fraction of that demand. Rain, stored soil water, irrigation losses and farmer choices also matter.

The simulation uses survey dates **2–26 July 2025 inclusive**. One weather point represents the cooperative’s region. All surveys close at noon. No later sensor reading, inspection result or future weather may be used. Treat the archive as historical weather context in a retrospective exercise. Reanalysis can be published with a delay, so it would need replacing with a timely source for live deployment.

## 3. Data sources and field guide

```text
HCKT02 - Data Wrangling/
├── README.md
└── data/
    ├── train.csv
    ├── test.csv
    ├── sample_submission.csv
    ├── network.sqlite
    ├── plots.xlsx
    ├── readings_a.csv
    ├── readings_b.csv
    └── schedules/
        ├── page_1.json
        ├── page_2.json
        └── page_3.json
```

### Case files

| File | Columns, in order | Contract |
| --- | --- | --- |
| `train.csv` | `ID,zone_code,survey_date,fold,label` | 3,200 rows. Label is integer 0 or 1. Five supplied validation folds numbered 1–5. |
| `test.csv` | `ID,zone_code,survey_date` | 800 rows across five complete survey days. |
| `sample_submission.csv` | `ID,prediction` | The 800 test IDs with the neutral placeholder 0.5. |

Read the case files as UTF-8 CSVs. Keep identifiers as strings. All the other local sources cover training and test zones together.

| Field | Meaning | Where it appears |
| --- | --- | --- |
| `ID` | Unique case identifier used to match each prediction to the correct survey. | All three files |
| `zone_code` | Network identifier linking a case to its instruments, plots and bookings. Each zone appears once in this edition. | Train and test |
| `survey_date` | Local date of the morning survey, in YYYY-MM-DD format. | Train and test |
| `fold` | Validation group, numbered 1–5. All zones surveyed on the same day share a fold. | Train only |
| `label` | Field inspection outcome. 1 means a confirmed leak and 0 means no leak was found. | Train only |
| `prediction` | Your estimated probability of a confirmed leak, from 0 to 1 inclusive. Replace the template’s 0.5 values. | Submission only |

### Network inventory · `data/network.sqlite`

Open `network.sqlite` locally with Python’s `sqlite3` or SQLAlchemy. Include a SQL query combining at least two tables in your analysis.

There are 4,000 zones and 8,000 instruments. Each zone has one flow meter and one pressure instrument. The model register describes the instruments’ measurement conventions.

| Table | Field | Meaning |
| --- | --- | --- |
| `zones`, `instruments` | `zone_code` | Unique zone key in `zones`. Identifies the zone served by each instrument. |
| `zones` | `pipe_length_m` | Length of the zone’s distribution pipe in metres. |
| `zones` | `pipe_age_years` | Age of the pipe in years at the survey. |
| `zones` | `material` | Pipe material, recorded as PVC, polyethylene (PE) or steel. |
| `zones` | `nominal_pressure_bar` | Expected pressure in bar when demand is low. |
| `instruments` | `sensor_id` | Unique device identifier linking the installation to its readings. |
| `instruments` | `role` | What the installed device monitors, inlet `flow` or downstream `pressure`. |
| `instruments`, `models` | `model_code` | Device model identifier linking each instrument to one entry in `models`. |
| `models` | `quantity` | Physical quantity measured by this model, `flow` or `pressure`. |
| `models` | `unit` | Reported flow unit (L/min or m³/h) or pressure unit (bar or kPa). |
| `models` | `valid_min`, `valid_max` | Lowest and highest plausible readings, inclusive, in the model’s reported unit. |

The flow and pressure devices measure different quantities. Flow is measured once at the inlet. A missing reading is unknown. A valid zero flow means the inlet was idle. One cubic metre is 1,000 litres and one bar is 100 kPa.

### Sensor exports · `data/readings_a.csv` and `data/readings_b.csv`

Two contractors report `sensor_id,slot,reading,status`. Each device belongs to one contractor. Together the files contain 8,000 × 36 = **288,000 expected sensor slots** before export irregularities. Raw file lengths may differ from that count. Inspect the raw bytes and first lines of each file before choosing the encoding, column separator and decimal mark. The two contractors use different conventions.

| Field | Meaning |
| --- | --- |
| `sensor_id` | Device identifier from the network inventory. |
| `slot` | Ten-minute interval numbered 0–35. Each device is expected to report once per slot. |
| `reading` | Mean flow rate or pressure over that interval in the unit specified for the device model. |
| `status` | `OK` or `Válido` means a measurement was reported. `FAULT` or `Falha` means it is unusable. |

A status alone does not guarantee a plausible value. Explain which expected slots survived and how incomplete coverage affects comparisons. Chunked reading is encouraged. A full in-memory load is acceptable on suitable hardware.

### Plot workbook · `data/plots.xlsx`

| Sheet | Field | Meaning |
| --- | --- | --- |
| `Plots` | `plot_id` | Unique plot identifier used in the bookings. |
| `Plots` | `zone_code` | Network zone that supplies the plot. |
| `Plots`, `Crops` | `crop_code` | Local code linking a plot to one crop in `Crops`. |
| `Crops` | `crop_name` | English name of the crop grown on the plot. |
| `Plots`, `Stages` | `stage_code` | Code linking a plot to its growth stage at the survey date. |
| `Stages` | `stage_name` | Initial, development, mid-season or late season. |
| `Stages` | `standard_kc` | The cooperative’s dimensionless planning factor for this stage. Usable for every crop, including trial plots. |
| `Plots` | `area_m2` | Irrigated plot area in square metres, always positive. |
| `Plots` | `trial_plot` | 1 if the plot participates in the crop-specific planning trial, otherwise 0. |

The workbook is a human-readable report with a title and reporting notes. The register describes the crop at the survey date. No planting-date calculations are needed. “Crop dev.” means development. A slash in a FAO crop name groups crops sharing coefficients.

### Booking pages

Start at `data/schedules/page_1.json`. Expect one record per zone, including zones without bookings, for 4,000 records across three pages.

| Level | Field | Meaning |
| --- | --- | --- |
| Page | `page`, `total_pages` | Current page number, starting at 1, and number of pages in the export. |
| Page | `next` | Next filename relative to the current directory, or `null` on the last page. |
| Page | `results` | List of zone records on this page. |
| Zone | `zone_code` | Identifier linking the schedule to the network zone. |
| Zone | `bookings` | List of irrigation reservations. An empty list means no irrigation was booked. |
| Booking | `booking_id` | Unique reservation identifier. |
| Booking | `plot_id` | Plot in this zone to which the reservation applies. |
| Booking | `start_slot` | First ten-minute slot included in the reservation. |
| Booking | `end_slot` | First slot outside the reservation. A value of 36 means it ends at noon. |
| Booking | `share_pct` | Percentage of the plot’s daily crop requirement allocated to this booking. |
| Booking | `status` | Only `approved` bookings count. The export retains `cancelled` bookings for audit. |

```json
{
  "zone_code": "Z-EXAMPLE",
  "bookings": [
    {"booking_id": "B-EXAMPLE", "plot_id": "P-EXAMPLE", "start_slot": 4,
     "end_slot": 10, "share_pct": 35, "status": "approved"}
  ]
}
```

This example shows one element of `results`. The reservation covers slots 4 through 9, from 06:40 to 07:40, and allocates 35% of the plot’s daily requirement. A plot can have multiple non-overlapping approved windows and different plots can irrigate simultaneously. The schedule was frozen before 06:00.

### Open-Meteo Historical Weather API

Use the [interactive documentation](https://open-meteo.com/en/docs/historical-weather-api). Construct one GET request using the parameters below. Python’s standard library provides `urllib.parse` and `urllib.request`.

| Request parameter | Value | Meaning |
| --- | --- | --- |
| Endpoint | `https://archive-api.open-meteo.com/v1/archive` | Historical weather service. |
| `latitude`, `longitude` | `38.72`, `-9.14` | Coordinates in degrees of the regional reference point. |
| `start_date`, `end_date` | `2025-07-01`, `2025-07-31` | First and last calendar days to retrieve, inclusive. |
| `hourly` | `temperature_2m,relative_humidity_2m,precipitation,et0_fao_evapotranspiration` | Comma-separated measurement names. |
| `timezone` | `Europe/Lisbon` | Local time for the survey and weather records. |

The JSON response contains parallel arrays in `hourly`. Values at the same position describe the same timestamp. Expect 744 hourly timestamps in July.

| Response field | Meaning |
| --- | --- |
| `hourly_units` | Dictionary of units and the time format for the requested fields. |
| `hourly.time` | Local date and hour in ISO 8601 format. |
| `hourly.temperature_2m` | Air temperature at two metres above ground in °C, at the timestamp. |
| `hourly.relative_humidity_2m` | Relative humidity at two metres above ground in %, at the timestamp. |
| `hourly.precipitation` | Total precipitation in mm during the preceding hour. |
| `hourly.et0_fao_evapotranspiration` | Reference evapotranspiration (ET₀) in mm during the preceding hour. |

The API reports precipitation and ET₀ for the **preceding hour**. For the 2 July survey, the previous calendar day’s totals use timestamps from 1 July 01:00 through 2 July 00:00 inclusive. Temperature and humidity are instantaneous. Apply the corresponding convention to each survey. Ignore unused future records.

Retrieve the month once per team and work from a cache. No API key is required for eligible free use. Use a finite timeout, check the HTTP status and response structure, and stop on access or rate-limit errors. Ask staff for help if a retry fails. A request per plot, slot or zone is unnecessary.

### FAO crop coefficients for the irrigation trial

The cooperative wants to know whether a crop-specific factor improves its demand estimates for plots marked `trial_plot=1`. Connect the crop and growth stage in the plot register to the corresponding entry in Table 8.

| FAO column | Meaning in the cooperative’s register |
| --- | --- |
| `Crop` | Crop name or group of crops sharing a row. Match it to `crop_name`. |
| `Initial stage` | Crop-specific Kc for the initial stage (`S1`). |
| `Crop dev. stage` | Crop-specific Kc for development (`S2`). |
| `Mid-season stage` | Crop-specific Kc for mid-season (`S3`). |
| `Late season stage` | Crop-specific Kc for late season (`S4`). |

Use [FAO, Irrigation Water Management, Chapter 3, section 3.2.4, Table 8](https://www.fao.org/4/S2022E/s2022e07.htm). Read the [site’s robots rules](https://www.fao.org/robots.txt) and [reuse terms](https://www.fao.org/contact-us/terms/en/). Request the page once, cache it if available and use BeautifulSoup to identify the crop-factor table and extract its headings and cells. Other tables on the page serve different purposes. Provide evidence that the chosen table has the four relevant stage columns. A copied spreadsheet or a call to `read_html` alone does not meet the BeautifulSoup objective.

The crop table has 26 grouped rows in the reviewed version. Extract only the rows needed for trial plots. Use the published values without climate adjustments. If you succeed, compare the crop-specific estimate with the standard estimate for those plots. You can keep the standard estimate in your submitted model if validation favours it. Cite the sources you used.

If extraction is incomplete, use the workbook value for every unmatched plot. Never drop a plot, booking or zone because a coefficient is unavailable. You can earn full credit for the core analysis without scraped data. Acquiring the FAO data with BeautifulSoup accounts for at most 1 of 20 presentation points, with partial credit for a documented attempt. It has no separate Portal penalty.

## 4. Recommendations

- Agree on a plan, divide the work and decide how you will combine the results. Make a baseline submission early so you have time to resolve upload issues.
- Inspect schemas, class balance, duplicate records, missing values, units and implausible readings. Check how many zones, plots and readings you retain after each join.
- Compare training and validation performance before tuning a model. Use the same validation days for each comparison. A confusion matrix can help you explain how many inspections found no leak and how many leaks the crews missed.

### Validation by survey day

Use the supplied folds. An entire survey day belongs to one fold. For a first check, validate on fold 1 and train on the other four. For the final comparison, collect predictions for each fold from a model fitted on the remaining folds. Compare alternatives on the same rows. Fit any learned imputation, scaling, encoding and feature selection on the fitting partition only.

## 5. Evaluation criteria for your model

The Portal calculates the area under the receiver operating characteristic curve (AUROC) against the hidden inspection outcomes. See SLU10, *Metrics for Classification*. AUROC measures how often a randomly selected confirmed leak receives a higher score than a randomly selected negative case, with half credit for ties. Higher is better. A constant prediction gives 0.5. The Portal scores all 800 cases together. Submit probabilities, not a thresholded decision or just a shortlist.

### Daily inspection results

For each validation day rank zones by descending probability, using ascending string ID for equal scores. Select the first 32 each day. Report total leaks found, total leaks missed, the fraction of visits that found leaks (precision) and the fraction of all confirmed leaks found (recall). Across 20 validation days there are 640 visits. Explain why the daily budget may produce different conclusions from pooled AUROC. Avoid claiming that every detected leak saves a known number of litres.

## 6. Hackathon rules

- The Portal assigns teams randomly. Instructors can help with technical issues, submission questions and the scoring rules. Your team is responsible for designing and implementing its analysis.
- Use only the supplied files, the specified sources and methods covered in S01 and S02. No manual prediction edits, third-party labels or outside datasets. Keep case IDs, raw identifiers and fold numbers for linking or evaluation. Do not use them as predictors.
- Each team shares **five accepted submissions**. Submissions close at **17:00 Lisbon time**. Your highest AUROC counts. Ask instructors about any problems before the cutoff.
- Every team prepares a presentation. Both the prediction CSV and presentation are required for prizes.

### How the winner is decided

**Final rank = 0.50 × AUROC rank + 0.50 × presentation rank.** The lowest result wins.

We rank each team’s best AUROC at full precision, highest first. Judges average their presentation marks and rank those averages highest first. Exact ties in either ranking share the average of their positions. Equal combined ranks are resolved by presentation points, then shared.

## 7. Procedure

1. Open [Hackathon 2 on the Portal](https://portal.lisbondatascience.org/hackathons/student/hackathons/HCKT02/). Check your assigned team, choose a name and a logo or GIF for the leaderboard, and save the team details.
2. Copy `data/sample_submission.csv` and replace its placeholder values with your model’s probabilities. Check the file against the list below.
3. Upload the CSV on the same Portal page. Verify the score on the [HCKT02 leaderboard](https://portal.lisbondatascience.org/hackathons/student/hackathons/HCKT02/leaderboard/). Keep the code that generated your best upload.
4. Send your presentation as a PDF to the instructors through the channel announced at kickoff by **17:30 Lisbon time**.

### Submission checklist

- UTF-8 CSV with exactly two columns in this order, `ID,prediction`. Omit the DataFrame index.
- Exactly 800 data rows. Include each test ID once, in any order.
- One finite probability from 0 to 1 per row, before selecting the 32 daily visits.

Example with fictional IDs

```csv
ID,prediction
MW-EXAMPLE1,0.213
MW-EXAMPLE2,0.847
```

## 8. Presentation guidelines

You have **five minutes maximum**. Choose one presenter or share the time. If you use the [presentation template](https://docs.google.com/presentation/d/1_tAJIr5TupRsWwL3rc7MyNcRXTwEO2Adkk0j0zsa1ak/edit?usp=sharing), make your own copy.

Follow the data science workflow from SLU16. Include at least one chart or table that helps the cooperative understand your decision.

1. **Problem.** Explain what one case represents and what the crews know at noon.
2. **Data preparation.** Show how you acquired and combined the sources. Quantify one data problem and explain how it affected a feature or a decision.
3. **Model selection.** Compare the baseline and another approach on the same days. Explain your choice and show how much one additional source helped, even if the answer is very little.
4. **Recommendation.** Show a shortlist for one validation day and the overall inspection results. Describe a failure case, a limitation and what you would try next.

A closing pun is welcome and entirely optional.

### How the presentation is judged

| Evidence | Points |
| --- | ---: |
| Clear decision, unit of analysis and a useful visual | 3 |
| SQL, weather acquisition, local data quality and units (4), plus BeautifulSoup (1) | 5 |
| Correct joins, time alignment, coverage and reproducible transformations | 5 |
| Fair validation, AUROC and measured effect of a change, even if it did not help | 4 |
| Daily inspection results, a failure case and a recommendation | 3 |

The scraping point is split between a credible documented attempt and a verified extraction. If FAO is unavailable to everyone and staff cannot supply a matching page, every team receives that point. Contact staff if the weather request fails. Use the official fallback when directed.

## 9. Schedule

| Lisbon time | Milestone |
| --- | --- |
| 08:30–09:00 | Set up, hear the briefing and meet your team |
| 09:00 | Start |
| 10:30 | Check source access and report issues |
| 14:00 | Aim for a first valid submission |
| 15:00 | Compare approaches and check daily shortlists |
| 16:00 | Prepare slides and save the best run |
| 17:00 | Stop work and close submissions |
| 17:30 | PDF due |
| 18:00 | Presentations |
| 18:15–18:30 | Results and closing |

## 10. After the hackathon

Once instructors mark the event complete, you can submit predictions individually on the same Portal page for practice. These scores do not change your team’s competition result.

## Data credits

LDSSA simulated the cooperative, farms, equipment, demand, faults and inspection outcomes. All identifiers are fictional. These records are for teaching and do not describe an actual water network.

The simulation aggregates hourly reference evapotranspiration and precipitation from [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api), retrieved 16 December 2026, under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). The trial uses crop factors from [© FAO, Irrigation Water Management, Training Manual 3, Crop Water Needs, Table 8](https://www.fao.org/4/S2022E/s2022e07.htm), accessed 16 December 2026. Standard factors are fictional cooperative settings. Neither provider endorses this exercise.
