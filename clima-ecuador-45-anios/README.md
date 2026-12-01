🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 🌦️ 45 years of climate in Ecuador: what changed, and how much can we trust the answer?

Is Ecuador warming? Are there more heat waves or heavy rains? How much does El Niño weigh? To answer that I extract **11.8 million
hourly records from the ERA5 reanalysis** (1980–2024) for **22 cities on the Coast, in the Highlands, the Amazon and Galápagos**,
plus 8 points with NOAA stations. From them I compute trends with **Mann-Kendall corrected for autocorrelation and Sen's slope**,
anomalies relative to 1981–2010, **14 ETCCDI extreme indices** and the lagged relationship with El Niño. Finally I validate ERA5
against **surface stations** to know what can and cannot be trusted.

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-11.8%20M%20hourly%20rows-150458?logo=pandas)
![ERA5](https://img.shields.io/badge/ERA5-AWS%20Open%20Data%20%C2%B7%20.om-4a7ab8)
![Statistics](https://img.shields.io/badge/Mann--Kendall-Hamed--Rao%20%C2%B7%20Sen%20%C2%B7%20FDR-6250d6)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-42%20passing-success)

---

## 📌 Questions it answers

| # | Question | Technique | Answer |
|---|---|---|---|
| 1 | Is Ecuador warming? | Mann-Kendall + Hamed-Rao, Sen's slope, FDR | **Yes: +0.24 °C per decade** (p = 0.002), **+1.06 °C since 1980**. Significant in 18 of 22 cities (not in Galápagos, Salinas or Portoviejo) |
| 2 | Are days or nights warming more? | Tmax and Tmin trends | **Nights**: Tmin rises significantly in 19 cities (all remain so with FDR) and Tmax in 12 (only 6 survive FDR) |
| 3 | Are heat waves increasing? | ETCCDI indices with each city's own thresholds | **Yes: from 13 to 52 days a year** in heat waves (1981–90 vs. 2015–24). Highlands: +8.3 days per decade |
| 4 | Is it raining more or less? | Trends in rainfall and 9 extreme rainfall indices | **No clear change**: 18 of 22 cities have no trend. In the Amazon, fewer rainy days but more intense ones |
| 5 | How much does El Niño weigh, and how far ahead? | Lagged correlations and effective sample size | Temperature: r = 0.70 in Galápagos and 0.60 on the Coast; the Highlands and the Amazon respond **2–3 months later**. El Niño **dries the Highlands** |
| 6 | Does the ONI anticipate the Coast's rains? | ONI vs. Niño 1+2 by rainy season | **Less than people think**: 2015-16 had a record ONI and normal rain. January–April rain is explained far better by **Niño 1+2 (r = 0.84) than by the ONI (r = 0.43)** |
| 7 | Can ERA5 be trusted in the Andes? | Validation against 8 NOAA GHCN-Daily stations | **For temperature variability (anomalies, relative extremes), yes; for absolute values and rainfall totals, no**: errors of ×0.3 to ×4.6 and rain almost every day. The long-term slopes could not be checked against stations |

## 🏗️ Architecture

```mermaid
flowchart LR
    S3["AWS Open Data<br/>s3://openmeteo · ERA5 .om<br/>7 variables × 95 blocks"] -->|"descarga.py<br/>range reads · cache<br/>retries · resumable"| R[("data/raw/era5<br/>665 Parquet · 114 MB")]
    API["Open-Meteo API<br/>each point's cell<br/>+ 2-year daily sample"] -->|pauses · 429| R
    N["NOAA: ONI, Niño 1+2<br/>GHCN-Daily (8 stations)"] --> R
    R --> A["agregacion.py<br/>u/v → wind · Magnus → RH<br/>altitude correction<br/>UTC → local time"]
    A --> Q["calidad.py<br/>gaps · ranges · spurious spikes<br/>local time · equal to the API"]
    Q --> H[("hourly<br/>11.8 M rows")]
    H --> D[("daily · monthly<br/>493 thousand point-days")]
    D --> T["tendencias.py<br/>MK · Hamed-Rao · Sen<br/>FDR · Pettitt"]
    D --> E["extremos.py<br/>14 ETCCDI indices"]
    D --> O["enso.py<br/>lags · effective n<br/>ONI vs. Niño 1+2"]
    D --> V["validacion.py<br/>ERA5 vs. stations"]
    T & E & O & V --> F["reports/<br/>18 figures · 28 CSV<br/>resultados.json"]
    D --> APP["Streamlit app"]
```

One command runs everything: `python descargar_datos.py` (20–40 min the first time) and
`python -m clima_ecuador.pipeline --sin-descarga` (~50 s).

## 🧹 Data engineering

| Real problem | Solution |
|---|---|
| The free API weighs each request as `days/14 × variables/10`: 45 years × 22 cities × 7 variables ≈ **25,000 calls**, and the limit is **10,000 per day** (shared by IP) | The same Open-Meteo ERA5 is on **AWS Open Data** in `.om` format. With `omfiles` + anonymous `s3fs` I read **only each point's bytes** from 4 GB files: 665 blocks in ~30 min, with no call limit |
| The PC shut down twice in the middle of the download | **Atomic** writes (`.tmp` → rename) and validation of each block on resume (it is read, has 30 columns and ≥ 504 hours): 643 valid blocks were skipped and 22 were downloaded |
| Is my daily aggregation correct? | I compare it with the **daily API** on 16,060 days: rainfall and radiation **0.000 difference**, Tmean 0.025 °C (rounding) |
| Daily rainfall did not reconcile (0.15–0.60 mm/day) | Hour *t*'s rainfall is that of the hour **ending** at *t*: the day adds from 01:00 to 24:00. With that, difference 0 |
| With `elevation=nan` the API picks **another cell** for 3 cities | The sample is requested at the exact cell's center with `cell_selection=nearest` |
| **Wind spikes of 255 km/h** with 17 km/h gusts in Guayaquil | Impossible (mean wind cannot exceed the gust): 209 hours (0.002%) nulled; **195 fall at 08–09 UTC**, a reanalysis artifact |
| The 25 km cell is not at the city's altitude (Riobamba: 2,754 m vs. 3,684 m) | Temperature correction with −6.5 °C/km, the same idea Open-Meteo uses |
| Galápagos: the islands are smaller than one cell | ERA5 treats them as sea. It is flagged (`celda_mar`) and explained in the validation |
| An artificial jump in the reanalysis? | **Pettitt test on the detrended series**: 0 of 22 cities with a significant jump |
| Local time: mainland Ecuador UTC−5, Galápagos UTC−6 | Check: the radiation peak falls at 12–1 p.m. local time in every region |

## 📊 Results

### 1 · Ecuador is warming +0.24 °C per decade

![Warming stripes](reports/figures/05_franjas_calentamiento.png)

| Region | Tmean (°C/decade) | 95% CI | p (Hamed-Rao) | Tmax | Tmin |
|---|---:|---|---:|---:|---:|
| **Ecuador (22 cities)** | **+0.24** | — | **0.002** | +0.23 | +0.18 |
| Highlands | +0.27 | 0.13 to 0.41 | 0.0004 | +0.26 | +0.18 |
| Coast | +0.26 | 0.05 to 0.47 | 0.011 | +0.21 (n.s.) | +0.24 |
| Amazon | +0.24 | 0.11 to 0.35 | 0.0006 | +0.22 | +0.18 |
| Galápagos | +0.05 | −0.12 to 0.22 | 0.50 | n.s. | n.s. |

* **+1.06 °C in 45 years.** The 4 warmest years are **2023, 2015, 2024 and 2016**: all with El Niño on top of the trend.
* The fastest-warming city is **Santo Domingo (+0.35 °C/decade)**, followed by Quito (+0.33) and Ibarra (+0.31).
* **Galápagos has no significant trend**: its temperature is dominated by El Niño and its ERA5 cell is ocean.

| Trend by city (Sen + 95% CI) | Trend map |
|---|---|
| ![Cities](reports/figures/07_tendencias_ciudades.png) | ![Map](reports/figures/16_mapa_tendencia_temperatura.png) |

**Why correcting for autocorrelation matters.** A warm year tends to follow another, and that makes the original Mann-Kendall
declare "significant" too often. With Hamed-Rao, **Salinas and Portoviejo lose significance** (20 → 18 cities). In Galápagos the
correction factor comes out < 1 because of the El Niño cycle and would make the test *more* permissive (Puerto Ayora's Tmin:
p 0.49 → 0.07), so the correction is applied **only when it is conservative** (factor ≥ 1). The 18 cities remain significant after
correcting for multiple tests (Benjamini-Hochberg).

![Correction](reports/figures/08_correccion_autocorrelacion.png)

### 2 · Heat waves: 4 times more days than in the 80s

| Average of 22 cities | 1981–1990 | 2015–2024 | Change |
|---|---:|---:|---:|
| Warm days (% with Tmax > p90) | 10.6% | 27.3% | ×2.6 |
| Warm nights (% with Tmin > p90) | 9.4% | 32.7% | ×3.5 |
| **Days in heat waves** (≥ 3 consecutive days above p90) | **13** | **52** | **×3.9** |
| Heat waves per year | 2.7 | 10.4 | ×3.9 |
| Rain on very wet days (R95pTOT, mm) | 435 | 567 | +30% |
| Longest dry spell (days) | 30.4 | 30.9 | no change |

![Extremes](reports/figures/09_extremos_regiones.png)

* Significant trends in extreme heat in the **Highlands** (every index; heat waves +8.3 days/decade) and the **Amazon**; on the
  Coast, warm nights.
* **Extreme rainfall:** no trends on the Coast, in the Highlands or Galápagos. In the **Amazon, fewer rainy days (−4.4/decade) but
  more intense ones (Rx1day +4.5 mm/decade)**. With a caveat: between 2017 and 2019 ERA5 shows a pulse of rain in the 6 Amazon
  cities (Coca: 5,051 mm in 2018 vs. the usual ~3,400) that the stations cannot confirm because they have gaps in exactly those
  years.

![Extremes table](reports/figures/10_extremos_tendencias.png)

### 3 · El Niño: what matters is the sea off the coast

| Strong El Niño episode (ONI ≥ 1.5) | Max ONI | Coast rainfall | Galápagos rainfall | Coast Tmean anomaly |
|---|---:|---:|---:|---:|
| 1982-10 to 1983-03 | 2.14 | **349%** of normal | 838% | +1.4 °C |
| 1997-08 to 1998-02 | 2.37 | **414%** | 685% | +1.4 °C |
| 2015-08 to 2016-03 | **2.59** | **100%** | 128% | +1.7 °C |
| 2023-09 to 2024-02 | 1.99 | **83%** | 205% | +1.9 °C |

The record ONI (central Pacific) of 2015-16 **did not bring floods** to the Coast. What brings them is the sea warming **off the
coast** (the Niño 1+2 region):

![ONI vs. Niño 1+2](reports/figures/18_enso_oni_vs_nino12.png)

| January–April rainfall (45 years) | r with ONI | r with Niño 1+2 |
|---|---:|---:|
| Coast | 0.43 (Spearman 0.19, n.s.) | **0.84** (Spearman 0.63, p < 0.001) |
| Galápagos | 0.47 | **0.76** |
| Highlands | **−0.33** (Spearman −0.41) | 0.00 |

* **Temperature** responds to El Niño across the country: r = 0.70 in Galápagos and 0.60 on the Coast with no lag; in the
  **Highlands (r = 0.55) and the Amazon (0.43) with a 2–3 month delay**: a useful early warning.
* **El Niño dries the Highlands** (r = −0.22 with monthly rainfall; −0.41 in January–April), through the atmosphere, not the coastal
  sea.
* The correlations are tested with an **effective sample size**: 540 autocorrelated months are equivalent to 35–380 independent data
  points. Without that correction, Amazon rainfall would come out "significant" (p = 0.035 vs. 0.13).

| Lags | Coast rainfall and ONI |
|---|---|
| ![Lags](reports/figures/11_enso_rezagos.png) | ![Coast](reports/figures/12_enso_costa.png) |

### 4 · Seasonality

![Climatology](reports/figures/03_climatologia_regiones.png)

| Region (1981–2010 normal) | Rainfall (mm/year) | Tmax | Tmin | Regime |
|---|---:|---:|---:|---|
| Coast | 1,606 | 27.5 °C | 22.1 °C | One rainy season (Feb–Apr): 59% of the rain in 4 months |
| Highlands | 2,010* | 19.1 °C | 10.8 °C | **Bimodal** (Mar–Apr and Oct–Dec) |
| Amazon | 2,961 | 27.4 °C | 20.0 °C | Rains all year |
| Galápagos | 442 | 25.0 °C | 22.2 °C | The most seasonal: 76% in 4 months |

\* Overestimated by ERA5 (see validation). With the **hourly data**: in the Highlands and the Amazon the rain is afternoon convective
(peak at 12–2 p.m.) and the Highlands' daily temperature range (≈ 7 °C) is three times that of Galápagos
([figure](reports/figures/04_ciclo_diurno.png)).

### 5 · Validation: what to trust in ERA5

![Validation](reports/figures/14_validacion_estaciones.png)

| Station (GHCN-Daily) | Altitude | Tmax bias | Tmin bias | r Tmax anomalies | ERA5 / station rainfall | Rainy days ERA5 vs. station |
|---|---:|---:|---:|---:|---:|---:|
| Izobamba (Quito) | 3,058 m | −2.9 °C | +2.4 °C | 0.56 | **×1.6** | 98% vs. 67% |
| Cañar | 3,083 m | −2.3 °C | −0.2 °C | 0.43 | **×4.6** | 86% vs. 46% |
| Loja La Argelia | 2,160 m | −0.7 °C | +1.3 °C | 0.40 | ×1.1 | 64% vs. 57% |
| Puyo | 960 m | −0.7 °C | +0.8 °C | 0.58 | ×0.5 | 85% vs. 77% |
| La Concordia | 360 m | −1.5 °C | +0.1 °C | 0.39 | ×0.6 | 75% vs. 58% |
| San Cristóbal (Galápagos) | 19 m | **−5.1 °C** | +0.9 °C | 0.71 | ×0.3 | 12% vs. 27% |

* ERA5 **flattens the daily cycle** in the mountains (lower Tmax, higher Tmin): a 25 km cell averages valleys, slopes and páramo.
* In Galápagos the cell is **sea**: it does not reproduce the island's daytime warming (−5 °C in Tmax).
* **Daily anomalies** are tracked reasonably well (r = 0.39–0.71): ERA5 is useful for **variability and relative extremes**, not for
  absolute values. What was validated are the biases and that correlation; **the long-term slope was not checked against the
  stations** (none has 10 years with ≥ 300 days a year), so the trends in this project are the reanalysis's, with its limits.
* **Rainfall** fails in amount (×0.3 to ×4.6) and frequency (almost-daily drizzle in the Andes), although it gets the rainiest months
  right (monthly r 0.40–0.76).

> **Limitations:** only 8 GHCN stations with recent data (INAMHI does not publish its series in an open, downloadable format), with
> long gaps; ERA5 is a model, not an observation; the altitude correction with a fixed lapse rate is an approximation.
> **Improvements:** ERA5-Land (0.1°) for temperature, CHIRPS for rainfall, quantile bias correction with INAMHI stations.

## 🖥️ Interactive app

`streamlit run app/streamlit_app.py`: pick a city, variable and period. It computes on the fly Sen's trend with corrected
Mann-Kendall, the annual cycle, the correlation with El Niño by lag and the extremes (first 10 years vs. the last 10). It accepts
links such as `?ciudad=Cuenca&variable=precip&desde=1990&hasta=2024`.

| Quito, temperature | Guayaquil, rainfall | Puerto Ayora, Tmax 1990–2024 |
|---|---|---|
| ![Quito](reports/app/01_app_quito.png) | ![Guayaquil](reports/app/02_app_guayaquil_lluvia.png) | ![Puerto Ayora](reports/app/03_app_puerto_ayora_1990.png) |

## 📓 Notebooks (executed, with results; in Spanish)

1. [Download and quality checks](notebooks/01_descarga_y_calidad.ipynb): why S3 and not the API, cells, spurious spikes, exact
   comparison with the API
2. [Normal climate and seasonality](notebooks/02_climatologia_y_estacionalidad.ipynb): climatology by region, the Highlands'
   bimodal regime, daily cycle with hourly data
3. [Trends and anomalies](notebooks/03_tendencias_y_anomalias.ipynb): Mann-Kendall step by step, Hamed-Rao vs. Yue-Wang, FDR,
   Pettitt
4. [Extreme events](notebooks/04_extremos.ipynb): 14 ETCCDI indices, heat waves, heavy rain, dry spells
5. [El Niño](notebooks/05_el_nino.ipynb): lags, effective size, strong episodes, ONI vs. Niño 1+2
6. [ERA5 validation](notebooks/06_validacion_era5.ipynb): biases, rainfall, what to use and what not

## 🧠 Technical decisions

* **A single model, ERA5 at 0.25°, for all 45 years.** The API's default model (`best_match`) mixes ERA5, ERA5-Land and the 9 km IFS
  since 2017: a change of resolution halfway through the series would create false trends.
* **Mann-Kendall + Sen** instead of linear regression: it does not assume normality and El Niño years do not drag the slope.
* **Hamed-Rao with a floor of 1:** it corrects positive autocorrelation (which inflates significance) without making the test more
  permissive when there is negative autocorrelation. Yue-Wang gives a factor of 0.50 in Quito: I discarded it for that reason.
* **Extreme thresholds specific to each city and day of the year** (90th percentile of 1981–2010, 5-day window): that way ERA5's
  absolute biases cancel out.
* **Effective sample size** in every correlation with El Niño: without it, almost any correlation comes out significant.
* **Regions = simple mean of their cities**: each city weighs the same (with 22 points there is no area or population to weight
  by).
* **Verify before analyzing:** my own aggregation is compared with the API on 16,060 days; wind spikes are detected with a physical
  rule (wind > gust + 20 km/h).

## 🚀 How to run it

Detailed guide for Windows, with interview questions: **[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md)** (Spanish)

```bash
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
pip install -e .
python descargar_datos.py                          # ERA5, ONI, Niño 1+2, GHCN, provinces (20–40 min, resumable)
python -m clima_ecuador.pipeline --sin-descarga    # series, analysis, 18 figures and resultados.json (~50 s)
pytest                                             # 42 tests
streamlit run app/streamlit_app.py                 # after `python ../scripts/artifacts.py fetch --project clima-ecuador-45-anios`
```

## 📁 Structure

```
├── descargar_datos.py          downloads from the official sources to data/raw (resumable cache)
├── src/clima_ecuador/
│   ├── config.py               22 cities, 8 stations, variables, periods, palette
│   ├── descarga.py             S3 (.om) with range reads, API with pauses and 429, ONI, Niño 1+2, GHCN
│   ├── agregacion.py           hourly → daily (local time) → monthly → annual; wind, humidity, altitude
│   ├── calidad.py              completeness, gaps, ranges, spurious spikes, local time, comparison with the API
│   ├── clima.py                1981–2010 climatology, anomalies, daily cycle, seasonality
│   ├── tendencias.py           Mann-Kendall, Hamed-Rao, Yue-Wang, Sen, Benjamini-Hochberg, Pettitt
│   ├── extremos.py             14 ETCCDI indices by city and year
│   ├── enso.py                 lags, effective size, composites, episodes, ONI vs. Niño 1+2
│   ├── validacion.py           ERA5 vs. GHCN-Daily stations
│   ├── graficos.py             18 figures and maps (province GeoJSON, no GIS dependencies)
│   └── pipeline.py             orchestrator
├── notebooks/                  6 executed notebooks
├── app/streamlit_app.py        explorer by city
├── tests/                      42 tests (checked against pymannkendall, synthetic data, real data, app)
├── data/procesados/            daily and monthly tables and indices (9.6 MB, in the artifacts-v1 release)
└── reports/                    figures, screenshots, 28 CSV and resultados.json
```

## 📚 Sources and licenses

* **ERA5** (Copernicus Climate Change Service / ECMWF), served by **[Open-Meteo](https://open-meteo.com/)**:
  [Historical Weather API](https://open-meteo.com/en/docs/historical-weather-api) and its archive on
  [AWS Open Data](https://registry.opendata.aws/open-meteo/) (`s3://openmeteo/data/copernicus_era5/`). Open-Meteo data under
  [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/); ERA5 under the Copernicus license. Hersbach et al. (2020), *The ERA5
  global reanalysis*, QJRMS.
* **ONI** and **Niño 1+2**: NOAA PSL ([oni.data](https://psl.noaa.gov/data/correlation/oni.data),
  [nina1.anom.data](https://psl.noaa.gov/data/correlation/nina1.anom.data)), public domain.
* **GHCN-Daily**: NOAA NCEI ([access by station](https://www.ncei.noaa.gov/data/global-historical-climatology-network-daily/access/)),
  public domain.
* **Province boundaries**: [geoBoundaries](https://www.geoboundaries.org/) (ECU ADM1), CC0.
* Methods: Mann (1945), Kendall (1975), Sen (1968), Hamed and Rao (1998), Yue and Wang (2004), Benjamini and Hochberg (1995),
  Pettitt (1979), Bretherton et al. (1999), ETCCDI indices (Zhang et al. 2011).

Data downloaded in October 2026.

**License:** the **code** in this repository is [MIT](LICENSE) (© 2026 Erick Guarnizo); the **data** keep each source's own
license, cited above.

## 👤 Author

**Erick Guarnizo** · Systems Engineer · [LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4)
