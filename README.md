# Optimizing Urban Crisis Response in Toronto

Toronto wants civilian crisis teams at some mental-health emergencies, but it cannot staff 158 neighbourhoods around the clock. This project answers **when** and **where** the next Mobile Crisis Intervention Team (MCIT) should go, using 12 years of Toronto Police open data (2014-2025).

**Stack:** Python (pandas) · Jupyter · Microsoft Excel · Tableau

[Open the live Tableau dashboard](https://public.tableau.com:9443/views/MHAToronto/Dashboard2?:language=en-US&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

If that URL does not load, try the Tableau Public view: [MHAToronto / Dashboard2](https://public.tableau.com/views/MHAToronto/Dashboard2?:language=en-US&publish=yes&:sid=&:redirect=auth&:display_count=n&:origin=viz_share_link)

![Tableau dashboard: crisis demand, MCIT coverage, maps, and premises](Dashboard%202.png)

*Dashboard snapshot. KPI banner, day-by-hour heatmap, yearly calls vs apprehension rate, neighbourhood maps, MCIT coverage by hour, and premises type. MCIT figures describe attendance, not effectiveness.*

---

## Business problem

The constraint is capacity. A hotspot map of raw police counts only rediscovers where people live. A planner needs:

1. Which **hours** are already covered by the existing crisis team.
2. Which **neighbourhoods and divisions** carry volume with below-average coverage.
3. A siting measure that does not treat a campus with few overnight residents the same as a residential neighbourhood.

I kept the two police files **apart**. They share no incident identifier, they are queried on different dates, and the Mental Health Act (MHA) file omits everyone aged 17 and under. A rate built by dividing apprehensions from one file by calls from the other would be wrong. Every rate below is calculated **inside one file**.

I did **not** build a predictive model. There is no person ID and no severity field, so an "MCIT causes fewer apprehensions" model would fit dispatch selection, not a treatment effect.

---

## Data

| Dataset | Grain | Raw | Working table (2014-2025) |
|---|---|---|---|
| MHA Apprehensions | One apprehension (not one person) | 134,457 rows, 25 columns | **131,323** |
| Persons in Crisis (PIC) calls attended | One attended crisis call | 364,580 rows, 16 columns | **351,493** |
| Neighbourhood Profiles, 2021 Census (158-model) | One neighbourhood | 158 neighbourhoods | **158** matched on `hood_id` |

Incomplete 2026 PIC rows (13,087) and 13 MHA occurrence years before 2014 were excluded so yearly trends are not pulled by a partial year. NSA (unmapped) locations stay in citywide totals (1,438 MHA, 554 PIC) and are dropped only from maps.

### Sources (public downloads)

| File | Where I got it |
|---|---|
| Mental Health Act Apprehensions | [Toronto Police Public Safety Data Portal](https://data.tps.ca) · also [City of Toronto Open Data](https://open.toronto.ca/dataset/mental-health-apprehensions/) |
| Persons in Crisis Calls for Service Attended | [Toronto Police Public Safety Data Portal](https://data.tps.ca) · also [City of Toronto Open Data](https://open.toronto.ca/dataset/persons-in-crisis-calls-for-service-attended/) |
| Neighbourhood Profiles, 2021 Census, 158-model | [City of Toronto Open Data](https://open.toronto.ca/dataset/neighbourhood-profiles/) (Statistics Canada) |
| Neighbourhoods - 4326 GeoJSON | [City of Toronto Open Data](https://open.toronto.ca/dataset/neighbourhoods/) (resource `0719053b-28b7-48ea-b863-068823a93aaa`) |

Licence: [Open Government Licence - Toronto](https://open.toronto.ca/open-data-licence/). Documentation: TPS PSDP open-data PDF in `Data/`.

Raw CSVs live in `Data/`. If this repo is public, treat the catalogue links as the source of truth rather than re-hosting the full extracts.

---

## What I did

1. **Extract** — Direct CSV/XLSX downloads from the portals above. No API key. Boundaries pulled from the City CKAN resource for the 158-neighbourhood map.
2. **Clean** (Python / Excel) — Fix the year window; convert `HOOD_158` to a number (PIC arrives zero-padded); fold Division 54 into 55 (amalgamated June 2018); keep NSA in citywide counts; never join the two police files row to row.
3. **EDA** — Jupyter notebooks in `EDA/`: time of day, call type, MCIT coverage, division volume vs coverage, neighbourhood uncovered volume, MHA Section 17 and premises.
4. **Dashboard** — Tableau reads four extracts in `Output/Tableau/` (`pic_calls.csv`, `mha_apprehensions.csv`, `neighbourhood_summary.csv`, GeoJSON). Year parameters, dual-axis trend, heatmap, two choropleths, premises/type/age.

Siting measure: **uncovered calls** = volume x (1 - MCIT share), not calls per 10,000 residents alone.

---

## Tools

| Tool | Used for |
|---|---|
| Microsoft Excel | Profiling raw downloads, placeholders (NSA, Not Recorded), pivot checks |
| Python (pandas) | Cleaning rules, rates inside each file, neighbourhood summary extract |
| Jupyter | EDA notebooks (`EDA/MHA_EDA_Neighbourhood_158.ipynb`, `EDA/MHA_PIC_Crisis_Calls.ipynb`) |
| Tableau | Interactive dashboard for the staffing decision |

---

## Results

All figures are from the 2014-2025 working tables.

- A crisis team attended **16.8%** of PIC calls citywide. Coverage is **31.3%** at midday and **0.48%** overnight (22:00-07:00).
- Overnight is not quiet: **87,357** calls, of which **86,942** had no MCIT.
- **25.4%** of attended crisis calls end in an apprehension (Person in Crisis 23.0%, Suicide-related 35.1%, Overdose **10.5%**). Three in four calls are resolved another way.
- Police Divisions 51 and 14 attend **89,640** calls (**25.5%** of the PIC file) at below-average MCIT coverage (16.2% and 13.5%).
- Moss Park leads uncovered volume (~12,562 of 14,815 calls). Downtown Yonge East, Kensington-Chinatown, and South Parkdale stay on the shortlist. University / Yonge-Bay Corridor rates per 10,000 are inflated by small overnight populations.
- **79.3%** of MHA apprehensions are Section 17 (officer judgement). **41.7%** happen in apartments.

Daytime demand is real, but daytime is already the covered window. A new weekday day-shift team would largely duplicate a team that is already working.

---

## Recommendation

1. Roster the **next** team evenings and overnight (22:00-07:00), not another daytime shift.
2. Base it on the **Moss Park-Downtown Yonge East** corridor (Divisions 51 and 14). South Parkdale and Kensington-Chinatown are next. Equip for **apartments**, not street patrol.
3. Expand afterwards by **uncovered volume** on the dashboard (ten highest-gap neighbourhoods: 71,526 calls with no team). Keep suicide-related calls with a police-capable response until a joint protocol exists.
4. Score the programme on overnight coverage and time to a clinician, **not** on whether the apprehension rate falls. MCIT-attended calls already apprehend at 29.6% vs 24.6% without a team, because dispatch sends the team to harder jobs.

---

## Limitations

- Rows are calls or apprehensions, not people. Repeat callers cannot be counted.
- `MCIT_ATTEND` is not on the published PIC field list; I use it only as attendance.
- The two police files must not be joined row to row.
- NSA rows are excluded from maps only.
- Suicide-related has a definitional break in May 2023 (Jumper renamed Fall from Heights).
- The 2025 drop in attended calls is real in the file and unexplained by it (Toronto Community Crisis Service expansion is a candidate, not a conclusion).

---

