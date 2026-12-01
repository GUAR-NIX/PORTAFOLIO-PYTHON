🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 🌋 How often does Ecuador shake hard? Seismicity and the Ring of Fire with the USGS catalog

I consume the **USGS FDSN API** (paginated, with retries and cache) to build three catalogs: **3,214 M≥2.5 earthquakes in the
extended Ecuador region (1970–2025)**, **87,784 M≥5 earthquakes worldwide (1973–2025)** to compare **13 zones of the Ring of Fire**,
and the M≥6 events since 1900. With them I homogenize the magnitudes, fit the **Gutenberg-Richter law** (Mc and b-value by maximum
likelihood with 95% CIs), estimate **return periods for M≥6 and M≥7** and fit the **Omori-Utsu law** to the aftershocks of the
**2016 Pedernales earthquake (M7.8)**.

> ⚠️ **Seismic statistics estimate long-term average frequencies. They do not predict when or where the next earthquake will be.**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![API](https://img.shields.io/badge/API-USGS%20FDSN-2a78d6)
![SciPy](https://img.shields.io/badge/SciPy-maximum%20likelihood-8CAAE6?logo=scipy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-Parquet-150458?logo=pandas)
![Streamlit](https://img.shields.io/badge/Streamlit-pydeck%20map-FF4B4B?logo=streamlit&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-38%20passing-success)

---

## 📌 Questions it answers

| # | Question | Technique | Answer |
|---|---|---|---|
| 1 | Where do earthquakes concentrate? | Maps by depth, east–west cross-section | **58%** are shallow (<70 km), on the coast: the contact between plates. The remaining **42%** are intermediate (70–300 km) under the Sierra and the Amazon: the **Nazca plate sinking** (a nest at 100–200 km under Puyo–Macas) |
| 2 | What b-value does Ecuador have? | Aki-Utsu + Shi-Bolt + bootstrap; Mc by MAXC and by b-value stability | **b = 0.85 [0.72–0.97]** with Mc = 5.6. With the "textbook" Mc (5.0) it comes out as 1.30, but that is an **artifact** of mixing mb and Mw scales |
| 3 | Is it different from the rest of the Ring? | Same catalog and method in 13 zones, common Mc 5.5 | Ecuador has the **lowest b (0.88 [0.76–1.01])**: proportionally more large earthquakes. Its 95% CI does not overlap with 10 of the other 12 zones; only with Mexico and Colombia–Panama |
| 4 | How often an M≥7 in the region? | Declustered Gutenberg-Richter + Poisson; baseline: counting | **Every 5.0 years on average [3.3–8.5]**: annual probability **18% [11–26%]**. The real count gives 3.5 years (1970–2025) and 5.0 years (1900–2025) |
| 5 | And a shallow M≥7, like Pedernales? | Same, depth <70 km only | **Every 10.4 years [6.0–21.9]** (9% a year); 7 were observed in 56 years (8.0 years) |
| 6 | How did the Pedernales aftershocks decay? | Omori-Utsu by maximum likelihood (Ogata) vs. exponential | **p = 0.91 ± 0.08**, c = 0.09 days: indistinguishable from the original Omori law (p = 1). The exponential model loses by **ΔAIC = 80**. **53%** of the year's M≥4.9 aftershocks came in the first week |

## 🏗️ Architecture

```mermaid
flowchart LR
    A["USGS FDSN API<br/>CSV · max. 20,000 per query"] -->|"cliente_usgs.py<br/>1 year per query · split if full<br/>429/503 retries · 1 s pause"| R[("data/raw/usgs<br/>115 cached responses")]
    P["Plate boundaries (Bird 2003)<br/>Natural Earth coastlines"] -->|descarga.py| R
    R --> U["Raw Parquet<br/>per catalog"]
    U --> C["calidad.py<br/>event types · duplicates<br/>fixed depth · mb/Ms → Mw"]
    C --> D[("data/procesados<br/>3 Parquet catalogs")]
    D --> G["gutenberg_richter.py<br/>Mc MAXC + MBS · Aki b"]
    D --> K["desagrupar.py<br/>Gardner-Knopoff"]
    K --> T["retorno.py<br/>Poisson + bootstrap"]
    D --> O["omori.py<br/>Omori-Utsu MLE"]
    G & T & O --> F["reports/<br/>13 figures · CSV · JSON"]
    D --> S["Streamlit app<br/>map + filters"]
```

One command runs everything (download included, resumable): `python -m sismos.pipeline`

## 🧹 Data engineering and data quality

| Real problem | Solution |
|---|---|
| The API returns **at most 20,000 events** per query (the world with M≥2 in one year is ~40,000) | One query per year; if the API answers `400 … exceeds search limit` or a full page arrives, the interval is **split in two** recursively |
| The PC shuts down and the internet drops | Each response is saved in `data/raw/usgs/` with an atomic write; running again **only requests what is missing** (2nd run: 56 of 56 years of Ecuador from cache) |
| Respect the service | 1 s pause between calls, `Retry-After` on 429/503, nothing is requested twice. Total: **115 queries** |
| Inclusive interval boundaries in the API | `drop_duplicates("id")` when joining |
| **Mixed scales**: in Ecuador **83% is mb**, 12% Mw, 4% local magnitudes | mb and Ms → Mw with **Scordilis (2006)**; mb rises on average **+0.36** when converted to Mw. Local ≈ Mw (documented assumption) |
| Converting mb rounded to 0.1 creates **false peaks** every few Mw bins, which fool the maximum curvature | Each magnitude is spread at random (fixed seed) within its reporting bin before converting ([figure](reports/figures/01_calidad_magnitudes.png)) |
| **Fixed depth** (10/33/35 km): 25.8% in Ecuador, 31.4% worldwide | Flagged and not imputed; excluded from the subduction cross-section |
| Nuclear explosions (425), eruptions (55) and others in the world catalog | Only `type == earthquake` |
| The same earthquake with two `id`s (two networks) | Near-duplicates within <16 s and <50 km: 1 in Ecuador, 82 worldwide; the one with the better magnitude is kept |
| Aftershocks violate the Poisson assumption | **Gardner-Knopoff**: removes 48.4% of the Ecuador catalog before computing return periods |

## 📊 Results

### 1 · Where it shakes: the subduction of the Nazca plate

| Epicenter map (color = depth) | East–west cross-section (2.5°S–1.5°N) |
|---|---|
| ![Map](reports/figures/04_mapa_epicentros_ecuador.png) | ![Profile](reports/figures/05_perfil_subduccion.png) |

* **3,214 earthquakes** M≥2.5 in 1970–2025: 1,280 of M≥5, **73 of M≥6 and 16 of M≥7**. The largest was not Pedernales but the
  **M8.0 of 2019 in northern Peru, at 123 km depth**.
* Shallow earthquakes form a strip parallel to the coast (the subduction interface, where 1906, 1942, 1958, 1979 and 2016 happened).
  Toward the east the depth increases: regressing depth on distance gives an **apparent dip of ~16°** (a rough approximation: it mixes
  latitudes and uses longitude, not distance to the trench).
* **2016** was the most active year (**201 earthquakes**; the median is 48) because of the Pedernales aftershocks.

![Events per year](reports/figures/02_eventos_por_anio.png)

### 2 · Gutenberg-Richter: the "textbook" Mc misleads

![Gutenberg-Richter Ecuador](reports/figures/06_gutenberg_richter_ecuador.png)

| Ecuador 1970–2025 | Mc | Earthquakes ≥ Mc | Aki b [95% CI Shi-Bolt] | 95% CI bootstrap | Least-squares b (baseline) |
|---|---:|---:|---:|---:|---:|
| Maximum curvature + 0.2 | 5.0 (±0.05) | 1,280 | 1.30 [1.22–1.39] | [1.23–1.40] | 0.91 |
| **b-value stability (MBS)** | **5.6** | **179** | **0.85 [0.72–0.97]** | [0.74–1.00] | 0.87 |

* With Mc = 5.0 the b-value comes out as 1.30, but it is **not stable**: it falls to ~0.85 from M5.5 upward
  ([figure](reports/figures/07_estabilidad_valor_b.png)). Below M5.5 almost everything is converted mb; above, measured Mw. Scordilis's
  average conversion does not manage to join the two scales and the distribution bends.
* The **MBS** criterion (Cao and Gao, 2002) chooses Mc = 5.6. **Tests with simulated data** confirm the pattern: with a wide detection
  ramp, MAXC underestimates Mc (3.6–3.7 when the real one is 4.0) and MBS gets it right (3.9–4.0).
* The **least-squares** baseline gives 0.91 with Mc = 5.0: it does not detect the problem and also has no valid standard error (the
  cumulative points are not independent).
* **The acid test** is the counting baseline: with Mc = 5.0 the line predicts an M≥7 every **15.5 years**, when in 1970–2025 there were
  **16** (one every 3.5 years). With Mc = 5.6 it predicts one every **5.0 years**, compatible with what was observed.

### 3 · Ecuador versus the Ring of Fire

![b-value by zone](reports/figures/09_valor_b_por_zona.png)

| Zone (world M≥5, 1973–2025) | M≥5 earthquakes | M≥7 | % at >70 km | b (M≥5.5) [95% CI] |
|---|---:|---:|---:|---:|
| **Ecuador** | 540 | 14 | 28.0 | **0.88 [0.76–1.01]** |
| Mexico | 765 | 23 | 11.1 | 0.96 [0.84–1.07] |
| Colombia–Panama | 842 | 7 | 17.6 | 1.05 [0.95–1.16] |
| Peru | 1,292 | 21 | 37.3 | 1.13 [1.02–1.25] |
| Japan | 3,972 | 32 | 11.8 | 1.16 [1.10–1.21] |
| Northern Chile | 1,949 | 16 | 54.4 | 1.21 [1.12–1.31] |
| Tonga–Kermadec | 10,062 | 60 | 34.3 | 1.42 [1.37–1.46] |

(All 13 zones in [`reports/valor_b_cinturon.csv`](reports/valor_b_cinturon.csv).)

* A low b means **more large earthquakes for every small one**. Ecuador is at the low end of the Ring, which is consistent with an
  interface that accumulates stress and releases it in large earthquakes (1906 M8.8; 1979 M7.7; 2016 M7.8). Note: its M≥5.5 catalog
  has only 215 earthquakes, which is why its CI is wide.
* **Baseline vs. model:** extrapolating the line from M5.5 to M7, Gutenberg-Richter **falls short in 12 of 13 zones** (median: there are
  **1.38 times** more M≥7 than it predicts). Where b is high because of the mb/Mw mix (Tonga, Philippines, Kamchatka) the error reaches
  ×1.8–2.4. In Ecuador: 0.19 M≥7/year predicted vs. 0.26 observed.

![GR vs. counting](reports/figures/10_m7_gr_vs_conteo.png)

### 4 · Return periods in the extended Ecuador region

![Return periods](reports/figures/11_periodos_de_retorno.png)

| Model (Mc = 5.6, 1970–2025) | M≥6: return [95% CI] | P(M≥6 in a year) | M≥7: return [95% CI] | P(M≥7 in a year) |
|---|---:|---:|---:|---:|
| **Gutenberg-Richter, declustered** (b = 0.74) | **0.9 years [0.8–1.2]** | **67% [58–74%]** | **5.0 years [3.3–8.5]** | **18% [11–26%]** |
| Gutenberg-Richter, with aftershocks (b = 0.85) | 0.7 years [0.6–0.8] | 77% [70–83%] | 4.8 years [3.3–8.0] | 19% |
| Shallow only (<70 km), declustered | 1.6 years [1.3–2.2] | 45% [36–55%] | 10.4 years [6.0–21.9] | 9% |
| *Baseline: counting 1970–2025* | 1.0 years (55 mainshocks after declustering) | 63% | 3.5 years (16) [2.2–6.1] | 25% |
| *Baseline: counting 1900–2025* | — | — | 5.0 years (25) [3.4–7.8] | 18% |
| *With the maximum curvature Mc (5.0)* | 1.1 years | 60% [51–68%] | **15.5 years** ❌ | 6% |

The 55 earthquakes in the M≥6 baseline are the **mainshocks that remain after declustering** (Gardner-Knopoff); the full catalog has
73 of M≥6, aftershocks included.

**How to read it:** "every 5 years on average" means that, in the long run, in a 9° × 8° region that includes northern Peru and southern
Colombia there are about two M≥7 per decade. It does **not** mean the next one will arrive in 5 years, nor that after a large earthquake
"the danger has passed": the Poisson model has no memory. Return periods for a specific city are much longer than for the whole region,
and seismic design uses another tool (probabilistic seismic hazard analysis, with ground acceleration rather than magnitude).

### 5 · The 2016 Pedernales aftershocks follow Omori's law

| Map (≤150 km, following year) | Rate and cumulative count |
|---|---|
| ![Aftershock map](reports/figures/12_mapa_replicas_pedernales.png) | ![Omori](reports/figures/13_omori_pedernales.png) |

| Model (58 aftershocks M≥4.9) | Parameters | log L | AIC |
|---|---|---:|---:|
| **Omori-Utsu** λ = K/(t+c)^p | K = 5.8 ± 1.8 · c = 0.09 ± 0.11 days · **p = 0.91 ± 0.08** | −75.3 | 156.7 |
| Original Omori (p = 1) | K = 7.9 ± 1.3 · c = 0.23 ± 0.15 days | −75.8 | **155.7** |
| *Exponential (baseline)* | τ = 59 days | −116.5 | 236.9 |

* The USGS recorded **113 M≥2.5 aftershocks** within ≤150 km in the following year; Mc = 4.9 by maximum curvature. The exponent
  **p = 0.91 ± 0.08** is compatible with 1 (and with p = 1 the AIC even improves by one point: the extra parameter is not justified).
* Sensitivity to the threshold is low: **p between 0.91 and 0.99** with Mc from 4.5 to 5.0.
* The largest aftershock was **M6.9 on 18 May 2016 (day 32)**: ΔM = 0.9 relative to the mainshock, close to the 1.2 of **Båth's law**.

## 🧠 Technical decisions

| Decision | Why |
|---|---|
| Query **per year** and split only when needed | The typical case fits in one call; splitting into fixed months would multiply calls unnecessarily |
| Full world M≥5 and cut zones locally | 53 queries instead of 13 × 53 that would also overlap |
| **Mc by b-value stability**, not only by maximum curvature | MAXC is the most used method, but in a catalog with mixed scales it gives a b that contradicts the real M≥7 count |
| b by **maximum likelihood** (Aki-Utsu), not least squares | It is the unbiased estimator with a known error; least squares remains as a baseline |
| Two CIs for b (Shi-Bolt and bootstrap) | They agree in every case; the bootstrap does not assume normality |
| Decluster (Gardner-Knopoff) before the return periods | Poisson requires independent earthquakes; with aftershocks the M≥6 rate is inflated by 34% |
| Omori by **maximum likelihood** with K in closed form | Fitting a histogram by least squares depends on how the bins are built; the likelihood uses each exact time |
| Compare by AIC against p = 1 and the exponential | A good fit is not enough: it has to beat something simpler |
| Maps with matplotlib + GeoJSON (no cartopy) | Fewer dependencies; the layers are optional and the pipeline works without them |
| App with **pydeck** and single-layer Altair | Plotly and layered Altair do not render in Streamlit 1.66 on Python 3.14; pydeck does |

## ⚠️ Limitations

* **It is not a prediction** nor a seismic hazard study: there are no ground accelerations, no site effects, no separate seismic
  sources.
* The **USGS world catalog** for Ecuador is only complete from M~5 (for the b-value, from M5.6). The **IG-EPN** network records thousands
  of smaller earthquakes, but does not publish an equivalent open API.
* The **mb → Mw** conversion uses a global relation; a regional calibration would reduce the break in the distribution. The b-value
  depends on this decision, and I show it with the stability curve.
* The "extended Ecuador" box (9° × 8°) includes northern Peru and southern Colombia: the return periods are for **the region**, not for a
  city.
* Extrapolating Gutenberg-Richter to M≥7 assumes the line continues; in reality there is a maximum magnitude per fault. Also, with 56
  years of catalog, M≥8 events (1906) are almost outside the sample.
* Gardner-Knopoff is a fixed-window method; stochastic methods (ETAS) would separate aftershocks and background better.
* The **plate dip** from the cross-section is a rough, illustrative estimate.

## ▶️ How to reproduce it

```bash
cd sismicidad-ecuador-usgs
py -3.14 -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
pip install -e .

python descargar_datos.py              # a few minutes the first time (115 queries); afterwards from cache
python -m sismos.pipeline --sin-descarga   # ~10 s: catalogs, figures, CSV and resultados.json
pytest                                 # 38 tests, no internet
jupyter nbconvert --to notebook --execute --inplace notebooks/*.ipynb
streamlit run app/streamlit_app.py     # map with region, year and magnitude filters
```

| Notebook | Content |
|---|---|
| [01_descarga_y_calidad](notebooks/01_descarga_y_calidad.ipynb) | API cache, quality report, magnitude homogenization |
| [02_exploratorio_y_mapas](notebooks/02_exploratorio_y_mapas.ipynb) | Events per year, magnitude, depth; maps and subduction cross-section |
| [03_gutenberg_richter](notebooks/03_gutenberg_richter.ipynb) | Mc, b-value, stability, comparison of 13 zones |
| [04_periodos_de_retorno](notebooks/04_periodos_de_retorno.ipynb) | M≥6 and M≥7 return periods, declustered, and baselines |
| [05_replicas_omori](notebooks/05_replicas_omori.ipynb) | Pedernales aftershocks and Omori-Utsu |

| App: extended Ecuador | App: whole Ring of Fire |
|---|---|
| ![Ecuador app](reports/app/01_app_ecuador.png) | ![Ring app](reports/app/02_app_cinturon.png) |

Detailed guide and interview questions (Spanish): [docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md).

## 📁 Structure

```
sismicidad-ecuador-usgs/
├── descargar_datos.py          ← downloads the catalogs (resumable)
├── src/sismos/
│   ├── cliente_usgs.py         ← pagination, retries, pause and cache
│   ├── descarga.py · calidad.py · desagrupar.py
│   ├── gutenberg_richter.py · retorno.py · omori.py
│   ├── analisis.py · graficos.py · pipeline.py
├── app/streamlit_app.py
├── notebooks/                  ← 01–05, executed
├── data/procesados/            ← clean catalogs in Parquet (5 MB, in the `artifacts-v1` Release)
├── data/muestra/               ← 2016–2017 earthquakes for tests
├── reports/                    ← resultados.json, CSV, figures/, app/
└── tests/                      ← 38 tests; tests/grabadas/ = real API responses
```

## 📚 Sources, references and licenses

* **USGS Earthquake Catalog (ComCat)**, FDSN Event Web Service: <https://earthquake.usgs.gov/fdsnws/event/1/> — **public domain**
  (U.S. Government). Downloaded on 22 October 2026 (UTC).
* **PB2002 plate boundaries** (Bird, 2003, *G³* 4(3)), GeoJSON version from <https://github.com/fraxen/tectonicplates> — ODC-By 1.0.
* **Natural Earth** 1:50m coastlines and borders: <https://www.naturalearthdata.com/> — public domain.
* Aki (1965) · Utsu (1966) · Shi and Bolt (1982) · Gardner and Knopoff (1974) · Ogata (1983) · Cao and Gao (2002) · Woessner and Wiemer
  (2005) · Scordilis (2006, *J. Seismology* 10).

**License:** the **code** in this repository is [MIT](LICENSE) (© 2026 Erick Guarnizo); the **data** follow each source's own license,
cited above.
