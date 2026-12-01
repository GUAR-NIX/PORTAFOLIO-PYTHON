🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# How long does New York take to resolve a 311 request? · Survival analysis with censored cases

![Python 3.14](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![NYC Open Data](https://img.shields.io/badge/Data-NYC_Open_Data_311-0F4C81)
![lifelines](https://img.shields.io/badge/Survival-Kaplan--Meier_·_log--rank_·_Cox-6250D6)
![Pytest](https://img.shields.io/badge/Tests-pytest-16A34A?logo=pytest&logoColor=white)
![Streamlit](https://img.shields.io/badge/App-Streamlit-FF4B4B?logo=streamlit&logoColor=white)

An analysis of **7,544,678 citizen requests to New York City's 311** created between October 2024 and September 2026, using
**survival analysis**: the "event" is the closing of the request, and the requests still open at the cut-off date
(`2026-10-26 01:36:17`) are **censored cases**, not cases you can ignore or average as if they had closed.

> The figures in the Spanish README are written by `python -m nyc311.cifras_readme` from `reports/` and a test checks that they
> match; this English page is a translation of the same run.

## Results in 30 seconds

* **The typical request closes in 9.0 hours** (Kaplan-Meier median, 95% CI: 8.92–8.99 h). 59.1% close within a day, 81.1% within a
  week and 4.7% are still open after 90 days. The "average" of the closed ones (8.7 days) describes nobody: a long tail drags it.
* **The average of closed cases misleads, and this is shown with real data.** Pretending a cut-off on 2025-01-15 over the Oct–Dec 2024
  cohort, the naive median for Parks (DPR) was 4.6 days; Kaplan-Meier gave **27.2 days**, and the truth, known almost two years later,
  is **27.2 days** (the naive figure falls short 5.9 times). The same happens today with Taxi and Limousine (TLC): a naive median of
  43.5 days vs. **122.5 days** with Kaplan-Meier, because 34.2% of its cases are still open.
* **What explains the time most is the agency and the complaint type, not the borough.** The police (NYPD) close in **1.3 h**; Housing
  (HPD), in 4.0 days; Buildings (DOB), in 11.7 days; Parks (DPR), in 19.0 days. Among the 20 most frequent complaint types, the median
  ranges from 55 min for "Commercial noise" to 13.0 days for "Door / window (housing)".
* **Territorial equity: the Bronx gap is one of hours, not days.** Comparing within the same complaint type, in the Bronx the
  probability of closing is 13% lower at every moment than in Manhattan (stratified Cox, HR 0.87). But the effect is in the first
  hours: in the first hour the Bronx closes 18% less than its complaint mix predicts (O/E 0.822), at 24 h it is already at the expected
  level (O/E 1.004) and, among requests still open after 30 days, it closes faster than Manhattan (HR 1.47). **Staten Island is the
  only borough clearly faster than expected at 7 days** (O/E 1.030; the rest are within 0.5% of 1).
* **The second year was somewhat slower.** 79.9% of requests were closed within ≤ 7 days, vs. 82.4% the previous year (-2.5 pp), and
  the decline holds after adjusting for the complaint mix (O/E 1.011 → 0.990). Each winter's peak (median of 28.3 h in 2026-01 vs.
  3.7 h in 2025-06) is explained by the mix: in 2026-01, heating complaints are 22.9% of the total.

![Bias of the average vs. Kaplan-Meier](reports/figures/02_sesgo_promedio_vs_kaplan_meier.png)

---

## 1. Data source and license

| Item | Detail |
| :--- | :--- |
| Dataset | [311 Service Requests from 2010 to Present](https://data.cityofnewyork.us/Social-Services/311-Service-Requests-from-2010-to-Present/erm2-nwe9) · NYC Open Data (id `erm2-nwe9`) |
| Access | Socrata API `https://data.cityofnewyork.us/resource/erm2-nwe9.csv`, no key, with `$select` (10 columns), `$where` per month, `$order=unique_key`, `$limit`/`$offset` |
| Window | Requests created from 2024-10-01 to 2026-09-30 · downloaded on 2026-10-27 · censoring cut-off `2026-10-26 01:36:17` |
| Terms of use | Public data from the City of New York, subject to the [NYC.gov Terms of Use](https://www.nyc.gov/home/terms-of-use.page): free use, no guarantee of accuracy and no endorsement by the city of third-party analyses. Details and suggested citation in [`docs/fuentes.md`](docs/fuentes.md) (Spanish). |
| What is versioned | Only aggregates (`reports/`) and 5 recorded API rows for the tests. The raw data (93 MB) are downloaded with `python descargar_datos.py`. |
| License | The **code** is [MIT](LICENSE) (© 2026 Erick Guarnizo). The **data** follow NYC Open Data's terms. The figures are my own calculation, not official statistics. |

---

## 2. Findings

### 2.1 Event, censoring and data quality

* **Event** = the request has `status = Closed` and a `closed_date` no later than the cut-off. **Censoring** = any other case: at the
  cut-off it was still open and we only know it took **at least** `cut-off − creation`.
* Censoring is **administrative**: only the cut-off date produces it; no request is "lost" earlier. That is why it is non-informative
  (a key assumption of Kaplan-Meier and Cox), and an outcome such as "did it close in ≤ 7 days?" is observed for the whole cohort, which
  ends 26 days before the cut-off.
* Of 7,559,591 rows, **7,544,678** remain: 7,342,811 closures and **201,867 censored (2.68%)**.

| Problem | Cases | Decision |
| :--- | ---: | :--- |
| Closed before it was opened (impossible date) | 2,082 | Dropped (93% are from DOT and DEP) |
| `Closed` with no closing date | 12,831 | Dropped: we know it closed, not when |
| Closing date but open status (probably reopened) | 18,724 | Censored at the cut-off: the status rules |
| Closed after the cut-off | 34 | Censored at the cut-off |
| Instant closure (duration 0) | 119,871 | Kept and flagged: they are real administrative closures |
| Null ZIP or outside NYC · missing borough | 63,542 · 6,475 | Kept; they only leave the territorial analyses |
| Duplicate `unique_key` | 0 | — |

![Quality and censoring](reports/figures/01_calidad_y_censura.png)

### 2.2 Why not use the average of the closed requests

The average of closed requests has **two** problems: (1) it **drops the open ones**, which are precisely the slow ones, and (2) even
without censoring, the distribution has a huge tail (59.1% close within a day, but there are cases lasting months), so the mean does not
represent the typical case. Treating the open ones as "closed at the cut-off" does not work either: it shortens them.

**Retrospective cut-off experiment.** To avoid relying on a simulation, the cohort created in Oct–Dec 2024 was taken and what we would
have seen had the download been made on **2025-01-15** was rebuilt. It is compared with the "truth" we know today, with almost no
censoring:

| Agency | Requests | Open at the fictitious cut-off | Naive median | KM median | True median | Naive mean | True mean |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| All agencies | 907,223 | 7.0% | 9.1 h | **13.4 h** | 13.4 h | 3.5 days | 11.6 days |
| NYPD | 400,222 | 0.0% | 1.6 h | **1.6 h** | 1.6 h | 3.8 h | 3.8 h |
| HPD | 235,836 | 10.0% | 2.7 days | **3.0 days** | 3.0 days | 5.7 days | 14.8 days |
| DSNY | 73,806 | 2.3% | 1.3 days | **1.3 days** | 1.3 days | 3.3 days | 4.6 days |
| DOT | 45,888 | 6.2% | 1.8 days | **2.1 days** | 2.1 days | 4.9 days | 12.8 days |
| DOHMH | 19,811 | 14.9% | 1.0 days | **2.6 days** | 2.6 days | 20.6 days | 25.6 days |
| DOB | 25,709 | 34.5% | 2.5 days | **14.2 days** | 14.2 days | 11.1 days | 78.0 days |
| DPR | 21,559 | 40.8% | 4.6 days | **27.2 days** | 27.2 days | 13.0 days | 78.0 days |
| TLC | 10,260 | 46.4% | 25.6 days | **46.5 days** | 51.0 days | 26.0 days | 63.2 days |
| EDC | 7,823 | 94.7% | 25.8 days | **not reached** | 171.0 days | 25.7 days | 142.1 days |

* Where there is a lot of censoring, the naive median falls far short (DOB: 2.5 days vs. 14.2 true days) and **Kaplan-Meier recovers
  it** (14.2 days). The naive mean is even worse: 11.1 days vs. 78.0 days.
* With the Economic Development Corporation (EDC), 95% was still open: Kaplan-Meier answers **"median not reached"**, which is the honest
  answer. The naive mean (25.7 days) invents an answer; the true one was 171.0 days.
* At NYPD, with almost zero censoring, all methods agree: the bias only appears where there is censoring.

### 2.3 Kaplan-Meier by agency, complaint type, borough and channel

The 10 agencies with the most requests (95% CI of the median by the Brookmeyer-Crowley method on the log(−log) band):

| Agency | Requests | % censored | KM median (95% CI) | Closed within 7 days | Within 30 days | Naive mean |
| :--- | ---: | ---: | :--- | ---: | ---: | ---: |
| NYPD | 3,404,989 | 0.0% | **1.3 h** (1.3 h – 1.3 h) | 100.0% | 100.0% | 3.0 h |
| HPD | 1,647,990 | 2.0% | **4.0 days** (4.0 days – 4.0 days) | 61.6% | 85.5% | 14.9 days |
| DSNY | 686,984 | 1.1% | **1.5 days** (1.5 days – 1.5 days) | 88.8% | 96.6% | 3.6 days |
| DOT | 489,985 | 4.7% | **2.5 days** (2.4 days – 2.5 days) | 68.3% | 89.9% | 9.4 days |
| DEP | 427,705 | 1.7% | **23.4 h** (23.3 h – 23.5 h) | 83.2% | 96.0% | 4.5 days |
| DPR | 250,070 | 23.1% | **19.0 days** (18.8 days – 19.4 days) | 38.8% | 55.1% | 41.5 days |
| DOB | 220,866 | 6.3% | **11.7 days** (11.5 days – 12.2 days) | 44.9% | 60.9% | 46.7 days |
| DOHMH | 169,211 | 6.4% | **5.1 days** (5.0 days – 5.3 days) | 52.1% | 62.5% | 22.6 days |
| DHS | 88,289 | 2.5% | **7.7 h** (7.6 h – 7.8 h) | 87.0% | 93.4% | 4.1 days |
| TLC | 75,493 | 34.2% | **122.5 days** (120.0 days – 124.7 days) | 18.4% | 27.8% | 80.6 days |

![Kaplan-Meier by agency](reports/figures/03_kaplan_meier_agencias.png)

* **Channel:** through the mobile app the median is 2.2 h and through the web 6.1 h, vs. 1.9 days by phone. It is not that the phone
  "works worse": 40% of what arrives by phone are housing complaints (HPD), which take days, vs. 7% in the app, where 77% are police
  matters closed within hours. The Cox model separates both effects (section 2.4).
* **Unadjusted borough:** Queens 5.4 h, Brooklyn 8.2 h, Bronx 12.0 h, Manhattan 14.2 h, Staten Island 16.5 h. Manhattan appears among
  the slowest because of its complaint mix, and this order changes after adjustment.

![Kaplan-Meier by borough and channel](reports/figures/04_kaplan_meier_borough_y_canal.png)
![Medians by complaint type](reports/figures/05_medianas_por_tipo_de_queja.png)

**Log-rank tests** (H0: the same curve in every group). With millions of rows everything is "significant": the test rules out chance,
but **the effect size** is read in the medians and the HRs, not in the p-value.

| Comparison | Groups | χ² | df | p-value |
| :--- | ---: | ---: | ---: | ---: |
| agency | 10 | 7,051,706 | 9 | < 1e-300 |
| complaint type | 21 | 6,128,322 | 20 | < 1e-300 |
| borough | 5 | 12,097 | 4 | < 1e-300 |
| channel | 4 | 834,874 | 3 | < 1e-300 |
| borough, within Illegal Parking | 5 | 22,392 | 4 | < 1e-300 |
| borough, within Noise - Residential | 5 | 56,252 | 4 | < 1e-300 |
| borough, within HEAT/HOT WATER | 5 | 10,811 | 4 | < 1e-300 |
| borough, within Street Condition | 5 | 1,390 | 4 | 1.3e-299 |
| borough, within Rodent | 5 | 1,907 | 4 | < 1e-300 |

### 2.4 Cox model and the proportional hazards assumption

The "hazard" is the instantaneous rate of **closing**: **HR > 1 = closes faster** than the reference; HR < 1, slower. Two models are
fitted with `lifelines` on a random sample of 200,000 requests:

* **Model A** (agency + borough + channel + time of day; C = 0.755): the agency dominates. Compared with NYPD, a Parks request has a
  97% lower probability of closing at every moment (HR 0.03); a Housing (HPD) request, 94% lower (HR 0.06).
* **Model B** (stratified by complaint type; C = 0.542): each complaint type has its own baseline hazard, so boroughs are compared
  **within the same type**. Its concordance is low on purpose: it no longer "wins" by predicting with the complaint type.

| Covariate (model B) | HR (95% CI) | Business reading |
| :--- | :--- | :--- |
| Created on a weekend | **0.98** (0.97–0.99) | at every moment, 2% less likely to close (slower) |
| Created from 10 p.m. to 6 a.m. | **1.06** (1.05–1.07) | at every moment, 6% more likely to close (faster) |
| Borough Bronx | **0.87** (0.85–0.88) | at every moment, 13% less likely to close (slower) |
| Borough Brooklyn | **0.94** (0.93–0.95) | at every moment, 6% less likely to close (slower) |
| Borough Queens | **0.91** (0.90–0.92) | at every moment, 9% less likely to close (slower) |
| Borough Staten Island | **1.04** (1.01–1.06) | at every moment, 4% more likely to close (faster) |
| Channel mobile app | **0.96** (0.95–0.97) | at every moment, 4% less likely to close (slower) |
| Channel other/unknown | **0.79** (0.77–0.81) | at every moment, 21% less likely to close (slower) |
| Channel web | **1.04** (1.03–1.05) | at every moment, 4% more likely to close (faster) |

References: Manhattan, phone, weekday from 6 a.m. to 10 p.m.

![Hazard ratios](reports/figures/06_cox_hazard_ratios.png)

**Does the proportional hazards (PH) assumption hold? Not entirely, and that is a finding.**

1. *Grambsch-Therneau test* (scaled Schoenfeld residuals, 40,000 rows): in model A, the largest violation is `agencia=DEP`
   (χ² = 407.3), and 3 of the 5 largest are agencies. That is why model B **stratifies** by complaint type instead of estimating an HR
   per agency. In model B, the largest is `borough=BRONX` (χ² = 21.5).
2. *log(−log S) curves* by borough: they are not parallel.
3. *HR by time window*: re-estimating model B only with the requests still open at the start of each window, the Bronx HR goes from
   **0.67** (0–1 d) to 1.08 (1–7 d), 1.29 (7–30 d) and **1.47** (> 30 d). **Business reading:** in the Bronx it is harder for a
   complaint to close in the first hours, but among those still open after a week they close faster than in Manhattan. The overall HR
   (0.87) is an average of both phases, dominated by the first day, when most closures happen.

![PH assumption](reports/figures/07_supuesto_riesgos_proporcionales.png)

### 2.5 Territorial equity: are some neighborhoods served more slowly?

For a measure that does not depend on the PH assumption, **indirect standardization** is used: for each request, the "expected"
probability of closing within a horizon (1 hour, 8 hours, 1 day, 7 days) is that of the whole city in its **complaint type ×
descriptor** cell. An **O/E** (observed/expected) below 1 means that the borough or ZIP closes less than its complaint mix predicts.

| Borough | Requests | Closed ≤ 7 d | Expected ≤ 7 d | **O/E 7 d** (95% CI) | O/E ≤ 1 h | O/E ≤ 8 h | O/E ≤ 1 day |
| :--- | ---: | ---: | ---: | :--- | ---: | ---: | ---: |
| Brooklyn | 2,277,063 | 80.9% | 81.2% | **0.996** (0.995–0.996) | 1.057 | 1.008 | 0.986 |
| Bronx | 1,656,465 | 81.4% | 81.6% | **0.998** (0.998–0.999) | 0.822 | 0.954 | 1.004 |
| Queens | 1,829,773 | 83.3% | 83.3% | **1.000** (0.999–1.000) | 0.995 | 1.000 | 1.000 |
| Manhattan | 1,482,757 | 78.4% | 78.1% | **1.003** (1.003–1.004) | 1.129 | 1.031 | 1.014 |
| Staten Island | 292,145 | 80.9% | 78.5% | **1.030** (1.029–1.032) | 0.959 | 1.055 | 1.027 |

* **Unadjusted, Manhattan looks the slowest** (78.4% within 7 days); adjusted for its mix, it is practically at the expected level. At 7
  days the Bronx (O/E 0.998) and Brooklyn (0.996) are just below, Manhattan just above (1.003) and Staten Island clearly above (1.030).
* **The Bronx gap is in the first hours:** its O/E is 0.822 at 1 hour, 0.954 at 8 hours and 1.004 at 1 day. It is the same pattern the
  Cox model's window HRs show, now without the PH assumption. For a manager, the useful question is not "is the Bronx slower?" but "why
  does the first response take longer?" (a hypothesis to investigate, which these data cannot confirm: NYPD patrol load during peak
  hours of noise complaints).
* **ZIP codes:** of 181 ZIPs with at least 1,000 requests, 114 deviate from the expected level with a 5% false discovery rate
  (Benjamini-Hochberg): 56 slower and 58 faster. The deviations are small (90% of ZIPs between 0.980 and 1.025). 12 of the 58 faster
  ZIPs (21%) are in Staten Island, which receives only 4% of requests.

| ZIP | Borough | Requests | Closed ≤ 7 d | Expected | O/E |
| :--- | :--- | ---: | ---: | ---: | ---: |
| 10044 | Manhattan | 1,924 | 55.9% | 63.4% | **0.883** |
| 10037 | Manhattan | 22,180 | 69.1% | 71.5% | **0.966** |
| 10475 | Bronx | 10,764 | 75.9% | 78.3% | **0.969** |
| 10459 | Bronx | 55,257 | 72.6% | 74.4% | **0.976** |
| 11249 | Brooklyn | 29,366 | 79.0% | 80.9% | **0.977** |
| 10306 | Staten Island | 33,946 | 79.6% | 77.3% | **1.031** |
| 10308 | Staten Island | 13,842 | 78.6% | 76.0% | **1.034** |
| 10312 | Staten Island | 35,687 | 80.0% | 77.3% | **1.036** |
| 10301 | Staten Island | 33,706 | 81.6% | 78.5% | **1.039** |
| 10307 | Staten Island | 8,702 | 82.6% | 79.2% | **1.043** |

The slowest ZIP is 10044 (O/E 0.883). It is Roosevelt Island: a small residential island with its own administration and access.

![Territorial equity](reports/figures/08_equidad_territorial.png)

> **Correlation is not causation.** A low O/E is compatible with fewer resources, but also with harder cases within the same cell
> (older buildings, recurring problems), with repeated complaints closed together, with differences in how each agency records the
> "closure", or with who reports (311 measures reported demand, not real need). Without socioeconomic data the difference cannot be
> attributed to income or neighborhood composition.

### 2.6 Evolution over time: is it getting better or worse?

| Period | KM median | Closed ≤ 7 days | Mix-adjusted O/E |
| :--- | ---: | ---: | ---: |
| Oct-2024 to Sep-2025 | 8.0 h | 82.4% | 1.011 |
| Oct-2025 to Sep-2026 | 10.0 h | 79.9% | 0.990 |

* **Seasonality:** the monthly median rises every winter (maximum 28.3 h in 2026-01; minimum 3.7 h in 2025-06) because the mix
  changes: heating and hot water complaints go from 1.0% of requests (2025-07) to 22.9% (2026-01), and they are resolved in days, not
  hours.
* **Trend:** adjusting for the mix, the monthly O/E goes from 1.032 (2024-10) to 0.967 (2026-08). The second year is a bit slower, but
  the difference is a few points.

| Agency | Median year 1 | Median year 2 | Change |
| :--- | ---: | ---: | ---: |
| DOB | 14.3 days | 9.5 days | -34% |
| DHS | 8.1 h | 7.4 h | -9% |
| DEP | 23.9 h | 22.9 h | -4% |
| DPR | 19.1 days | 19.0 days | -1% |
| NYPD | 1.3 h | 1.3 h | +1% |
| HPD | 3.7 days | 4.3 days | +18% |
| DSNY | 1.3 days | 1.7 days | +27% |
| DOT | 2.0 days | 2.9 days | +47% |
| DOHMH | 1.1 days | 13.2 days | +1,101% |

* **Be careful reading the table as performance:** the jump at Health (DOHMH, from 1.1 days to 13.2 days) is mostly a **process
  change**. DOHMH's instant closures fell from 31% to 10% (for rodents, from 60% to 25%), and 72% of food establishment complaints close
  at **exactly 60.0 days**, an administrative closure by deadline (the vertical drop in figure 03). "Time to closure" measures the
  administrative record, not necessarily the solution of the problem.

![Monthly evolution](reports/figures/09_evolucion_mensual.png)

---

## 3. Architecture

```mermaid
flowchart LR
    A["Socrata API<br/>NYC Open Data 311<br/>(erm2-nwe9)"] -->|"$select · $where per month<br/>$order + $offset · retries"| B["data/raw/paginas/<br/>YYYY-MM/pagina_*.parquet<br/>(resumable cache)"]
    B --> C["nyc311_crudo.parquet<br/>7.5 M rows"]
    C --> D["limpieza.py<br/>validation · duration · censoring"]
    D --> E["nyc311_supervivencia.parquet"]
    E --> F["supervivencia.py<br/>Kaplan-Meier · log-rank · RMST<br/>(numpy, validated with lifelines)"]
    E --> G["cox.py<br/>lifelines CoxPH · PH test<br/>HR by window"]
    E --> H["sesgo.py · equidad.py<br/>retrospective cut-off · O/E · FDR"]
    F & G & H --> I["reports/<br/>resultados.json · tables · curves"]
    I --> J["graficos.py<br/>PNG figures"]
    I --> K["cifras_readme.py<br/>README and guide"]
    I --> L["Streamlit app"]
    I --> M["notebooks 01–04"]
```

## 4. Technical decisions

| Decision | Why |
| :--- | :--- |
| **My own** Kaplan-Meier and log-rank in numpy (`src/nyc311/supervivencia.py`) | With 7.5 M rows and durations to the second there are millions of distinct times. Aggregating with `np.unique` + `np.bincount` and accumulating the log-rank in blocks keeps RAM bounded. The tests check that they match lifelines (difference < 1e-10) and the Freireich textbook example (χ² = 16.79). |
| `lifelines` for Cox, on a 200,000 sample | Fitting Cox with ties (Efron) on 7.5 M rows is slow and heavy. With 200,000 rows the HR CIs already measure ±1–3%, and the fit takes about 30 s. |
| Cut-off date = last published `created_date`, fixed in a manifest | The dataset is updated daily: a closure after that update does not exist in the API yet. Using the local clock would inflate the duration of open requests. Fixing it in the manifest keeps the definition even if the download resumes days later. |
| Stratify by complaint type (model B) | Agency and complaint type strongly violate PH. Stratifying gives each type its own baseline hazard, without imposing a shape, and compares boroughs within the same type. |
| HR by window with left truncation (`entry_col`) | Shows **how** PH is violated in business language, instead of just reporting a p-value that, with this n, is always ≈ 0. |
| O/E with indirect standardization at 7 days | An equity measure without the PH assumption, understandable to management, and with no censoring bias: the outcome is observed for every request. |
| Benjamini-Hochberg for the ZIPs | With 181 comparisons, an uncorrected 5% threshold would produce about 9 false positives by chance. |
| README and guide generated from `reports/` | No figure is written by hand; `tests/test_cifras_readme.py` fails if the text drifts from the results. |

## 5. Limitations

* **"Closure" is administrative.** Some agencies close by deadline (food at 60 days), refer elsewhere (instant closures) or close in
  bulk. A process change moves the median without changing the actual service (section 2.6).
* **Observational, not causal.** Cox and O/E control for complaint type, channel and time of day, but not for severity within each
  type, the age of buildings or each district's resources.
* **PH assumption partially violated.** The overall HRs are averages over time; the equity conclusions also rely on the O/E and the
  window HRs.
* **Reopenings.** The 18,724 requests with a closing date and open status are treated as censored. If there really was a first closure,
  those agencies' speed is slightly underestimated.
* **Recent cohorts.** The 2026 months have less follow-up. Kaplan-Meier handles it, but if an agency records closures late, the last
  months would look somewhat slower.
* **Cox on a sample.** The HRs come from 200,000 requests (fixed seed); the other results use all of them.

## 6. How to reproduce

```bash
python -m venv .venv
.venv\Scripts\activate            # Windows  (Linux/macOS: source .venv/bin/activate)
pip install -r requirements.txt
pip install -e .

python descargar_datos.py         # ~15 min, 93 MB; resumable if interrupted
python -m nyc311.pipeline         # ~5 min, ~4 GB RAM peak: cleaning, analysis, tables and figures
python -m nyc311.cifras_readme    # regenerates the Spanish README and guide from reports/
python scripts/crear_notebooks.py
jupyter nbconvert --to notebook --execute --inplace notebooks/*.ipynb
pytest -q                         # tests (no network)
streamlit run app/streamlit_app.py
```

The app only reads `reports/tablas/` (the Kaplan-Meier curves are downloaded with
`python ../scripts/artifacts.py fetch --project nyc311-analisis-supervivencia`), so it works without downloading the raw data.

## 7. Structure

```
├── descargar_datos.py            # resumable download (wrapper around nyc311.descarga)
├── src/nyc311/
│   ├── descarga.py               # Socrata API: pagination, retries, cache, manifest
│   ├── limpieza.py               # validation, event and censoring
│   ├── supervivencia.py          # Kaplan-Meier, CIs, median, RMST, log-rank
│   ├── sesgo.py                  # retrospective cut-off experiment
│   ├── cox.py                    # Cox A/B, PH test, HR by window
│   ├── equidad.py                # standardized O/E, Benjamini-Hochberg
│   ├── pipeline.py · graficos.py · cifras_readme.py · etiquetas.py · config.py
├── notebooks/                    # 01 ingestion and quality · 02 Kaplan-Meier · 03 Cox · 04 findings
├── app/streamlit_app.py          # curve by complaint type and borough
├── reports/                      # resultados.json, tablas/, figures/
├── scripts/                      # README templates and notebook generator
├── tests/                        # pytest (recorded API responses in tests/datos/)
└── docs/                         # GUIA_PASO_A_PASO.md · fuentes.md (Spanish)
```
