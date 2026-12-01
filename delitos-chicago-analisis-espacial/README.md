🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Crime in Chicago 2001–2025: where it concentrates, how it changed and how far it can be anticipated

Where and when does crime concentrate in Chicago? How much did it change with the pandemic? Which areas have the most crime per
resident, and how far can demand per police district be anticipated? To answer that I process **8,665,676 real records from the
Chicago Data Portal** (January 2001 to 2026-10-16) with **DuckDB + Parquet**, and analyze them with pandas, statsmodels, geopandas
and esda: annual trend, hour × day pattern, **STL** decomposition, an **interrupted time series** for COVID-19, **annual rates per
100 thousand residents** in the 77 community areas, **Getis-Ord Gi\* hotspots** with their year-to-year stability, arrest rates with
**Wilson CIs** and a **monthly forecast per district** evaluated with **rolling-origin backtesting** and prediction intervals.

> The figures in the Spanish README are written by `python -m delitos_chicago.cifras_readme` from `reports/` and a test checks that
> they match; this English page is a translation of the same run.

![Python](https://img.shields.io/badge/Python-3.12+-3776AB?logo=python&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-Parquet-FFF200?logo=duckdb&logoColor=black)
![Data](https://img.shields.io/badge/Chicago%20Data%20Portal-2001--2026-1f77b4)
![esda](https://img.shields.io/badge/esda-Getis--Ord%20Gi*-139C5A)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)

> **Complete years and a partial year.** Totals, rankings and rates use complete years only (2001–2025, 8,480,999 records). 2026 has
> data up to 2026-10-16 (184,677 records): it is marked as partial in the trend and only enters the forecast up to its last complete
> month (2026-09).

---

## Questions it answers

| # | Question | Technique | Answer |
|---|---|---|---|
| 1 | Is crime going down? | Annual trend (complete years) | **Yes**: from 486,843 (2002) to 238,176 (2025), −51.1%; low of 210,017 in 2021 |
| 2 | What changed between 2019 and 2024? | Change by type with **harmonized categories** | Motor vehicle theft **+141.8%**; narcotics **−60.2%**. Criminal sexual assault did **not** rise +114.6%: it was a renaming (−0.4% once harmonized) |
| 3 | When does it happen? | Hour × day heat map + STL | The busiest window is **6–10 p.m.** (22.0% of crimes), the minimum at 5 a.m.; seasonal peak in August |
| 4 | How much did it change with COVID-19? | Interrupted series with a counterfactual fitted before 2020 | **−21.4%** between 2020-03 and 2021-12 (95% CI: −23.3 to −19.6%): 104,878 fewer crimes than expected |
| 5 | Which areas have the most crime per resident? | **Annual** rate per 100 thousand residents, 2019–2025 | **West Garfield Park** (25,176 per 100 thousand a year). Austin is 1st by volume but 22nd by rate |
| 6 | Are the hotspots stable? | **Getis-Ord Gi\*** on a 1 km grid + Jaccard index | **Yes**: mean Jaccard between consecutive years 0.79; 42 cells are hotspots in all 7 years |
| 7 | What is the arrest rate? | 95% Wilson CI by type | **25.17%** overall; > 99% for narcotics and prostitution, < 8% for motor vehicle theft and burglary |
| 8 | Can demand per district be anticipated? | Rolling-origin backtesting (8 cutoffs) | **Yes**: Ridge with WAPE 6.21% vs. 9.16% for the seasonal baseline; the 90% interval has a real coverage of 86.4% |

## Architecture

```mermaid
flowchart LR
    API["Chicago Data Portal · Socrata<br/>Crimes 2001-Present (ijzp-q8t2)"] -->|"descargar_datos.py<br/>annual CSV · resumable · SHA-256"| R[("data/raw/<br/>26 CSV · 2.4 GB")]
    GEO["Official GeoJSON<br/>77 areas · 25 districts"] --> R
    CMAP["CMAP · 2020 census<br/>population by area"] --> REF[("data/referencia/")]
    R --> I["ingesta.py<br/>DuckDB: types · dedup by id<br/>bbox · Parquet by year"]
    I --> P[("data/procesados/<br/>anio=YYYY/")]
    P --> A["armonizacion.py<br/>renamings detected by IUCR"]
    A --> T["temporal.py<br/>trend · hour×day · STL ·<br/>interrupted series"]
    A --> E["espacial.py<br/>annual rates · Gi* · Jaccard"]
    REF --> E
    A --> PO["policial.py<br/>arrests with Wilson CI"]
    A --> PR["pronostico.py<br/>rolling origin · intervals"]
    T & E & PO & PR --> F["reports/<br/>13 figures · 17 CSV · resultados.json"]
    F --> RD["cifras_readme.py<br/>README and guide from reports/"]
```

Two commands: `python descargar_datos.py` (resumable download, about 30 min the first time) and
`python -m delitos_chicago.pipeline` (full analysis, 36.2 s once the Parquet exists). Afterwards,
`python -m delitos_chicago.cifras_readme` rewrites the Spanish README with the figures in `reports/`.

## Data engineering and quality

| Real problem | Solution |
|---|---|
| 2.4 GB of CSV do not fit comfortably in pandas | **DuckDB** reads the 26 CSVs, normalizes types, deduplicates by `id` (0 duplicates) and writes **Parquet partitioned by year**. The pipeline loads only the columns it uses |
| A crime type was renamed halfway through the series | **Harmonization detected with data** (see below): `CRIM SEXUAL ASSAULT` → `CRIMINAL SEXUAL ASSAULT` |
| The current year is incomplete | Excluded from totals, rates and rankings; flagged in the trend; the forecast stops at 2026-09 |
| Coordinates shifted to block level (privacy) | Valid for aggregating into areas and 1 km cells, not for exact points. 149 rows fall outside Chicago's bounding box |
| 100,954 records (1.16%) with no coordinates | Used in the temporal and police analyses and excluded only from the spatial one |
| Source traceability | [`data/manifiesto_fuente.json`](data/manifiesto_fuente.json) records 29 files with download URL, date, rows, bytes and **SHA-256** |
| Arrest rates near 0 or 1 | **Wilson interval** instead of Wald |

### Quality control: a +114.6% jump that was a renaming

Comparing 2019 with 2024, `CRIMINAL SEXUAL ASSAULT` goes from 814 to 1,747 (+114.6%). But `CRIM SEXUAL ASSAULT` goes from 940 to 0
over the same period: the police changed the label. Added together, they go from **1,754 to 1,747 (−0.4%)**.

Instead of fixing this case by hand, [`armonizacion.py`](src/delitos_chicago/armonizacion.py) looks for the categories that stop
appearing and checks whether their **IUCR codes** (Illinois' offense code, which does not depend on the label) keep being recorded
afterwards under another category. `CRIM SEXUAL ASSAULT` uses 13 IUCR codes and, after 2020, 100.0% of its records correspond to
codes that appear under `CRIMINAL SEXUAL ASSAULT`. The table is applied to the **whole** analysis
([`reports/armonizacion_categorias.csv`](reports/armonizacion_categorias.csv)):

| Category that disappears | Last year | Records | IUCR coverage | Decision |
|---|---:|---:|---:|---|
| `CRIM SEXUAL ASSAULT` | 2020 | 27,237 | 100.0% | renaming: harmonized → `CRIMINAL SEXUAL ASSAULT` |
| `RITUALISM` | 2020 | 24 | 0.0% | no successor: its IUCR codes do not appear again |
| `DOMESTIC VIOLENCE` | 2001 | 1 | 0.0% | no successor: its IUCR codes do not appear again |

## Results

### 1 · Recorded crime halved and changed its composition

![Annual trend](reports/figures/01_tendencia_anual.png)

| Year | Crimes |
|---|---:|
| 2001 | 485,979 |
| 2002 (max) | 486,843 |
| 2010 | 370,590 |
| 2019 | 261,942 |
| 2020 | 213,083 |
| 2021 (min) | 210,017 |
| 2022 | 240,506 |
| 2023 | 263,863 |
| 2024 | 259,670 |
| 2025 | 238,176 |
| 2026 (partial, to Oct 16) | 184,677 |

* The drop from the 2002 maximum to 2025 is **−51.1%**. 2020 fell **−18.7%** vs. 2019, and the series rebounded in 2022–2023.

| Type (harmonized categories) | 2019 | 2024 | Δ |
|---|---:|---:|---:|
| Motor vehicle theft | 8,979 | 21,713 | +141.8% |
| Stalking | 228 | 520 | +128.1% |
| Homicide | 509 | 597 | +17.3% |
| Robbery | 7,997 | 9,120 | +14.0% |
| Criminal sexual assault | 1,754 | 1,747 | −0.4% |
| Theft | 62,505 | 60,561 | −3.1% |
| Narcotics | 15,080 | 5,998 | −60.2% |
| Gambling | 142 | 22 | −84.5% |

*Full table in [`reports/cambio_porcentual_2019_2024.csv`](reports/cambio_porcentual_2019_2024.csv), with the categories already
harmonized.* Motor vehicle theft more than doubles; this analysis describes the recorded increase but does not identify its cause.
Narcotics (−60.2%) and gambling (−84.5%) are crimes that are almost only recorded when there is an arrest, so they mostly reflect
police activity. That is why those series should not be read as incidence.

### 2 · COVID-19: interrupted time series

I fitted a model **only with data from 2015-01 to 2020-02** (62 months): the log of the mean daily crimes per month with a linear
trend and monthly seasonality. The fit error before the pandemic is 1.9% (MAPE) and the prior trend −0.3% a year. With that model I
projected a **counterfactual** for 2020-03–2021-12 with 95% prediction intervals, simulating the uncertainty of the coefficients and
the month-to-month variation.

![Interrupted series](reports/figures/04_efecto_covid.png)

* **384,717 crimes** were recorded vs. **489,595** expected: **−21.4%** (95% CI: −23.3 to −19.6%), about 104,878 fewer crimes
  (between 93,521 and 116,985). 22 of the 22 months evaluated fall outside the prediction interval.
* The drop was not the same for every type ([`reports/covid_por_serie.csv`](reports/covid_por_serie.csv)):

| Series | Apr–May 2020 | 2020-03 to 2021-12 (95% CI) | Months outside the interval | Pre-period fit error |
|---|---:|---:|---:|---:|
| All crimes | −31.6% | −21.4% (−23.3 to −19.6) | 22 of 22 | 1.9% |
| Theft (THEFT) | −49.0% | −41.1% (−43.6 to −38.7) | 22 of 22 | 3.7% |
| Battery (BATTERY) | −29.9% | −19.2% (−21.5 to −17.0) | 22 of 22 | 2.4% |
| Burglary (BURGLARY) | +25.0% | −17.3% (−25.0 to −10.1) | 14 of 22 | 8.3% |
| Narcotics (NARCOTICS) | −68.9% | −49.7% (−60.8 to −40.2) | 13 of 22 | 20.6% |
| Motor vehicle theft (MOTOR VEHICLE THEFT) | +5.4% | +16.9% (+6.4 to +26.7) | 5 of 22 | 7.9% |
| Domestic violence (indicator) | −23.8% | −10.8% (−13.1 to −8.7) | 20 of 22 | 2.2% |

* Against the counterfactual, during the lockdown (April–May 2020) theft was at **−49.0%** and recorded domestic violence at
  **−23.8%**, while burglary was at **+25.0%** in those two months and motor vehicle theft closed the period at **+16.9%**. The
  narcotics model fits poorly before 2020 (error 20.6%), so its interval is unreliable.
* It is a comparison against what the trend would predict, not an isolated causal effect: in 2020 the lockdown, the May–June
  protests and changes in patrolling all coincided.

### 3 · When it happens: hour, day and season

![Hour × day heat map](reports/figures/02_mapa_calor_hora_dia.png)

* The four-hour window with the most crimes is **6–10 p.m.**, with 22.0% of the total (a uniform split would be 16.7%). The minimum
  falls at **5 a.m.** Midnight concentrates 5.9% of the records, largely because incidents with no exact time are stored with that
  hour, so midnight is not used to find the peak window.
* **Friday** is the day with the most crimes and **Sunday** the one with the fewest; the difference is 9.8%.
* The **STL** decomposition of monthly theft separates the trend from the annual cycle: the seasonal maximum falls in **August** and
  the minimum in **February**, with an amplitude of 37.6% of the monthly mean.

![STL decomposition](reports/figures/03_descomposicion_stl.png)

### 4 · Most frequent crime types

![Top types](reports/figures/05_top_tipos.png)

| Primary type | Total 2001–2025 |
|---|---:|
| Theft | 1,800,510 |
| Battery | 1,544,312 |
| Criminal damage | 963,854 |
| Narcotics | 765,164 |
| Assault | 568,894 |
| Other offense | 529,153 |
| Burglary | 447,926 |
| Motor vehicle theft | 434,854 |
| Deceptive practice | 393,500 |
| Robbery | 315,691 |

### 5 · Where: annual rate per resident vs. volume

The rate is **annual**: each year's crimes divided by the area's population (2020 census,
[CMAP](data/referencia/poblacion_areas_cmap_2020.csv)), averaged over 2019–2025. Ranking by rate
([`reports/delitos_por_area_comunitaria.csv`](reports/delitos_por_area_comunitaria.csv); series by year in
[`reports/tasas_anuales_area.csv`](reports/tasas_anuales_area.csv)):

![Choropleth](reports/figures/06_mapa_coropleta_tasa.png)

**Interactive maps** (Folium, one HTML each in `reports/`): [`mapa_chicago_coropleta.html`](reports/mapa_chicago_coropleta.html)
shows the annual rate by community area with a tooltip on hover, and [`mapa_calor_hotspots.html`](reports/mapa_calor_hotspots.html)
a heat map over 12,000 random points. GitHub does not run HTML: download the file and double-click it to open it in a browser (it
needs an Internet connection for the OpenStreetMap tiles). They are regenerated with `python -m delitos_chicago.pipeline`.

| Rank by rate | Community area | Crimes per year per 100 thousand | Crimes per year | Rank by volume | Rate rank: mean (min–max) |
|---:|---|---:|---:|---:|---:|
| 1 | West Garfield Park (26) | 25,176 | 4,389 | 18 | 1.3 (1–3) |
| 2 | Englewood (68) | 21,157 | 5,156 | 14 | 2.4 (1–4) |
| 3 | North Lawndale (29) | 20,505 | 7,134 | 6 | 4.0 (2–7) |
| 4 | East Garfield Park (27) | 19,919 | 3,982 | 20 | 4.1 (2–5) |
| 5 | Greater Grand Crossing (69) | 19,420 | 6,255 | 10 | 4.9 (3–8) |
| 6 | Washington Park (40) | 18,036 | 2,292 | 37 | 6.9 (2–10) |
| 7 | Fuller Park (37) | 18,025 | 702 | 71 | 7.7 (5–9) |
| 8 | Chatham (44) | 17,959 | 5,914 | 11 | 7.9 (6–9) |

The ranking by **volume** tells another story: the most populated areas, or those with a large transient population, top the list
even when their rate is average.

| Rank by volume | Community area | Crimes per year | Population 2020 | Rate per 100 thousand | Rank by rate |
|---:|---|---:|---:|---:|---:|
| 1 | Austin (25) | 12,737 | 96,557 | 13,191 | 22 |
| 2 | Near North Side (8) | 10,401 | 106,983 | 9,722 | 30 |
| 3 | Near West Side (28) | 9,164 | 67,881 | 13,501 | 20 |
| 4 | South Shore (43) | 8,261 | 53,971 | 15,306 | 12 |
| 5 | Loop (32) | 8,020 | 47,614 | 16,844 | 10 |

![Ranking](reports/figures/07_ranking_hotspots_areas.png)

* **Austin** has the largest volume (12,737 crimes a year), but with 96,557 residents its rate (13,191 per 100 thousand) puts it in
  22nd place. Comparing areas by counts confuses size with risk.
* The rate ranking is persistent: among the top 10 areas, the median standard deviation of the year-to-year rank is 1.6. The
  exception is the **Loop** (deviation 8.0, from rank 4 to 25): its rate depends on the downtown transient population, which
  collapsed in 2020–2021.

### 6 · Statistical hotspots: Getis-Ord Gi\*

A ranking of areas does not say whether a concentration is statistically significant. For that I computed **Getis-Ord Gi\*** (with
`esda`) on a **1 km grid** (672 cells with crimes), with queen contiguity, for each year of 2019–2025. I used the two-sided p with
the **Benjamini-Hochberg FDR correction** at 5% so as not to inflate the hotspots with thousands of tests. Stability is measured
with the **Jaccard index** between the sets of hotspot cells
([`reports/estabilidad_espacial_hotspots.csv`](reports/estabilidad_espacial_hotspots.csv)):

![Hotspots by year](reports/figures/12_hotspots_gi_por_anio.png)

| Year | Hotspot cells | % of cells | % of crimes in hotspots | Jaccard vs. previous year | Jaccard vs. 2019 |
|---:|---:|---:|---:|---:|---:|
| 2019 | 57 | 8.5% | 27.2% | — | 1.00 |
| 2020 | 86 | 12.8% | 34.5% | 0.64 | 0.64 |
| 2021 | 83 | 12.4% | 33.1% | 0.88 | 0.69 |
| 2022 | 64 | 9.5% | 27.6% | 0.65 | 0.68 |
| 2023 | 57 | 8.5% | 24.1% | 0.83 | 0.68 |
| 2024 | 57 | 8.5% | 24.6% | 0.87 | 0.70 |
| 2025 | 59 | 8.8% | 25.6% | 0.87 | 0.61 |

* The hotspots are **stable**: the mean Jaccard between consecutive years is **0.79** and 77.2% of the 2019 hotspot cells are still
  hotspots in the last year (Jaccard between the two ends: 0.61).
* **42 cells** (6.2% of the study area) are hotspots in all 7 years and concentrate **18.7%** of the last year's crimes. The
  community areas with the most persistent cells (number of cells in parentheses, by cell center) are Greater Grand Crossing (6),
  North Lawndale (6), Near North Side (5), West Garfield Park (4), South Shore (4), East Garfield Park (4) and Loop (4)
  ([`reports/hotspots_persistentes_por_area.csv`](reports/hotspots_persistentes_por_area.csv)).
* In 2020 the hotspot area expanded to 86 cells and then went back to about 57. Each year, the hotspots concentrate between 24.1%
  and 34.5% of crimes.

![Hotspot persistence](reports/figures/13_persistencia_hotspots.png)

*Gi\* is computed on counts per cell, not on rates: cells have no population, so a hotspot may come from a lot of activity
(commerce, transit) and not only from a high risk per resident.*

### 7 · Arrests: the rate depends on how the crime is recorded

![Arrest rate by type](reports/figures/08_tasa_arresto_por_tipo.png)

* **Overall arrest rate 2001–2025: 25.17%**.

| Type | Arrest rate | 95% CI (Wilson) |
|---|---:|---:|
| Prostitution | 99.6% | 99.5–99.6% |
| Narcotics | 99.3% | 99.3–99.4% |
| Gambling | 99.3% | 99.1–99.4% |
| Weapons violation | 72.7% | 72.4–72.9% |
| Homicide | 49.2% | 48.4–50.0% |
| Theft | 10.8% | 10.8–10.9% |
| Motor vehicle theft | 7.5% | 7.5–7.6% |
| Criminal damage | 6.5% | 6.4–6.5% |
| Burglary | 5.7% | 5.7–5.8% |

* Narcotics, prostitution and gambling exceed 99% because **the crime is recorded in the same act as the arrest**. At the other
  end, burglary and criminal damage depend on reports and almost never end in an arrest.
* **Domestic violence**: 1,465,160 crimes (**17.28%**), with a **lower** arrest rate than the rest (19.2% vs. 26.4%). The most
  frequent types are battery (818,641), other offense (196,207) and assault (166,553).
* **By police district**, volume and arrest rate do not go hand in hand
  ([`reports/metricas_distritos_policiales.csv`](reports/metricas_distritos_policiales.csv)):

![Districts](reports/figures/09_distritos_policiales_efectividad.png)

| District | Crimes 2001–2025 | Arrest rate |
|---:|---:|---:|
| 8 | 568,522 | 21.8% |
| 11 | 537,379 | 41.0% |
| 6 | 495,336 | 24.7% |
| 4 | 479,977 | 21.5% |

*Districts 31 and 61 barely record incidents (286 and 2,301), vs. more than 150,000 in each of the others (except district 21, with
4).*

### 8 · Monthly forecast per district with rolling-origin backtesting

I forecast the next month for 22 districts. Instead of a single split, I use **8 cutoffs**: at each one I retrain on everything
before and forecast the next 3 months, one month ahead each time. That evaluates 24 different months (2024-10 to 2026-09), without
the incomplete month of 2026. The **90% prediction intervals** are calibrated out of sample: at each cutoff, the model is also fitted
with data up to 12 months earlier, and the relative errors of those 12 months, which the model did not see, give the quantiles.

![Forecast vs. actual](reports/figures/10_pronostico_vs_real.png)

| Model | MAE | Overall WAPE | WAPE per cutoff (mean ± s.d.) | Bias | Cutoffs won | 90% PI coverage |
|---|---:|---:|---:|---:|---:|---:|
| Seasonal baseline (t−12) | 82.3 | 9.16% | 9.20 ± 1.34 | +6.61% | 0 of 8 | 85.4% |
| 3-month moving average | 80.4 | 8.94% | 9.02 ± 2.02 | +1.19% | 0 of 8 | 85.4% |
| **Ridge** | 55.8 | **6.21%** | 6.28 ± 2.02 | +1.96% | 5 of 8 | 86.4% |
| Random Forest | 56.5 | 6.28% | 6.32 ± 1.34 | +2.11% | 3 of 8 | 86.2% |

![WAPE per cutoff](reports/figures/11_comparativa_errores_modelos.png)

* The best model is **Ridge** (WAPE 6.21%, wins 5 of 8 cutoffs), **32.2% less error** than the seasonal baseline (9.16%). Random
  Forest is very close (6.28%): with lags and moving averages, a linear relationship captures almost all the signal.
* The 90% interval covered **86.4%** of the actual values: a bit less than nominal, so it should be read as a somewhat optimistic
  range. Its median width is 24.0% of the forecast, and the winner's bias is +1.96%. The metrics per cutoff are in
  [`reports/backtesting_por_corte.csv`](reports/backtesting_por_corte.csv).

## Interactive app

`streamlit run app/streamlit_app.py`: filter by (harmonized) type, range of years and domestic violence, and see the trend, the hour
× day heat map, the rate choropleth, effectiveness by district and the forecast metrics. It reads the Parquet with DuckDB; if it does
not exist, it uses the sample stored in Git.

## Notebooks (executed, with figures; in Spanish)

1. [Ingestion and quality](notebooks/01_ingesta_y_calidad.ipynb): audit, manifest with SHA-256 and category harmonization
2. [Temporal analysis](notebooks/02_analisis_temporal.ipynb): trend, hour × day, STL and interrupted series
3. [Spatial analysis](notebooks/03_analisis_espacial.ipynb): annual rates, Gi\* and hotspot stability
4. [Forecast](notebooks/04_pronostico.ipynb): leak-free features, rolling-origin backtesting and intervals

## Technical decisions

* **DuckDB and Parquet by year**: an embedded columnar engine; it aggregates 8.7 M rows in seconds with no cluster and the pipeline
  loads only the columns it needs.
* **Harmonize before comparing**: renamings are detected with IUCR codes, not by eye, and the table is kept in `reports/`.
* **Annual rates, not cumulative ones**: a 25-year rate over a single census's population cannot be interpreted; the ranking uses
  the mean of annual rates in 2019–2025, years close to the 2020 census.
* **Gi\* with FDR and Jaccard**: the ranking says where there are more crimes; Gi\* says where the concentration is significant, and
  Jaccard measures whether it persists.
* **A counterfactual fitted only on the past**: the COVID model sees no 2020 data; the intervals include the month-to-month
  variation.
* **Rolling-origin backtesting**: a single 12-month cutoff depends on which year it lands on; 8 cutoffs give a mean and a spread of
  the error, and the headline is the model that wins.
* **Always a baseline**: naive seasonal (t−12) and 3-month moving average.

## How to run it

Detailed guide for Windows, with interview questions: **[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md)** (Spanish)

```bash
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
pip install -e .
python descargar_datos.py                    # annual CSVs, GeoJSON and CMAP population (resumable)
python -m delitos_chicago.pipeline           # full analysis, figures and reports/
python -m delitos_chicago.cifras_readme      # Spanish README and guide with the figures in reports/
pytest                                       # 31 tests (including the README figures one)
streamlit run app/streamlit_app.py           # interactive explorer
```

## Structure

```
├── descargar_datos.py          resumable download and manifest (URL, date, SHA-256)
├── src/delitos_chicago/
│   ├── ingesta.py              DuckDB: types, dedup, bbox, partitioned Parquet, sample
│   ├── armonizacion.py         detection of category renamings by IUCR code
│   ├── temporal.py             trend, hour×day, STL, interrupted series
│   ├── espacial.py             annual rates, Getis-Ord Gi*, Jaccard, maps
│   ├── policial.py             arrest rates with Wilson CIs, domestic violence
│   ├── pronostico.py           leak-free features, rolling-origin backtesting, intervals
│   ├── pipeline.py             orchestrator
│   └── cifras_readme.py        README and guide generated from reports/
├── scripts/plantillas/         README and guide templates
├── notebooks/                  4 executed notebooks with figures
├── app/streamlit_app.py        interactive explorer
├── tests/                      tests with synthetic data + figure checks
├── data/referencia/            2020 population by community area (CMAP, in Git)
├── data/muestra/               random sample: 10,000 records in Parquet and 500 in CSV
├── data/raw/, data/procesados/ raw CSVs and Parquet (ignored by git)
└── reports/                    figures, CSV, JSON and HTML maps
```

## Sources and licenses

* **Crimes 2001 to Present**: [Chicago Data Portal](https://data.cityofchicago.org/Public-Safety/Crimes-2001-to-Present/ijzp-q8t2),
  dataset `ijzp-q8t2`, under the [portal's terms of use](https://www.chicago.gov/city/en/narr/foia/data_disclaimer.html).
  Downloaded on 2026-10-24; URL, rows and SHA-256 of each file in [`data/manifiesto_fuente.json`](data/manifiesto_fuente.json).
* **Community areas**: GeoJSON `igwz-8jzy` from the same portal. **Police districts**: GeoJSON `24zt-jpfn`.
* **Population by community area**: 2020 census according to CMAP,
  [Community Data Snapshots](https://www.cmap.illinois.gov/data/community-snapshots) (field `F2020_POP`). The sum of the 77 areas is
  2,784,433.
* Methods: STL (Cleveland et al., 1990); Getis and Ord (1992) and Ord and Getis (1995); Benjamini and Hochberg (1995); Wilson
  interval (1927); interrupted time series (Bernal, Cummins and Gasparrini, 2017).

> **Limitations:** the data are *recorded* crimes (reported or detected), not the real incidence. The coordinates are shifted to
> block level. The population is the 2020 census for every year, so rates before 2019 are approximate. Gi\* uses counts, not risk
> per resident. The COVID counterfactual assumes the 2015–2019 trend would have continued unchanged. The forecast only uses each
> district's history, with no external variables. No causality is inferred.

**License:** the **code** in this repository is [MIT](LICENSE) (© 2026 Erick Guarnizo); the **data** keep each source's license or
terms of use, cited above.

## Author

**Erick Guarnizo** · Systems Engineer · [LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4)
