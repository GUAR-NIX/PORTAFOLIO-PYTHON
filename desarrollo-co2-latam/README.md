🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# 🌎 Growing without emitting more? Development and CO2 in Latin America

Can Latin American countries grow without increasing their emissions? I join **World Bank** figures (real GDP, population, energy,
poverty) with **Our World in Data / Global Carbon Project** figures (territorial CO2, consumption-based CO2 and CO2 by fuel) for **20
countries between 1990 and 2024** (18 with complete PPP GDP enter the decoupling, Kaya and Kuznets analyses; Cuba and Venezuela only
appear in the emissions). With that panel I measure each country's **GDP–CO2 decoupling**, compare **Ecuador** with the region
through a **Kaya decomposition**, and test the **environmental Kuznets curve**, explaining its limits honestly.

![Python](https://img.shields.io/badge/Python-3.14%20(tested)-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-country--year%20panel-150458?logo=pandas)
![statsmodels](https://img.shields.io/badge/statsmodels-fixed%20effects%20%7C%20cluster%20%7C%20HAC-4a7ab8)
![Streamlit](https://img.shields.io/badge/Streamlit-app-FF4B4B?logo=streamlit&logoColor=white)
![Tests](https://img.shields.io/badge/pytest-43%20passing-success)

---

## 📌 Questions it answers

| # | Question | Technique | Answer |
|---|---|---|---|
| 1 | Who grew without increasing CO2 in 2000–2024? | Rates between three-year averages + OECD and Tapio classification | **Nobody in absolute terms.** 14 of 18 countries decoupled in **relative** terms; Bolivia, Peru, Honduras and Haiti, not at all |
| 2 | And after the commodity boom (2012–2024)? | Subperiods and 10-year rolling windows | **Brazil, Mexico and Argentina** cut their CO2 while growing, but very little (0.2% to 1.3% a year) |
| 3 | Does the conclusion hold with another CO2 measure? | Consumption-based CO2 and CO2 with land use | With **consumption** CO2 it gets worse: 6 countries with no decoupling (Ecuador among them) |
| 4 | How does Ecuador compare with the region? | Intensities + Kaya with LMDI | It emits **the same per person** (2.54 t) while being 29% poorer: **41% more CO2 per dollar** |
| 5 | Why did Ecuador's CO2 double? | LMDI decomposition (no residual) | **+92%**: population (+47 points) and wealth (+57) against decarbonization of −19; energy efficiency **got worse** (+6) |
| 6 | Is there a Kuznets curve in Latin America? | Panel with country + year fixed effects, clustered errors, country bootstrap | **No.** β₂ is never significant and the turning point (USD 338 thousand) is 9 times above the richest country in the sample |

## 🏗️ Architecture

```mermaid
flowchart LR
    A["World Bank API<br/>9 indicators · JSON"] -->|"descarga.py<br/>cache + retries"| R[("data/raw<br/>16 MB")]
    B["Our World in Data<br/>owid-co2-data.csv"] -->|descarga.py| R
    R --> L["limpieza.py<br/>JSON → table · ISO3<br/>coverage and missing years"]
    L --> U["union.py<br/>1-to-1 join by ISO3<br/>population check<br/>regional aggregate"]
    U --> P[("panel_latam.csv<br/>735 rows · 250 KB")]
    P --> D["desacople.py<br/>OECD · Tapio · rolling"]
    P --> K["kaya.py<br/>LMDI"]
    P --> Z["kuznets.py<br/>FE · cluster · bootstrap"]
    D & K & Z --> F["reports/<br/>11 figures · CSV · JSON"]
    P --> S["Streamlit app"]
```

One command runs everything (download included): `python -m desarrollo_co2.pipeline`

## 🧹 Data engineering

| Real problem in the sources | Solution |
|---|---|
| The names do not match (`Venezuela, RB` vs. `Venezuela`) | Join by **ISO 3166-1 alpha-3**, with Spanish names taken from the code |
| OWID mixes countries with aggregates (`World`, `South America`) | Filtered by the ISO3 list: the aggregates have no code |
| The World Bank API sometimes stalls or cuts off | `descarga.py` with a disk cache, retries and increasing backoff |
| Silent duplicate rows when joining | `merge(validate="one_to_one", indicator=True)`: **700 of 700** rows present in both sources |
| World Bank or OWID population for per-capita figures? | Cross-check: maximum difference **0.0%** (it is the same series) |
| Cuba and Venezuela with no PPP GDP | Excluded from decoupling, Kaya and Kuznets; the region is the **sum of 18 countries** with complete series |
| Gaps: consumption CO2 until 2023 (no Cuba or Haiti), renewables until 2021, poverty with < 20% of years in 3 countries | **No imputation**: a coverage table with the missing years per country and variable ([figure](reports/figures/01_cobertura.png)) |
| Gas or coal empty in countries that do not use them | The only exception: 0 only if the fuels with data already add up to the total (±2%) |
| Ecuador 1994: CO2 halves and comes back in 1995 | A source artifact, documented; the analysis starts in 2000 and uses three-year averages |

## 📊 Results

### 1 · Decoupling 2000–2024: relative yes, absolute no

![Decoupling by country](reports/figures/04_desacople_paises.png)

| | Real GDP | CO2 | CO2/GDP elasticity | OECD | Tapio |
|---|---:|---:|---:|---|---|
| **Latin America (18)** | +2.45%/year | +1.47%/year | 0.60 | Relative | Weak decoupling |
| **Ecuador** | +3.40%/year | +3.00%/year | **0.88** | Relative | **Coupling** |
| Mexico (best) | +1.55%/year | +0.58%/year | 0.37 | Relative | Weak decoupling |
| Bolivia (worst) | +3.51%/year | +4.76%/year | 1.36 | No decoupling | Expansive negative decoupling |

* The rates compare **three-year averages** (2000–02 vs. 2022–24) so that a crisis, drought or pandemic year does not decide the
  label.
* The OECD rule is binary: Paraguay (0.96), Ecuador (0.88), Guatemala and El Salvador come out as "relative" by tenths. With
  **Tapio**'s bands (0.8–1.2 = coupled) there are **6 coupled countries**, not 2.

| Subperiods: absolute decoupling comes with little growth | 10-year rolling windows |
|---|---|
| ![Subperiods](reports/figures/05_desacople_subperiodos.png) | ![Rolling](reports/figures/06_desacople_movil.png) |

In 2012–2024 the region as an aggregate did lower its CO2 (−0.16%/year with GDP at +1.34%/year), thanks to **Brazil, Mexico and
Argentina**. On the other hand, Guatemala, Paraguay, Peru, Bolivia and El Salvador **coupled more**. No 10-year window had more than
5 of 18 countries in absolute decoupling.

**Robustness** (2000–2023): with **consumption CO2** (which counts the emissions of what is imported) there are **6 countries with no
decoupling** instead of 3 (Ecuador, Honduras, Panama and Peru move into that category): part of the territorial decoupling is CO2
emitted in another country. With **land-use CO2** 10 absolute decouplings appear because deforestation in the early 2000s was very
high, but that series is very uncertain.

### 2 · Ecuador vs. the region

![Ecuador vs. region](reports/figures/07_ecuador_vs_region.png)

| 2024 | Ecuador | Latin America (18) | Ecuador / region |
|---|---:|---:|---:|
| CO2 per person | 2.54 t | 2.54 t | 1.00 |
| GDP per capita (2021 PPP USD) | 13,922 | 19,683 | 0.71 |
| **CO2 per USD of GDP** | **0.182 kg** | 0.129 kg | **1.41** |
| Primary energy per person | 12.7 MWh | 15.9 MWh | 0.80 |
| CO2 per kWh of energy | 0.199 kg | 0.160 kg | 1.25 |
| CO2 that comes from oil | 86% | 58% | |

| Kaya: why did CO2 rise? | Ecuador: CO2 is almost all oil |
|---|---|
| ![Kaya](reports/figures/08_kaya_lmdi.png) | ![Sources](reports/figures/09_ecuador_fuentes_co2.png) |

* **LMDI 2000–2024** (three-year averages, no residual): in Ecuador CO2 rose **+92%**. Population **+47** points, wealth **+57**,
  energy intensity **+6** (got worse), carbon content of energy **−19** (less CO2 per unit of energy; hydropower is the likely
  explanation, but it was not measured here). In the region: +38% = +28 +35 −7 −18.
* The difference with the region is that Ecuador **did not gain energy efficiency** and burns almost only oil. Between 2014 and 2019
  CO2 fell from 43.8 to 40.1 Mt and since 2021 it has been growing again, with a record of 46.0 Mt in 2024. This project does not
  decompose CO2 by electricity source, so the causes are context or hypotheses, not results: the arrival of large hydropower plants
  from 2016 (Coca Codo Sinclair, Sopladora) would have displaced thermal generation, and in 2024 the drought and the blackouts would
  have increased backup thermal generation.
* Measured by **consumption**, Ecuador emits 9.6% more than it emits on its territory (2023) and its 2000–2023 elasticity is **1.01:
  no decoupling**.

### 3 · Environmental Kuznets curve: it does not appear

![Kuznets](reports/figures/10_kuznets.png)

ln(CO2 pc) = αᵢ + δₜ + β₁·ln(GDP pc) + β₂·ln(GDP pc)² · 18 countries × 35 years = 630 observations · errors clustered by country

| Model | β₂ | p of β₂ | Turning point | % of observations above the turning point |
|---|---:|---:|---:|---:|
| Pooled OLS | −0.066 | 0.75 | USD 23 million | 0% |
| Country fixed effects | −0.008 | 0.82 | ~10²¹ USD | 0% |
| **Country + year fixed effects** | **−0.036** | **0.26** | **USD 337,812** | **0%** |
| Country + year FE, cubic | — | 0.42 | — | — |
| Country + year FE, consumption CO2 | +0.002 | 0.94 | no inverted U | — |

* **Country bootstrap** (999 replicates): 88% give an inverted U, but the turning point goes from **USD 8,300 to 6 × 10¹⁸**
  (percentiles 5–95). The "expected" sign is not enough: the curvature is so slight that the maximum can be anywhere.
* The **per-country elasticities** range from 0.06 (Mexico) to 1.30 (Guatemala) and barely depend on average income (r = −0.17): a
  regional parabola averages very different trajectories ([figure](reports/figures/11_kuznets_pendientes.png)).

> **Limits I explain in [notebook 5](notebooks/05_curva_kuznets.ipynb):** a short income range (USD 1,200–36,000), correlation ≠
> causation, omitted variables (hydropower, oil, subsidies), trending series (risk of spurious regression), a functional form that
> forces a maximum to exist, emissions leakage and only 18 groups for the clustered errors. **Conclusion:** emissions grow with
> income less and less than proportionally, but there is no evidence that they will fall on their own as countries get richer.

## 🖥️ Interactive app

`streamlit run app/streamlit_app.py`: pick a country, comparison countries, period and CO2 measure (territorial or consumption). It
computes on the fly the rates, the elasticity and the OECD and Tapio classification of every country, and accepts links like
`?pais=Brasil&desde=2012&hasta=2024&medida=consumo`.

| Ecuador 2000–2024 | Brazil 2012–2024 | Ecuador with consumption CO2 |
|---|---|---|
| ![Ecuador app](reports/app/01_app_ecuador.png) | ![Brazil app](reports/app/02_app_brasil_2012_2024.png) | ![Consumption app](reports/app/03_app_ecuador_consumo.png) |

## 📓 Notebooks (executed, with results; in Spanish)

1. [Ingestion, join and quality](notebooks/01_ingesta_y_calidad.ipynb): cache, ISO3, 1-to-1 join, coverage and missing years
2. [Exploratory analysis](notebooks/02_analisis_exploratorio.ipynb): emissions vs. income, the region over time, fuels, consumption and
   land use
3. [GDP–CO2 decoupling](notebooks/03_desacople_pib_co2.ipynb): OECD and Tapio classification, subperiods, rolling windows, robustness
4. [Ecuador vs. the region](notebooks/04_ecuador_vs_region.ipynb): intensities, CO2 sources, Kaya with LMDI
5. [Environmental Kuznets curve](notebooks/05_curva_kuznets.ipynb): 5 specifications, bootstrap, heterogeneity and limits

## 🧠 Technical decisions

* **GDP in PPP at constant 2021 prices** (not in current dollars): it compares the real volume of production across countries and
  years, without the noise of the exchange rate or inflation.
* **Fossil + industry CO2 (territorial)** as the main measure: it is the most complete and accurate series. Consumption and land use
  are used for robustness, not mixed in.
* **Three-year averages at the ends**: a single year (2020, a drought, a crisis) can flip a country's label.
* **Two classifications (OECD and Tapio)**: the binary one is the usual one in reports; Tapio avoids calling an elasticity of 0.96
  "decoupling".
* **Region = sum, not average**: an average of rates would give Haiti and Brazil the same weight. If a member is missing in a year,
  the total is left empty.
* **Additive LMDI** for Kaya: it splits the change with no residual (a test checks it).
* **Errors clustered by country + country bootstrap** in Kuznets: with 35 years per country, classic errors exaggerate the precision.

## 🚀 How to run it

Detailed guide for Windows, with interview questions: **[docs/GUIA_PASO_A_PASO.md](docs/GUIA_PASO_A_PASO.md)** (Spanish)

```bash
python -m venv .venv && .venv\Scripts\activate
pip install -r requirements.txt
pip install -e .
python descargar_datos.py             # downloads the data to data/raw (cache; --forzar to refresh)
python -m desarrollo_co2.pipeline     # panel, analysis, figures and reports/resultados.json (~1 min)
pytest                                # 43 tests
streamlit run app/streamlit_app.py    # works with the panel stored in Git, without downloading anything
```

## 📁 Structure

```
├── descargar_datos.py        downloads from the official sources to data/raw (cache)
├── src/desarrollo_co2/
│   ├── config.py             countries (ISO3), indicators, periods, palette
│   ├── descarga.py           World Bank API and OWID CSV with cache and retries
│   ├── limpieza.py           JSON → table, filters, coverage and missing years
│   ├── union.py              join by ISO3, checks, derived variables, regional aggregate
│   ├── desacople.py          rates, OECD and Tapio classification, rolling windows, robustness
│   ├── kaya.py               LMDI decomposition
│   ├── kuznets.py            fixed-effects panel, clustered errors, bootstrap, per-country slopes
│   ├── graficos.py           11 figures with a consistent style
│   └── pipeline.py           orchestrator (one command)
├── notebooks/                5 executed notebooks
├── app/                      Streamlit app
├── tests/                    43 tests (pytest), including app smoke tests
├── data/procesados/          panel_latam.csv and cobertura.csv (in Git)
└── reports/                  figures, app screenshots, CSV and resultados.json
```

## 📚 Sources and licenses

* **World Bank — World Development Indicators**, via [API v2](https://datahelpdesk.worldbank.org/knowledgebase/articles/889392)
  (`https://api.worldbank.org/v2/`). License [CC BY 4.0](https://datacatalog.worldbank.org/public-licenses#cc-by). Indicators:
  `NY.GDP.MKTP.PP.KD`, `NY.GDP.PCAP.PP.KD`, `SP.POP.TOTL`, `SP.URB.TOTL.IN.ZS`, `NV.IND.TOTL.ZS`, `EG.FEC.RNEW.ZS`,
  `EG.ELC.ACCS.ZS`, `SI.POV.DDAY`, `AG.LND.FRST.ZS`.
* **Our World in Data — CO2 and Greenhouse Gas Emissions** ([repository](https://github.com/owid/co2-data), data from the Global
  Carbon Project and other sources). License [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

Data downloaded in October 2026; with another download the figures may change slightly because of source revisions.

**License:** the **code** in this repository is [MIT](LICENSE) (© 2026 Erick Guarnizo); the **data** keep each source's own license,
cited above (CC BY 4.0).

## 👤 Author

**Erick Guarnizo** · Systems Engineer · [LinkedIn](https://www.linkedin.com/in/erick-g-571a7b3b4)
