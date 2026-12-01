🇺🇸 **English** · 🇪🇸 [Español](README.es.md)

# Ecuador's labor market with a weighted survey · INEC ENEMDU 2025 microdata (validated with 2024) and the official 2018–2025 series

![Python 3.14](https://img.shields.io/badge/Python-3.14-3776AB?logo=python&logoColor=white)
![INEC ENEMDU 2025](https://img.shields.io/badge/Microdata-INEC_ENEMDU_2025-0F4C81)
![INEC table](https://img.shields.io/badge/Matches_the_INEC_table-80%2F80_cells-15803D)
![Pytest](https://img.shields.io/badge/Tests-pytest-16A34A?logo=pytest&logoColor=white)
![Streamlit](https://img.shields.io/badge/App-Streamlit-FF4B4B?logo=streamlit&logoColor=white)

An analysis of Ecuador's labor market with the microdata of the **National Survey of Employment, Unemployment and Underemployment
(annual ENEMDU 2025)** from the **National Institute of Statistics and Censuses (INEC)**, respecting its complex sample design.

The project implements **Taylor linearization** from scratch for a stratified cluster design (`estrato = plan_muestreo`,
`upm = id_sector`, expansion factor `fexp`). With that engine, the **80 cells** of the official table (`10 indicators × 8 domains`)
**match what INEC published within rounding to one decimal**, both in the estimate and in the standard error (maximum difference
after rounding: `0.0 pp`). On that base it estimates **Mincer** equations with errors clustered by PSU, a
**Kitagawa-Oaxaca-Blinder** decomposition with a cluster *bootstrap*, quantile gaps ($P_{10} \dots P_{90}$), weighted **Lorenz
curves** (Gini = `0.451`, equal to the published `0.451`) and a poverty counterfactual.

> **What is my own calculation and what is not.** The 2025 figures are computed from microdata. The **2018–2025 series** in figure 02
> is the one **published by INEC** in its tables (there is no 2020). To check that the engine also reproduces other years, the
> **2024 microdata** were recomputed: 80/80 cells match the official series (section 2.3).
>
> The figures in the Spanish README are written by `python -m empleo_enemdu.cifras_readme` from `reports/` and a test checks that
> they match; this English page is a translation of the same run.

---

## 1. Data source and license

| Item | Detail |
| :--- | :--- |
| Publisher | National Institute of Statistics and Censuses (INEC), Ecuador · [ecuadorencifras.gob.ec](https://www.ecuadorencifras.gob.ec/) |
| Survey | Annual ENEMDU 2025 (person and dwelling microdata, tables, dictionary and SPSS syntax) and annual ENEMDU 2024 microdata (for validation only) |
| Download | 2025: 2026-10-21 · 2024: 2026-10-25 (URL, size and SHA-256 of each file in [`docs/fuentes.md`](docs/fuentes.md), Spanish) |
| Terms of use | Public, free-access data. This repository **does not redistribute the full microdata** (`data/raw/` is in `.gitignore`); they are downloaded from INEC with `python descargar_datos.py`, which uses verified TLS and checks each file's SHA-256 against [`docs/fuentes.md`](docs/fuentes.md) (it aborts on a mismatch). When reusing the figures, cite: *INEC, Encuesta Nacional de Empleo, Desempleo y Subempleo (ENEMDU) anual 2025*. Details in [`docs/fuentes.md`](docs/fuentes.md). |

| Sample in Git | [`data/muestra/muestra_enemdu_2025.parquet`](data/muestra) (180 KB) is a **subsample of INEC's public microdata**: 120 complete PSUs (5,552 people) of the cleaned ENEMDU 2025, with no names or addresses. It only serves to run the tests without network access. **The redistribution license of INEC's databases is not confirmed**: if you prefer not to publish it, delete the `data/muestra/` folder and the tests that use it are skipped. |
| License | The **code** is [MIT](LICENSE) (© 2026 Erick Guarnizo). The **data** follow INEC's terms (unconfirmed, see [`docs/fuentes.md`](docs/fuentes.md)). The figures are my own calculation and are not official statistics. |

---

## 2. Main findings (annual ENEMDU 2025)

### 2.1 Data quality: the sentinel codes
The database has `334,786` person records (`104,738` households) that expand to `18,855,042` inhabitants (`working-age population =
13,400,117`; `labor force = 8,612,073`; `employed = 8,304,522`). Labor income (`ingrl`) uses **`999999`** for those who do not report
(`480` cases) and **`-1`** for those with no monetary income (`1,471` cases).
* Averaging `ingrl` without cleaning those codes gives **`3,840.42 USD/month`**, vs. the correct weighted mean of **`498.97
  USD/month`** (**`7.7` times** more).

### 2.2 Match with INEC's official table (80/80 cells)
ENEMDU is not a simple random sample (SRS): it has **`150` strata** and **`7,780` primary sampling units (PSUs)**. Ignoring `fexp`
biases the rates (the sample has proportionally less rural labor force than the population) and ignoring the clusters underestimates
the standard errors: the `DEFT = √DEFF` ranges from **2.84x** to **6.68x**.

| National indicator (ENEMDU 2025) | Computed (%) | INEC official (%) | Diff. (pp, to 1 decimal) | Unweighted (%) | Bias without `fexp` (pp) | Complex SE (%) | Official SE (%) | Naive SRS SE (%) | `DEFT` | `DEFF` | Complex 95% CI |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **Adequate/full employment** | **37.1** | **37.1** | `0.0` | 41.7 | `+4.6` | 0.59 | 0.6 | 0.12 | **5.04x** | 25.36 | `[36.0; 38.3]` |
| **Underemployment** | **19.4** | **19.4** | `0.0` | 17.1 | `-2.3` | 0.36 | 0.4 | 0.10 | **3.73x** | 13.89 | `[18.7; 20.1]` |
| **Other non-full employment** | **30.8** | **30.8** | `0.0` | 28.4 | `-2.4` | 0.49 | 0.5 | 0.11 | **4.35x** | 18.96 | `[29.9; 31.8]` |
| **Unpaid employment** | **8.8** | **8.8** | `0.0` | 8.0 | `-0.8` | 0.46 | 0.5 | 0.07 | **6.68x** | 44.68 | `[7.9; 9.7]` |
| **Unemployment** | **3.6** | **3.6** | `0.0` | 4.4 | `+0.9` | 0.13 | 0.1 | 0.05 | **2.84x** | 8.07 | `[3.3; 3.8]` |
| **Informal sector (% of employed)** | **51.5** | **51.5** | `0.0` | 43.7 | `-7.8` | 0.81 | 0.8 | 0.12 | **6.48x** | 42.03 | `[49.9; 53.1]` |
| **Gross employment (% of working-age pop.)** | **62.0** | **62.0** | `0.0` | 60.7 | `-1.3` | 0.44 | 0.4 | 0.09 | **4.70x** | 22.11 | `[61.1; 62.8]` |
| **Global participation (% of working-age pop.)** | **64.3** | **64.3** | `0.0` | 63.5 | `-0.8` | 0.46 | 0.5 | 0.09 | **4.93x** | 24.33 | `[63.4; 65.2]` |

*"Diff." compares both figures rounded to one decimal, the precision INEC publishes at; it is not an exact difference of zero.*

![Sample design and INEC reconciliation](reports/figures/01_diseno_muestral_y_reconciliacion.png)

### 2.3 Official 2018–2025 series, 2024 validation and the territorial gap
* **Series published by INEC:** 2025 unemployment is **3.6%**, but **informality reaches 51.5% of the employed** (`+4.7 pp` vs.
  `46.8%` in 2018; the series' maximum was `52.5%` in 2023).
* **Validation with 2024 microdata:** with the same cleaning and the same engine (341,394 people, 4,973 PSUs), 80 of 80 cells match
  the official series when rounded to one decimal (for example, informality `52.37%` vs. `52.4%` published; adequate employment
  `35.88%` vs. `35.9%`). Details in `reports/tablas/validacion_microdatos_2024.csv`.
* **Area:** in **rural** areas **71.5%** of the employed are in the informal sector and only **21.9%** of the labor force has adequate
  employment, vs. **40.4%** and **45.3%** in **urban** areas.
* **Provinces:** informality ranges from **16.21% in Galápagos** and **28.43% in Pichincha** to **77.20% in Bolívar**, **81.54% in
  Napo** and **87.35% in Morona Santiago**. The provincial rates match the official 2025 series with a maximum difference of `0.1 pp`
  (rounding).

![2018-2025 evolution published by INEC](reports/figures/02_evolucion_mercado_laboral_2018_2025.png)

![Provincial profile of informality and adequate employment](reports/figures/03_radiografia_provincial_informalidad_adecuado.png)

### 2.4 Youth, ethnicity, gender and industries
* **Youth unemployment (ages 15–24):** **9.07%**, about **2.5 times** the national rate (3.6%). Only 21.8% of the young labor force
  has adequate employment and 20.4% works without pay (`n = 22,654` young people in the labor force).
* **Ethnic self-identification:** the **Indigenous** population has **76.91%** informality and **18.15%** adequate employment (mean
  income `349.78 USD`), vs. **46.47%** and **40.92%** in the **mestizo** population (`524.32 USD`).
* **Gender gap in adequate employment:** **42.43%** of men in the labor force vs. **29.96%** of women (`difference = +12.47 pp`,
  95% CI `[10.91; 14.03]`, `t = 15.68`, `p ≈ 1.5 × 10⁻⁵⁴`). Since men and women share households and census sectors, the within-PSU
  covariance is positive and the standard error of the difference (`0.80 pp`) is smaller than independence would imply
  (`1.01 pp`).
* **ISIC industries:** informality is **81.92% in agriculture, livestock and fishing** (31.1% of employment; median
  `240 USD/month`) and **76.27% in construction**, vs. **5.79% in education** (median `875 USD/month`) and **0.06% in public
  administration** (median `1,032 USD/month`).

![Gaps by ethnicity and education](reports/figures/04_brechas_demograficas_etnia_educacion.png)

![ISIC industries](reports/figures/05_ramas_actividad_informalidad_ingresos.png)

### 2.5 Unified Basic Wage (`470 USD`) and the Mincer equation
* In the **informal sector**, **83.9%** of the employed with income earn less than the basic wage (weighted median
  **`235 USD/month`**). In the **formal sector** the distribution concentrates at the basic wage (*lighthouse effect*): median
  **`555 USD/month`** and 24.3% below the basic wage.

![Income distribution and the basic wage's lighthouse effect](reports/figures/06_distribucion_ingresos_y_sbu.png)

* **Mincer equation** (`n = 138,381` employed people with a positive hourly wage in `7,780` PSUs). The table is generated from
  `reports/resultados.json`:

| Specification (WLS with `fexp`, SE clustered by PSU) | n | $\hat{\beta}_{\text{school}}$ | Return per year | $\text{SE}_{\text{cluster}}$ | $\text{SE}_{\text{WLS}}$ | SE ratio | Weighted $R^2$ | Reading |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **M1. Classic Mincer (schooling + exp + female + rural)** | 138,381 | `0.07085` | **+7.34%** | `0.00167` | `0.00048` | 3.51x | `0.2129` | Gross return to one year of schooling |
| **M2. + Formality and IESS social security** | 138,381 | `0.04226` | **+4.32%** | `0.00133` | `0.00047` | 2.86x | `0.3510` | Informal -31.83% · IESS member +35.33% |
| **M3. + Ethnicity, industry FE (21) and province FE (24)** | 138,381 | `0.03143` | **+3.19%** | `0.00136` | `0.00050` | 2.72x | `0.3932` | Return within the same province and industry |
| **M4. Formal sector subsample** | 77,133 | `0.07385` | **+7.66%** | `0.00189` | `0.00055` | 3.45x | `0.2198` | Return within the formal sector |
| **M5. Informal sector subsample** | 53,941 | `0.02142` | **+2.17%** | `0.00214` | `0.00084` | 2.53x | `0.0732` | Schooling pays little in informality |

* Controlling for formality and IESS membership (M2), the return per year of schooling falls from 7.34% to 4.32%: about **40%** of the
  gross return is associated with access to formal employment.
* **Diploma effect** (net of formality, vs. no schooling): basic **+5.57%** (not significant at 95%), high school **+16.80%**, technical
  higher education **+46.47%**, university **+59.98%** and graduate degree **+158.05%**.

![Mincer equation and diploma effect](reports/figures/07_ecuacion_mincer_y_efecto_diploma.png)

### 2.6 Oaxaca-Blinder and the gap by quantiles
* Men earn on average **`533.45 USD/month`** and women **`462.67 USD/month`** (a monthly gap of **`13.27%`**), partly because they work
  **`38.2`** vs. **`33.3` paid hours per week**.
* In **log hourly wage** the gap is **`0.0930` log points (`9.75%`)**. Kitagawa-Oaxaca-Blinder decomposition (Neumark pooled
  coefficients, percentile CI from a 120-replicate bootstrap by PSU):
  * **Endowments (explained part): `-0.0775`** (`-7.45%`, 95% CI `[-0.1040; -0.0563]`). It is **negative** because employed women have
    **more schooling (`10.93` vs. `9.97` years; contribution `-2.94 pp`)** and more formality among wage earners (`-2.74 pp`).
  * **Structure or returns (unexplained): `+0.1705`** (`+18.59%`, 95% CI `[0.1538; 0.1883]`). With equal observable characteristics,
    the adjusted gap exceeds the raw one.
* **Quantiles:** in the **informal sector** the hourly gap is **35.5% at $P_{10}$** and **30.6% at $P_{25}$** (*sticky floor*). In the
  **formal sector** it falls from 11.9% at $P_{10}$ to **0.0% at $P_{30}$** and **0.6% at $P_{50}$**, where the basic wage acts as a
  floor.

![Oaxaca-Blinder decomposition](reports/figures/08_oaxaca_blinder_brecha_genero.png)

![Gap by quantiles](reports/figures/09_brecha_cuantilica_piso_pegajoso_techo_cristal.png)

### 2.7 Inequality and poverty
* **Gini of household per capita income: `0.451`** (INEC's 2025 Poverty table publishes `0.451`); **Palma index `2.43`**: the richest
  10% concentrates **`34.36%`** of income and the poorest 40% **`14.12%`**. The computed income poverty is `21.78%` (official:
  `21.8%`).
* Poverty within the labor force is **`0.95%`** with **adequate employment**, **`26.43%`** in **underemployment**, **`25.79%`** in
  **unemployment**, **`26.64%`** in the **informal sector** and **`38.50%`** in **unpaid employment**.
* **Static counterfactual:** if in each household the informal worker with the largest gap reached the basic wage, poverty would go
  from `21.78%` to `9.79%` (`-11.98 pp`). It is an arithmetic upper bound (see limitations).

![Lorenz curves and poverty by type of employment](reports/figures/10_curva_lorenz_y_pobreza_laboral.png)

---

## 3. Technical decisions

1. **My own variance engine (numpy) instead of a survey library.** That way every step of the Taylor linearization is visible and is
   checked cell by cell against the official table; with `numpy.bincount` the 80 cells are computed in seconds.
2. **Domains without filtering rows.** For subpopulations (women, youth, provinces) a domain indicator is used and every PSU is kept;
   filtering first would change the number of PSUs per stratum and the variance.
3. **Labor variables replicated from the official SPSS syntax** (`00 Indicadores de Mercado Laboral.sps`): activity status, adequate
   employment, underemployment, informal sector. That is what allows matching INEC.
4. **Sentinel codes to missing, not to zero.** `999999` and `-1` in `ingrl` are excluded from income averages; income statistics use
   only positive incomes.
5. **Mincer with WLS and errors clustered by PSU** (`statsmodels`, `cov_type="cluster"`). It does not incorporate the stratification in
   the variance (which is somewhat conservative) and the ratio against the naive error is reported.
6. **Oaxaca-Blinder with pooled (Neumark) coefficients** and a *bootstrap* that resamples whole PSUs (120 replicates, seed 42) for
   intervals that respect the clusters.
7. **Historical series taken from the official table**, not recomputed; the validation with 2024 microdata
   (`python -m empleo_enemdu.validacion_anual --anio 2024`) shows that the same engine reproduces another year.
8. **README and guide generated from templates** (`python -m empleo_enemdu.cifras_readme`), with a test that fails if the text drifts
   from `reports/`.
9. **Processed microdata kept out of Git.** `data/procesados/enemdu_pet_2025.parquet` (about 6 MB, person by person) is ignored; the
   aggregates (`reports/`, the official series and estimators) and a 120-PSU sample (`data/muestra/`) for the tests are stored in Git.
10. **PNG figures at 160 DPI**, with subtitles built from the data.

---

## 4. Limitations

1. **Non-response and income measurement.** `480` employed people who do not report their income are excluded; if non-respondents
   systematically earn more (or less), the means, medians and wage gaps are biased. The `fexp` factor is designed for dwelling
   selection and population calibration, not for non-response to the income question. Also, income is self-reported and high
   incomes tend to be under-reported, which probably underestimates the Gini.
2. **Selection and endogeneity in Mincer.** Only the wages of those who work with a positive income are observed (`n = 138,381`);
   participation is not random (especially for rural women) and schooling correlates with unobserved ability. The coefficients are
   conditional associations, not causal effects.
3. **Small domains.** Some provinces have few observations in the labor force and wide standard errors (see `informalidad_ee_pct` in
   `reports/tablas/indicadores_provincias_2025.csv`); it is better to read their CIs and not just the point estimate.
4. **Cross section.** The annual database does not follow the same people over time; it does not allow studying transitions between
   employment and informality.
5. **A series without 2020 and only one extra year validated.** The official series does not include 2020; only 2024 was recomputed
   with microdata.
6. **The basic-wage counterfactual.** It keeps employment constant (zero elasticity). With `51.5%` informality, raising wages by decree
   without productivity could shift employment into unemployment or self-employment.
7. **Oaxaca CIs with 120 replicates.** Enough for an order of magnitude; the ends of the percentile interval may move in the third
   decimal with another seed.

---

## 5. Architecture and project structure

### Architecture

```mermaid
flowchart LR
    INEC["INEC<br/>ecuadorencifras.gob.ec<br/>4 ZIP packages 2025 + 2024 microdata"] -->|"descarga.py<br/>verified TLS · SHA-256 · retries"| RAW[("data/raw/<br/>not in Git")]
    RAW --> LIM["limpieza.py<br/>sentinels · SPSS syntax"]
    LIM --> PQ[("data/procesados/<br/>person-level parquet<br/>not in Git")]
    PQ --> ENC["encuesta.py<br/>Taylor · stratum · PSU · fexp"]
    ENC --> IND["indicadores.py<br/>80 cells vs. official table"]
    ENC --> ECO["mincer.py · oaxaca.py<br/>desigualdad.py"]
    RAW -->|"official tables"| IND
    IND --> REP["reports/<br/>CSV tables · figures · resultados.json"]
    ECO --> REP
    RAW -->|"2024 microdata"| VAL["validacion_anual.py<br/>2024 vs. official series"]
    VAL --> REP
    REP --> DOC["cifras_readme.py<br/>README and guide from scripts/plantillas/"]
    REP --> APP["app/streamlit_app.py<br/>dashboard"]
    MUE[("data/muestra/<br/>120 PSUs")] -.->|"tests without network"| ENC
```

```text
mercado-laboral-ecuador-enemdu/
├── descargar_datos.py                  # Idempotent download of INEC's 4 official 2025 packages and manifest
├── pyproject.toml / requirements.txt   # Package, pytest and pinned versions
├── data/
│   ├── raw/                            # INEC microdata, tables and syntax (ignored by Git)
│   ├── procesados/                     # Official 2018-2025 series and estimators (the microdata parquet is ignored)
│   └── muestra/                        # 120-PSU sample of INEC's public microdata, for tests without network (see section 1)
├── src/empleo_enemdu/
│   ├── config.py                       # Paths, INEC URLs, DPA, ISIC and ISCO catalogs
│   ├── descarga.py                     # Download with verified TLS, mandatory SHA-256, retries and ZIP extraction
│   ├── limpieza.py                     # Sentinels and replication of INEC's SPSS syntax
│   ├── encuesta.py                     # Taylor linearization, DEFF/DEFT, within-PSU covariance
│   ├── indicadores.py                  # Reconciliation with INEC, provinces, subgroups, industries and income by sector
│   ├── mincer.py / oaxaca.py           # Labor econometrics
│   ├── desigualdad.py                  # Lorenz, Gini, Palma, poverty and counterfactual
│   ├── graficos.py                     # 10 figures with subtitles generated from the data
│   ├── validacion_anual.py             # Recomputes 2024 with microdata and compares it with the official series
│   ├── cifras_readme.py                # Generates README and guide from scripts/plantillas/ and reports/
│   └── pipeline.py                     # Orchestrator (~47 s)
├── notebooks/01..05_*.ipynb            # Executed, with their figures
├── app/streamlit_app.py                # Interactive dashboard
├── reports/                            # resultados.json, validacion_microdatos_2024.json, tablas/*.csv, figures/*.png
├── scripts/plantillas/                 # README and guide templates (used by cifras_readme.py)
├── tests/                              # Tests (Taylor, 80 cells, econometrics, secure download, app, README figures)
└── docs/
    ├── GUIA_PASO_A_PASO.md             # Technical guide and interview questions (generated, Spanish)
    └── fuentes.md                      # URLs, dates, SHA-256 and terms of use
```

---

## 6. Reproduction

```powershell
# 1. Environment (Python 3.14)
py -3.14 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
pip install -e .

# 2. Download INEC's official packages (data/raw/, ~14 MB). Uses verified TLS and aborts if the SHA-256 does not match.
#    If INEC's certificate does not validate on your machine: python descargar_datos.py --certificados certifi
python descargar_datos.py

# 3. Full pipeline: parquet, tables, figures and reports/resultados.json (~47 s)
python -m empleo_enemdu.pipeline --sin-descarga

# 4. Validation with 2024 microdata (downloads ~14 MB more)
python -m empleo_enemdu.validacion_anual --anio 2024

# 5. Regenerate the Spanish README and guide with the current figures
python -m empleo_enemdu.cifras_readme

# 6. Notebooks and tests
jupyter nbconvert --to notebook --execute --inplace notebooks/*.ipynb
pytest -v

# 7. Dashboard
streamlit run app/streamlit_app.py
```
