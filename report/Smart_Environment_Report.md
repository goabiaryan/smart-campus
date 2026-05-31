# Mapping Student Footfall to Energy Efficiency at NOVA IMS Campolide Campus

**Smart Sustainable Cities · Spring 2025/2026**  
Abhilasha Aryan (20230678) · Alexandre Francisco (202221512) · Marius Faur (20251117)  
NOVA IMS · [novacidade.pt](https://novacidade.pt)

---

## Abstract

University campuses consume a large share of operational energy while spaces are often under-occupied. At NOVA IMS Campolide, approximately 40% of operational costs relate to energy, yet there is no real-time link between occupancy and consumption. This report presents a **Smart Environment** initiative that maps **eduroam Wi‑Fi connection counts** to **hourly electricity consumption (kWh)** across ten Dynasys campus meters, using spatial linkage (Haversine / BallTree, 180 m radius), Lisbon weather context, and exploratory and predictive analytics.

An integrated panel of **41,750 meter-hours** (September 2024 – August 2025) reveals clear diurnal and weekly cycles aligning energy with Wi‑Fi activity, but also persistent mismatches: **4.1% of total kWh** occurs during bottom-decile occupancy hours, and **4.2% of meter-hours** show high consumption during low-Wi‑Fi periods relative to each building's **calendar baseline** (rule-based O2 — no ML predictor). We define four strategic objectives (O1–O4) with measurable KPIs, propose a decision-support dashboard for facilities and Campolide parish stakeholders, and outline a phased implementation roadmap. A pooled Gradient Boosting model (R² = −22.4) is retained **for exploratory analysis only**; operational alerts use percentile rules ([`kpi_methodology.md`](../kpi_methodology.md)). The campus acts as a **living lab** whose occupancy–energy methodology can transfer to parish public buildings under GDPR-compliant data-sharing protocols.

**Keywords:** Smart Environment, smart campus, energy efficiency, Wi‑Fi occupancy proxy, Campolide, NOVA IMS

---

## Table of Contents

1. [Dimension Framing and Conceptual Alignment](#1-dimension-framing-and-conceptual-alignment)
2. [Methodology](#2-methodology)
3. [Exploratory Analysis and Findings](#3-exploratory-analysis-and-findings)
4. [Dimension-Specific Objective Development](#4-dimension-specific-objective-development)
5. [Smart Campus–Parish Integration Strategy](#5-smart-campusparish-integration-strategy)
6. [Decision-Support System Design](#6-decision-support-system-design)
7. [Policy and Implementation Roadmap](#7-policy-and-implementation-roadmap)
- [Appendices A–F](#appendices)

### List of Figures

| ID | Title | Section |
|----|-------|---------|
| Figure 1 | Diurnal profile: energy vs occupancy | §3.1 |
| Figure 2 | Weekly cycle by day of week | §3.1 |
| Figure 3 | Correlation heatmap | §3.1 |
| Figure 4 | Energy vs occupancy scatter | §3.1 |
| Figure 5 | Top-5 meter time series | §3.1 |
| Figure 6 | GBR predicted vs measured kWh | §3.1 / App. C |
| Figure 7 | Energy Intensity ranking (O4) | §4 |
| Figure 8 | DSS dashboard mockup | §6 |

### List of Tables

| ID | Title | Section |
|----|-------|---------|
| Table 1 | Dataset summary | §2.2 |
| Table 2 | Strategic objectives and KPIs | §4 |
| Table 3 | Meter summary (baseline) | App. D |
| Table 4 | Phased implementation plan | §7.2 |
| Table 5 | Analytical pipeline overview | §2.1 |

---

## 1. Dimension Framing and Conceptual Alignment

### 1.1 Definition of the Selected Smart City Dimension

We select **Smart Environment** as our sole Smart City dimension. Following **Giffinger et al. (2007)**, smart environments combine natural and built systems through ICT to improve resource efficiency, environmental quality, and urban resilience. **ISO 37122** further specifies indicators for energy, water, waste, and environmental monitoring in community infrastructure.

Core components relevant to NOVA IMS Campolide:

- **Resource efficiency** — reducing electricity waste in under-used buildings.
- **Environmental monitoring** — linking consumption patterns to external conditions (temperature, sunshine).
- **Climate resilience** — identifying peak demand under heat stress.
- **Sustainable operations** — evidence-based HVAC and lighting schedules.

Unlike generic “green campus” statements, Smart Environment here is **operationalised through meter-level kWh and a Wi‑Fi-derived occupancy proxy**, directly measurable from existing campus datasets.

### 1.2 Scale Translation: From City to Campus

A university campus functions as a **micro-city**: buildings resemble districts, meters approximate building loads, Wi‑Fi access points act as distributed activity sensors, and the academic calendar introduces predictable diurnal and seasonal rhythms analogous to urban commuting patterns.

| Urban scale | Campus analogue | Data source |
|-------------|-----------------|-------------|
| District | Building / faculty block | Dynasys meter |
| Pedestrian flow sensor | Wi‑Fi AP user count | eduroam logs |
| Weather station network | Lisbon daily weather | Open-Meteo CSV |
| Municipal energy grid | Campus sub-metering | Active Power readings |

**Key differences** from a full city context:

- **Governance:** Centralised facilities management vs. fragmented municipal departments.
- **Population dynamics:** Strong semester/holiday seasonality; weekday lecture peaks.
- **Infrastructure control:** Campus can pilot interventions faster, but HVAC telemetry is not yet in our dataset.
- **Privacy:** Wi‑Fi logs require GDPR-compliant aggregation; no individual tracking.

### 1.3 Stakeholders and Governance

| Stakeholder | Role | Interest |
|-------------|------|----------|
| Campus facilities team | Operates HVAC, lighting, audits | Reduce waste, target audits |
| Campus management | Strategic sustainability | KPI reporting, cost avoidance |
| IT / network services | Owns Wi‑Fi infrastructure | Data access, privacy compliance |
| Students & faculty | End users | Comfort, indirect cost benefits |
| Junta de Freguesia de Campolide | Parish authority | Grid spillovers, shared sustainability |
| Lisbon municipality | City sustainability planning | Alignment with municipal targets |

**Data ownership:** Dynasys holds energy meter data; IT holds anonymised Wi‑Fi aggregates; weather is external open data. Analytics outputs (KPIs, rankings) can be shared as **aggregated, non-personal indicators**.

### 1.4 Operationalisation in the Campus Context

Concrete campus systems linked to Smart Environment:

- **Electricity sub-meters** (10 meters, hourly kWh) — primary outcome variable.
- **eduroam Wi‑Fi** (22 APs, hourly user counts) — occupancy proxy rolled up to meters.
- **Class schedule** (planned) — expected occupancy for validation.
- **Lisbon weather** — contextual modulator for HVAC load.
- **Environment sensors** (`NOVA_Campus_Datasets/ambiente/`) — optional extension for air quality and thermal comfort.

“Smartness” in Phase 1 = **monitoring + analytics + anomaly flagging + KPI dashboards**. Full closed-loop HVAC automation is a Phase 2+ goal requiring BMS integration.

### 1.5 Dimension-Specific Challenges and Opportunities

**Constraints**

- Wi‑Fi counts ≠ true occupancy (devices left connected, staff devices, visitors).
- Spatial linkage uses 180 m radius; AP–meter assignment is approximate.
- Class schedule not yet integrated — limits “expected vs actual” occupancy comparison.
- No floor area (m²) in current pipeline — Energy Intensity uses kWh/user-hour rather than kWh/m²/occupant-hour.
- Gradient Boosting model shows high variance across meters (see §2.9); per-meter calibration needed.

**Opportunities**

- NOVA IMS as **living lab** with existing IoT-style data streams.
- Centralised governance enables rapid pilot on top-3 high-intensity meters.
- Tech-savvy population supports behavioural campaigns tied to data.
- Methodology transferable to Campolide parish public buildings.

**Risks / trade-offs**

- Over-reliance on Wi‑Fi proxy may mis-rank low-traffic buildings.
- Privacy concerns if aggregation insufficiently anonymised.
- Operational changes (HVAC setbacks) require trade-off with thermal comfort.

### 1.6 Connection to the Campolide Parish

Campus energy demand contributes to **local grid load** in Campolide, particularly during weekday peaks. Wasted HVAC and lighting in empty buildings adds to **urban heat island** effects and unnecessary municipal infrastructure pressure. Conversely, reducing campus baseload and sharing anonymised environmental KPIs supports parish sustainability reporting.

We position campus insights as a **proof-of-concept**: the occupancy–energy model developed here can be applied to parish libraries, community centres, and municipal buildings once a GDPR-compliant data exchange protocol is established (see §5).

---

## 2. Methodology

This section documents the **complete analytical methodology** used to link student footfall (Wi‑Fi proxy) to campus energy consumption, compute strategic KPIs (O1–O4), and produce the figures exported to [`results/`](../results/) and [`report/figures/`](figures/). The pipeline is implemented in [`smart_campus_smart_environment_modelling.ipynb`](../smart_campus_smart_environment_modelling.ipynb) and reproducible via [`scripts/generate_report_assets.py`](../scripts/generate_report_assets.py).

### 2.1 Research Design and Analytical Scope

We adopt a **quantitative, data-driven observational design** aligned with the Smart Environment dimension: existing campus data streams are temporally and spatially integrated into a unified meter-hour panel, explored descriptively, modelled predictively, and translated into operational KPIs.

**Table 5 — Analytical pipeline overview**

| Stage | Purpose | Primary outputs |
|-------|---------|-----------------|
| 1. Ingestion | Load raw Wi‑Fi, energy, weather CSVs | Typed DataFrames |
| 2. Preprocessing | Clean, resample, unit conversion | Hourly Wi‑Fi matrix, hourly kWh, daily weather |
| 3. Spatial linkage | Map APs to meters within 180 m | Binary linkage matrix `G_mat` |
| 4. Panel merge | Inner join on `(hour_start, meter_name)` | Integrated analytical panel |
| 5. EDA | Describe cycles, correlations, heterogeneity | Figures 1–5, heatmaps |
| 6. Predictive modelling | Weather-adjusted kWh baseline | Gradient Boosting predictions, residuals |
| 7. KPI & anomaly layer | Quantify waste, mismatch, intensity | O1–O4 baselines, IsolationForest flags |
| 8. Decision support | Translate metrics to dashboard widgets | Figure 8, alert rules |

**Scope:**

- **Campus-wide analysis (report baselines):** all **10 Dynasys sub-meters** with valid names (excluding `Unknown`), joined to **22 eduroam access points**, yielding **41,750 meter-hours** from **2024-09-13 to 2025-08-25** (see [`report/metrics.json`](metrics.json)).
- **Pilot deep-dive (notebook §3–§9):** two meters — `CAN_PT0002000065178993GD_1` and `IMS_PT0002000065178993GD_2` — with extended visual diagnostics and per-meter model facets.
- **Exclusions:** class schedule (not yet integrated); HVAC/BMS telemetry; individual device identifiers (GDPR).

### 2.2 Data Sources and Inclusion Criteria

**Table 1 — Dataset summary**

| Dataset | Source path | Native resolution | Harmonised resolution | Key variables | Inclusion / exclusion rules |
|---------|-------------|-------------------|----------------------|---------------|------------------------------|
| Wi‑Fi (eduroam) | `Clean/merged_user_counts.csv` | Event / scan → hourly | Hourly, AP-level | `datetime`, `ap_name`, `ssid`, `n_users`, `latitude`, `longitude` | **`ssid == eduroam`** only; APs without coordinates dropped |
| Energy (Dynasys) | `Clean/energia_appended_coordenadas/energy_meter_output_*.csv` | Sub-hourly Active Power | Hourly kWh per meter | `Date`, `Name`, `Value`, `Unit`, `lat`, `lon` | **`Metric Label == Active Power`**; **`Unknown`** meter excluded; kW/MW normalised |
| Weather (Lisbon) | `lisbon_weather_2024_2026.csv` | Daily | Broadcast to each hour of day | Temperature, precipitation, wind, sunshine, UV | Open-Meteo city-level; duplicated hourly via date key |
| Class schedule | *Planned* | Session-level | — | Room, time | Phase 1 gap |
| Environment sensors | `NOVA_Campus_Datasets/ambiente/` | Varies | — | T, AQ, etc. | Optional extension (O5) |

**Ten campus meters included in campus-wide panel:**

`CAN_PT0002000065178993GD_1`, `IMS_PT0002000065178993GD_2`, `Dynasys_Contador_Reitoria`, `Dynasys_Contador_CampusExt`, `Dynasys_Contador_NovaLaw`, `RAS_PT0002000073742144ZF`, `RAS_PT0002000073741983FF`, `RAS_PT0002000073430647VE`, `RAS_PT0002000073430636VB`, `Polidesportivo_PT0002000100107598HD_3`.

### 2.3 Wi‑Fi Preprocessing (Occupancy Proxy)

Function: `load_wifi()` in notebook / `load_wifi()` in report script.

1. Parse `datetime` with **day-first** locale (`dayfirst=True`).
2. Filter rows to **eduroam** SSID (case-insensitive).
3. **Floor timestamps** to hour: `hour_start = dt.floor("h")`.
4. **Aggregate** `n_users` by `(hour_start, ap_name)` using sum (missing → 0).
5. Build **wide matrix** `wifi_wide` with shape *(hours × APs)*.
6. Derive **AP coordinates** as median `(latitude, longitude)` per `ap_name`.
7. Retain only APs present in both usage matrix and coordinate table (**22 APs** in final panel).

The summed linked users at meter level constitute the **occupancy proxy** `wifi_proxy`. This is a utilisation signal, not a headcount: it captures connected devices, includes staff devices, and may miss occupancy without Wi‑Fi.

### 2.4 Energy Preprocessing (Hourly kWh)

Function: `load_energy()` in notebook / report script.

1. Load all `energy_meter_output_*.csv` shards; parse `Date` as datetime.
2. Require non-null `Date`, `lat`, `lon`.
3. Filter **`Metric Label == "Active Power"`**.
4. Filter to target meter name set (10 campus meters or pilot subset).
5. **Unit normalisation:** `kW` → use as-is; `MW` → × 1000.
6. Sort by `(Name, Date)`; compute inter-reading interval Δ*t* (hours):
   - From consecutive timestamps per meter;
   - Default **0.25 h (15 min)** when first reading or zero gap;
   - Minimum clip **5 seconds** (5/3600 h) to avoid division artefacts.
7. **Energy increment:** `kwh_slice = kW × Δt`.
8. **Hourly aggregation:** sum `kwh_slice` by `(hour_start, meter_name)` → `kwh_hour`.
9. Store meter coordinates from first observed `(lat, lon)` per meter.

This trapezoidal integration handles irregular Dynasys sampling without assuming fixed 15-minute cadence everywhere.

### 2.5 Weather Preprocessing

Function: `load_wx()` / `load_weather()`.

1. Parse `date` as `%d/%m/%Y`.
2. Retain daily variables: max/min/mean temperature, precipitation, rain, snowfall, wind speed/gust, sunshine hours, UV index.
3. Engineer **`temperature_spread_c = temperature_max_c − temperature_min_c`**.
4. Deduplicate by day; index by `day`.

**Hourly broadcast** (`stitch_wx`): for each meter-hour row, normalise `hour_start` to calendar date and left-join daily weather with prefix `wx_` (e.g. `wx_temperature_mean_c`). This assumes city-level conditions apply uniformly across campus hours — a known limitation for microclimate effects.

### 2.6 Spatial Linkage (BallTree / Haversine)

Function: `link()` — assigns each access point to nearby meters.

**Parameters:**

| Parameter | Value | Rationale |
|-----------|-------|-----------|
| `RADIUS_M` | **180 m** | Walkable building–AP association on Campolide campus |
| `R_EARTH` | 6,371,000 m | Haversine great-circle distance |
| Metric | Haversine | Appropriate for lat/lon coordinates |
| Structure | `sklearn.neighbors.BallTree` | Efficient radius queries |

**Algorithm:**

1. Convert AP and meter coordinates to radians.
2. Build BallTree on AP positions.
3. For each meter, `query_radius(meter_point, r = RADIUS_M / R_EARTH)`.
4. Set **binary linkage** `G_mat[meter, ap] = 1` for all APs within radius.
5. **Fallback:** if no AP within radius, assign **nearest single AP** (avoids null proxy).

**Meter occupancy proxy:**

\[
\text{wifi\_proxy}_{m,t} = \sum_{a \in APs(m)} \text{n\_users}_{a,t}
\]

where \(APs(m)\) is the set of APs linked to meter \(m\). Implementation: matrix multiply `wifi_wide @ G_mat.T`.

### 2.7 Temporal, Spatial, and Functional Alignment

Following the course **data-integration framework**, three alignment types are applied:

**A) Temporal alignment**

| Stream | Harmonisation rule |
|--------|-------------------|
| Wi‑Fi | Floor to `hour_start` (UTC-naive campus timestamps) |
| Energy | Integrate sub-hourly kW → hourly `kwh_hour` |
| Weather | Daily → broadcast to all hours of that calendar day |
| Calendar features | `hour` (0–23), `dow` (0=Mon), `month`, `is_weekend` (dow ≥ 5) |

**B) Spatial alignment**

- AP coordinates → meter rollup via `G_mat` (§2.6).
- Meters without overlapping Wi‑Fi period drop out of inner join.

**C) Functional alignment**

| Variable | Role in Smart Environment model |
|----------|-----------------------------------|
| `wifi_proxy` | **Occupancy / utilisation** input |
| `kwh_hour` | **Infrastructure load** outcome |
| `wx_*` | **External modulator** (HVAC, lighting context) |
| `hour`, `dow`, `month` | **Calendar structure** (lectures, weekends) |

**Panel construction:**

```text
long_wifi = stack(wifi_at_meter) → columns [hour_start, meter_name, wifi_proxy]
panel     = inner_join(long_wifi, energy, on [hour_start, meter_name])
panel     = stitch_wx(panel, weather)
```

Inner join ensures every analysed hour has **both** energy and occupancy proxy, restricting analysis to the **overlap window** (Sep 2024 – Aug 2025).

### 2.8 Exploratory Analysis Methods

EDA is performed on the integrated panel before modelling:

- **Descriptive statistics** — mean hourly profiles, meter totals, distribution of `kwh_hour`.
- **Rhythm heatmaps** — day-of-week × hour matrices for kWh and Wi‑Fi (campus-wide and per meter).
- **Correlation analysis** — Pearson matrix across `kwh_hour`, `wifi_proxy`, calendar, and `wx_*` features.
- **Scatter / hexbin plots** — bivariate occupancy–energy relationship with meter hue.
- **Time-series inspection** — top consumers, rolling 7-day means, cross-correlation lag plots (−3 to +3 h).
- **Spatial EDA** — AP bubble map, linkage heatmap, campus map with 180 m edges (notebook §7, §10).

Figures are exported to [`results/`](../results/) via [`scripts/export_notebook_figures.py`](../scripts/export_notebook_figures.py) and to [`report/figures/`](figures/) via the report asset script.

### 2.9 Exploratory Modelling (Gradient Boosting Regressor — not used for operational KPIs)

We train a **Gradient Boosting Regressor (GBR)** as an **exploratory** weather–occupancy–energy model. Hold-out performance is **worse than predicting the mean** (R² = **−22.40** campus-wide; **−37.64** on the CAN+IMS pilot in the notebook). Therefore **O2, O3, WARN, and BMS triggers do not use GBR outputs** — they use **rule-based thresholds** defined in §2.10 and documented in [`kpi_methodology.md`](../kpi_methodology.md).

**Campus-wide specification** ([`generate_report_assets.py`](../scripts/generate_report_assets.py)):

| Component | Setting |
|-----------|---------|
| Algorithm | `sklearn.ensemble.GradientBoostingRegressor` |
| `n_estimators` | 400 |
| `max_depth` | 4 |
| `learning_rate` | 0.07 |
| `random_state` | 42 |
| Features | `wifi_proxy`, 11 × `wx_*`, `hour`, `dow`, `month` |
| Preprocessing | `StandardScaler` via `ColumnTransformer` |
| Train/test split | 80/20 random shuffle (`test_size=0.2`) |
| Target | `kwh_hour` |
| **Operational role** | **None** — Figure 6 and residual EDA only |

**Pilot specification** (notebook §8 — CAN & IMS): same hyperparameters with **`OneHotEncoder` on `meter_name`**; hold-out R² = **−37.64**.

**Reported test metrics (campus-wide):** MAE = **30.18 kWh/h**, RMSE = **380.87**, R² = **−22.40** ([`metrics.json`](metrics.json)).

**Why R² is negative:** Ten meters span very different base loads and Energy Intensity (0.002–0.60 kWh/user-hour). A **pooled** model without meter fixed effects cannot generalise across buildings — it is not evidence that occupancy and energy are unrelated (O1 and correlation analysis show they co-move).

**Phase 2 research path:** Per-meter GBR or meter fixed effects — promote to operational use **only if** hold-out R² > 0 on that meter. Until then, GBR remains a **residual-screening curiosity**, not a KPI backbone.

**Predicted consumption (exploratory):** \(\hat{y}_t = f(\text{wifi\_proxy}, \text{wx\_*}, \text{hour}, \text{dow}, \text{month})\). **Residual:** \(e_t = y_t - \hat{y}_t\) — used in notebook plots only.

### 2.10 KPI Definitions and Anomaly Detection

All KPIs are computed on the integrated panel unless noted. Baselines are stored in [`metrics.json`](metrics.json), [`kpi_ei_rank.csv`](kpi_ei_rank.csv), and [`kpi_waste_by_meter.csv`](kpi_waste_by_meter.csv).

#### O1 — Waste fraction (energy in low-occupancy hours)

**Definition:**

\[
O1 = \frac{\sum_{t: \text{wifi\_proxy}_t < P_{10}(\text{wifi\_proxy})} kWh_t}{\sum_t kWh_t}
\]

where \(P_{10}\) is the **10th percentile of Wi‑Fi proxy computed per meter** (campus-wide script) or globally on the pilot panel (notebook §9).

- **Interpretation:** Share of total electricity drawn when campus utilisation proxy is in the bottom decile.
- **Baseline:** **4.06%** (campus-wide).
- **Target:** ≤ **3.0%** (−25% relative reduction).

#### O2 — Occupancy–energy mismatch hours (rule-based)

**Operational definition (O2′)** — no ML predictor:

\[
O2' = \frac{\#\{t : \text{wifi\_proxy}_t < P_{20,m} \;\wedge\; kWh_t > 1.25 \cdot \widetilde{kWh}_{m,dow,hour}\}}{\#\{t\}}
\]

where \(P_{20,m}\) is the **20th percentile of Wi‑Fi proxy within meter** \(m\), and \(\widetilde{kWh}_{m,dow,hour}\) is the **median kWh/h** for that meter at the same **day-of-week and hour** (calendar baseline).

- **Interpretation:** Hours where consumption exceeds **25% above normal for that building at that time**, while occupancy proxy is low.
- **Baseline:** **4.16%** of meter-hours (**1,736 h**); excess kWh above threshold in those hours: **30,550 kWh** ([`metrics.json`](metrics.json)).
- **Target:** sustained **< 5%** with absolute count reduction.

**Legacy definition (retired — Appendix C only):** `wifi < P20 ∧ kWh > GBR_pred` → **7.91%**. This flagged hours where the **broken pooled model under-predicted**, not necessarily occupancy–energy mismatch. See [`kpi_methodology.md`](../kpi_methodology.md).

#### O3 — Anomaly detection (IsolationForest on observable features)

**Operational definition (O3′)** — no GBR residual:

1. Features: `kwh_hour`, `wifi_proxy`, `kwh_hour / (wifi_proxy + 1)`, `hour`, `dow`
2. **`IsolationForest`**, `contamination = 0.08`, `random_state = 42`
3. Flag hour when `predict() == −1`

- **Interpretation:** Multivariate outliers in consumption and occupancy intensity, auditable without a predictive model.
- **Baseline:** **3,340 hours (8.0%)** flagged campus-wide ([`metrics.json`](metrics.json)).
- **Target:** **80%** of true spikes detected within **1 hour** after Phase 2 calibration against facilities ground truth.

**Legacy definition (retired):** IsolationForest on GBR inputs **plus GBR residual**, `contamination="auto"` → **9,539 hours (22.9%)** — excessive false-positive rate inherited from model failure.

#### O4 — Energy Intensity ranking

**Definition:**

\[
EI_m = \text{median}_t \left( \frac{kWh_{m,t}}{\max(\text{wifi\_proxy}_{m,t}, \varepsilon)} \right), \quad \varepsilon = 10^{-9}
\]

Rank meters by descending median EI (kWh per user-hour proxy).

- **Interpretation:** Relative intensity of electricity draw per unit of observed Wi‑Fi activity; proxy for audit priority when m² data unavailable.
- **Top-3 pilot targets:** CAN (**0.60**), Reitoria (**0.42**), RAS_ZF (**0.22**).
- **Limitation:** Not ISO-aligned kWh/m² until floor areas integrated.

#### Supplementary metrics

| Metric | Formula / method |
|--------|------------------|
| kWh per Wi‑Fi user-hour | \(\sum kWh / \sum \text{wifi\_proxy}\) |
| Seasonal share | kWh grouped by meteorological season |
| Monthly O1/O2 trend | Recompute KPIs per calendar month |
| Cross-correlation lag | corr(\(kWh_t\), wifi_proxy\(_{t−k}\)), \(k ∈ [−3, +3]\) |

### 2.11 Software, Reproducibility, and Quality Assurance

| Tool | Version / package | Role |
|------|-------------------|------|
| Python | 3.x | Analysis runtime |
| pandas, numpy | ≥2.0 / ≥1.24 | Data wrangling |
| scikit-learn | ≥1.3 | BallTree, GBR, IsolationForest, preprocessing |
| matplotlib, seaborn | ≥3.7 / ≥0.13 | Visualisation |
| Jupyter | ≥1.0 | Interactive notebook |

**Reproducibility artefacts:**

| Artefact | Path |
|----------|------|
| Main notebook | [`smart_campus_smart_environment_modelling.ipynb`](../smart_campus_smart_environment_modelling.ipynb) |
| Notebook emitter | [`scripts/emit_pdf_notebook.py`](../scripts/emit_pdf_notebook.py) |
| Report metrics & figures | [`scripts/generate_report_assets.py`](../scripts/generate_report_assets.py) |
| Figure export | [`scripts/export_notebook_figures.py`](../scripts/export_notebook_figures.py) |
| Exported diagrams | [`results/`](../results/) (53 PNGs) |
| Report figures | [`report/figures/`](figures/) |

**Execution order:** run notebook from repository root (`Clean/` and weather CSV relative paths); regenerate report assets with `python3 scripts/generate_report_assets.py`.

### 2.12 Methodological Limitations and Mitigations

| Limitation | Impact | Mitigation (roadmap) |
|------------|--------|----------------------|
| Wi‑Fi ≠ true occupancy | Proxy bias, device persistence | Integrate class schedule; validate with spot audits |
| 180 m linkage radius | AP–meter misassignment | Sensitivity analysis; building footprints |
| City-level weather | HVAC load error on hot/cold days | Campus environment sensors (`ambiente/`) |
| Pooled GBR negative R² | Not used for KPIs | Exploratory only; operational O2/O3/WARN are rule-based (§2.10) |
| No HVAC telemetry | O2 cannot isolate HVAC directly | BMS integration Phase 2 |
| No floor area | EI uses kWh/user-h not kWh/m² | Add GIS/building attributes |
| GDPR | Wi‑Fi raw logs sensitive | Aggregate to meter-hour; DPO review; no MACs |

---

## 3. Exploratory Analysis and Findings

### 3.1 Descriptive and Correlational Results

Campus-wide mean profiles show energy and Wi‑Fi peaking during standard lecture hours (roughly 09:00–18:00), with lower activity on weekends. Top meters by total consumption include `CAN_PT0002000065178993GD_1` (470,246 kWh) and `Dynasys_Contador_Reitoria` (235,454 kWh) over the study period.

![Diurnal profile](figures/eda_diurnal_profile.png)  
*Figure 1 — Diurnal profile: mean kWh/h and Wi‑Fi proxy by hour of day.*

![Weekly cycle](figures/eda_weekly_cycle.png)  
*Figure 2 — Weekly cycle: energy and occupancy by day of week.*

**Correlation analysis**

`kwh_hour` correlates positively with `wifi_proxy` in the aggregate sample, with calendar and weather features providing additional explanatory signal. Temperature variables (`wx_temperature_mean_c`, `wx_temperature_spread_c`) co-vary with consumption patterns consistent with HVAC load.

![Correlation heatmap](figures/eda_correlation_heatmap.png)  
*Figure 3 — Correlation heatmap: energy, occupancy, calendar, weather.*

![Scatter kWh vs Wi-Fi](figures/eda_scatter_kwh_wifi.png)  
*Figure 4 — Energy vs Wi‑Fi occupancy proxy (5,000 sampled meter-hours).*

**Trend analysis**

Meter-level time series for the top-5 consumers show persistent baseload with superimposed weekday peaks. Semester vs holiday differentiation is limited by data availability but weekend dips are visible across meters.

![Meter time series](figures/eda_meter_timeseries.png)  
*Figure 5 — Hourly kWh time series for top-5 meters.*

**Anomaly detection (exploratory)**

Visual inspection reveals hours where kWh remains elevated while Wi‑Fi proxy drops — candidate **waste windows**. Formal anomaly flagging follows §2.10 (IsolationForest on **kWh, Wi‑Fi, and calendar features** — no GBR residual).

### 3.2 Dimension-Relevant Insights (Smart Environment)

1. **Waste windows:** 4.06% of total campus kWh occurs during meter-hours in the **bottom 10% of Wi‑Fi occupancy** (O1 baseline). This confirms the brief’s motivation: energy is consumed when spaces appear largely unoccupied.

2. **Occupancy–energy mismatch (O2′):** **4.16%** of meter-hours show `wifi_proxy` below the meter's 20th percentile **and** `kwh_hour` more than **25% above the calendar median** for that day-of-week and hour — rule-based mismatch detection with no ML predictor.

3. **Anomaly layer (O3′):** **8.0%** of meter-hours flagged by IsolationForest on observable features — reviewable alert volume for facilities.

4. **Building heterogeneity (O4):** Energy Intensity (EI = kWh / user-hour) varies substantially. Highest median EI meters: `CAN_PT0002000065178993GD_1` (0.60), `Dynasys_Contador_Reitoria` (0.42), `RAS_PT0002000073742144ZF` (0.22) — priority candidates for facilities audit.

5. **Modelling (exploratory only):** Pooled GBR achieves R² = **−22.40** on hold-out data (§2.9) — **worse than the mean**. It is **not** used for O2, O3, or alerts. Legacy GBR-based KPI values (7.91% / 22.9%) are in Appendix C ([`kpi_methodology.md`](../kpi_methodology.md)).

![GBR scatter](figures/gbr_scatter_test.png)  
*Figure 6 — Exploratory GBR: predicted vs measured kWh (20% hold-out). Negative R² illustrates between-meter variance; not used operationally.*

**Data limitations and proposed improvements**

- Integrate **class schedule CSV** for expected occupancy validation.
- Add **building floor area** for ISO-aligned intensity (kWh/m²).
- Incorporate **HVAC runtime** telemetry for O2 direct measurement.
- Use **campus environment sensors** for microclimate adjustment.
- Train **per-meter models** or include meter fixed effects.

---

## 4. Dimension-Specific Objective Development

### 4.1–4.4 Strategic Objectives, Justification, KPIs, and Impact

**Table 2 — Strategic objectives and KPIs**

| ID | Objective (strong formulation) | KPI | Baseline (this study) | Target |
|----|-------------------------------|-----|----------------------|--------|
| **O1** | Reduce wasted energy in unoccupied spaces by lowering the share of kWh drawn during bottom-decile Wi‑Fi occupancy hours, through occupancy-informed scheduling, within 18 months | Waste fraction = kWh in bottom-10% Wi‑Fi hours / total kWh | **4.06%** | −25% (→ ~3.0%) |
| **O2** | Align energy draw with real occupancy by reducing hours where consumption exceeds the **calendar baseline** (+25%) while Wi‑Fi is below the 20th percentile | Mismatch % = hours(low Wi‑Fi ∧ kWh > 1.25× median\(_{dow,hour}\)) / total hours | **4.16%** | < **5%** sustained; reduce absolute count |
| **O3** | Detect consumption anomalies by flagging meter-hours that are multivariate outliers in kWh, Wi‑Fi, and calendar features | Anomaly hours (IF, 8% contamination) | **3,340 h (8.0%)** | 80% of true spikes within 1 h |
| **O4** | Benchmark buildings for targeted intervention using median Energy Intensity (kWh / user-hour) | EI_rank per meter | Top-3: CAN (0.60), Reitoria (0.42), RAS_ZF (0.22) | Pilot audit on top-3 |

**Weak vs strong objective example (course requirement)**

- *Weak:* “Improve environmental sustainability on campus.”
- *Strong:* “Reduce the share of meter kWh occurring during bottom-decile Wi‑Fi occupancy hours by 25% within 18 months through occupancy-informed HVAC scheduling and after-hours audits on the three highest Energy Intensity buildings.”

### Justification from EDA (§3)

- **O1** — Diurnal plots show energy trailing or exceeding occupancy during off-peak hours; 4.06% waste fraction quantifies the opportunity.
- **O2** — Scatter plot shows high-kWh / low-Wi‑Fi points; **calendar-baseline rule** (§2.10) flags mismatch without relying on GBR.
- **O3** — Meter time series show unexplained spikes; IsolationForest on **observable features** provides scalable first-pass flagging (8% contamination).
- **O4** — EI ranking separates efficient meters (e.g. RAS_VB: 0.0017) from intensive ones (CAN: 0.60).

### Expected impact (§4)

| Objective | Operational | Environmental | Governance | Parish spillover |
|-----------|-------------|---------------|------------|------------------|
| O1 | HVAC setbacks in empty blocks | kWh ↓, CO₂ proxy ↓ | Evidence-based scheduling | Reduced grid peak contribution |
| O2 | Tune BMS when integrated | Less HVAC waste | Cross-team accountability | Replicable method for parish buildings |
| O3 | Faster facilities response | Prevent prolonged waste | Alert-driven workflows | Shared anomaly framework |
| O4 | Prioritise audits | Focus retrofit investments | Transparent benchmarking | Ranking methodology export |

![EI ranking](figures/kpi_ei_ranking.png)  
*Figure 7 — Top-10 meters by median Energy Intensity (O4).*

---

## 5. Smart Campus–Parish Integration Strategy

### 5.1 Campus–Parish Interaction Mapping

**Campus → Parish**

- Weekday electricity peaks (09:00–18:00) add load to the Campolide grid.
- Continuous baseload in under-occupied buildings contributes to unnecessary generation upstream.
- Campus environmental monitoring (when extended with Wavecom sensors) can supplement parish air-quality coverage.

**Parish → Campus**

- Local traffic and events affect campus access and parking-related energy (indirect).
- Municipal heat-island mitigation and green infrastructure benefit campus thermal comfort.
- Parish sustainability targets create policy alignment incentives for campus reporting.

### 5.2 Dimension-Specific Spillover Analysis (Smart Environment)

- **Grid stability:** Campus peak demand aligns with parish residential/commercial peaks; reducing waste eases substation pressure.
- **Urban heat island:** Unnecessary HVAC exhaust and lighting heat affect surrounding neighbourhoods.
- **Water / environment:** Not primary in this study, but shared climate resilience goals link to Lisbon municipal plans.
- **Monitoring reuse:** Aggregated campus KPIs (waste fraction, EI rank) can populate parish sustainability dashboards.

### 5.3 Data Sharing and Monitoring Strategy

1. **Shared dashboard** — Read-only parish view of anonymised KPIs (O1 waste %, campus total kWh trend, alert summary). No raw Wi‑Fi or personal data.
2. **Data exchange protocol** — Monthly CSV/API export of aggregated meter-hour statistics; DPIA and GDPR Article 6 lawful basis documented.
3. **Joint indicators** — Align campus waste fraction with parish municipal building efficiency targets where available.
4. **Periodic reporting** — Quarterly joint review between campus sustainability office and Junta de Freguesia technical staff.

### 5.4 Governance and Institutional Model

| Function | Lead | Support |
|----------|------|---------|
| KPI definition & analytics | Campus sustainability / data team | IT, facilities |
| Operational response | Facilities team | Campus management |
| Parish coordination | Junta de Freguesia environment delegate | NOVA IMS liaison |
| Legal / privacy | Data protection officer | IT legal counsel |

### 5.5 Mutual Value Proposition

**Why Campolide parish cares**

- Lower aggregate grid stress and potential demand-charge benefits.
- Methodology transfer to libraries and community centres.
- Joint sustainability reporting and EU/smart-city programme eligibility.
- Innovation ecosystem visibility (living lab).

**Why campus cares**

- Alignment with municipal sustainability frameworks.
- Funding justification for BMS upgrades and sensor deployment.
- Enhanced reputation as a smart, sustainable campus.

Quantified campus outputs (`waste_frac = 4.06%`, EI rankings) demonstrate that insights are **measurable and shareable** without exposing sensitive data.

---

## 6. Decision-Support System Design

### 6.1 Decision Context

| User | Decisions | Frequency |
|------|-----------|-----------|
| Facilities team | Adjust schedules; investigate anomalies; prioritise audits | Daily / weekly |
| Campus management | Allocate retrofit budget; review KPI trends | Monthly |
| Campolide parish (read-only) | Monitor spillover indicators; compare public-building pilots | Quarterly |

### 6.2 Architecture (Conceptual)

**Input layer:** Energy (hourly kWh), Wi‑Fi proxy, class schedule (future), weather + environment sensors.

**Processing layer:** Temporal/spatial alignment → percentile & calendar baselines → IsolationForest anomaly engine → KPI calculator (O1–O4). GBR run in parallel for **exploratory** residual plots only.

**Output layer:** Live KPI dashboard, building waste heatmap, threshold alerts, monthly PDF report.

### 6.3 KPI Dashboard Design

![DSS mockup](figures/dss_dashboard_mockup.png)  
*Figure 8 — Conceptual DSS prototype (Section 6).*

| Widget | KPI | Visualisation |
|--------|-----|---------------|
| Waste gauge | O1 waste fraction | Single-stat + trend sparkline |
| kWh vs occupancy | O2 alignment | Dual-axis time series (Figure 1 style) |
| Alert feed | O3 anomalies | Scrollable list with severity |
| Building rank table | O4 EI | Sortable bar chart / table |
| Weather overlay | Context | Temperature band on time series |

### 6.4 Alert and Threshold Mechanisms

Operational alerts use **rule-based thresholds** (Tier 1 in [`kpi_methodology.md`](../kpi_methodology.md)) — not GBR predictions.

- **WARN:** `wifi_proxy < P10(meter)` AND `kwh_hour > P80(meter)` — two consecutive hours required for BMS action ([`intervention.md`](../intervention.md))
- **O2:** `wifi_proxy < P20(meter)` AND `kwh_hour > 1.25 × median_kWh(meter, dow, hour)`
- **O3:** IsolationForest flag on (`kwh_hour`, `wifi_proxy`, `kwh_per_wifi`, `hour`, `dow`) with 8% contamination
- **INFO:** Heatwave day — facilities note elevated cooling baselines manually
- **Escalation:** >3 WARN alerts same meter in 24 h → facilities ticket

**Retired (Appendix C):** `kWh > predicted + 2σ` and GBR-residual IsolationForest — unusable with R² = −22.4.

### 6.5 Scenario Component (Phase 2 — calendar baselines)

Phase 1 scenarios use **calendar and percentile baselines**, not GBR forecasts:

- *Exam week:* occupancy −30% → expect lower Wi‑Fi; flag hours where kWh stays above calendar median +25%.
- *Heatwave:* `wx_temperature_max_c > 35°C` → suspend deep HVAC setbacks; INFO alert only.
- *Holiday closure:* compare kWh to **Sunday same-hour median** for administrative buildings.

Per-meter GBR (Phase 2 research) may support what-if scenarios **only if** hold-out R² > 0.

### 6.6 User Interaction and Accessibility

- **Facilities:** Full dashboard + alert configuration.
- **Management:** Summary KPIs + building rankings (no raw AP data).
- **Parish:** Aggregated campus KPIs only; updated daily batch.
- **Access:** SSO for campus; secure read-only token for parish.

---

## 7. Policy and Implementation Roadmap

### 7.1 Policy Recommendations

| Type | Recommendation |
|------|----------------|
| **Operational** | Occupancy-informed HVAC setbacks in buildings ranked top-3 EI; after-hours audit protocol |
| **Technological** | Integrate BMS/HVAC telemetry; automate alert → work-order pipeline |
| **Behavioural** | Campaigns showing waste-fraction KPI to faculty (aggregate, no surveillance framing) |
| **Governance** | Monthly KPI review cadence; institutionalise energy-efficiency targets in facilities SLAs |

### 7.2 Phased Implementation Plan

**Table 4 — Phased action plan**

| Phase | Timeline | Actions |
|-------|----------|---------|
| **Phase 1** | 0–6 months | Integrate energy + Wi‑Fi + schedule datasets; define KPI baselines; dashboard prototype; correlation mapping |
| **Phase 2** | 6–18 months | Pilot HVAC threshold alerts on top-3 EI meters; calibrate anomaly engine; staff training; initiate parish dashboard sharing |
| **Phase 3** | 18+ months | Campus-wide deployment; policy institutionalisation; transfer methodology to Campolide parish buildings; publish impact evaluation |

### 7.3 Governance and Responsibility Allocation

- **Lead:** Campus facilities / sustainability office
- **Support:** IT (data pipeline), external dashboard vendor or internal dev
- **Monitor:** Campus management (KPI review)
- **Fund:** Operational budget; sustainability fund; potential municipal co-funding for parish transfer

### 7.4 Resource Considerations

- **Financial:** Dashboard tooling (low if open-source/Streamlit); BMS integration (moderate–high).
- **Human:** 0.2 FTE data analyst; facilities champion; DPO review (one-off).
- **Technical:** Hourly ETL job; secure storage for aggregated panel; alert notification service.
- **Data governance:** Privacy impact assessment for Wi‑Fi aggregation; retention policy.

### 7.5 Risk and Barrier Assessment

| Risk | Mitigation |
|------|------------|
| GDPR / Wi‑Fi privacy | Aggregate to meter-hour; no MAC addresses; DPO sign-off |
| Data quality / missing schedule | Document gaps; Phase 1 uses Wi‑Fi-only proxy |
| Resistance to HVAC changes | Pilot on 1 building; comfort surveys |
| Model inaccuracy (negative R²) | **GBR not used for KPIs**; O2/O3/WARN are rule-based; per-meter models in Phase 2 research only |
| Institutional fragmentation | Formal MOU between IT, facilities, sustainability |

### 7.6 Impact Assessment Framework

| Dimension | Metric | Success criterion (18 months) |
|-----------|--------|-------------------------------|
| Environmental | Total campus kWh; waste fraction (O1) | O1 −25% relative reduction |
| Economic | Estimated cost avoidance (€/kWh × kWh saved) | Positive ROI vs pilot cost |
| Operational | Alert response time (O3) | 80% spikes investigated <24 h |
| Governance | KPI review meetings held | ≥10 per year |
| Parish | Shared dashboard live; pilot on ≥1 parish building | Phase 3 milestone |

---

## Appendices

### Appendix A — Data Dictionary and Cleaning Steps

Full preprocessing logic is documented in **§2.3–§2.5** and implemented in notebook functions: `load_wifi`, `load_energy`, `load_wx`, `link`, `stitch_wx` ([`smart_campus_smart_environment_modelling.ipynb`](../smart_campus_smart_environment_modelling.ipynb)).

Key parameters: `RADIUS_M = 180 m`, `EPS = 1e-9` (EI division guard), eduroam SSID filter, Active Power only, `Unknown` meter excluded.

### Appendix B — Full EDA Figures

Report figures: [`report/figures/`](figures/) (`eda_diurnal_profile.png`, `eda_weekly_cycle.png`, `eda_correlation_heatmap.png`, `eda_scatter_kwh_wifi.png`, `eda_meter_timeseries.png`).

Extended notebook figures (53 diagrams): [`results/`](../results/) — export via `python3 scripts/export_notebook_figures.py`.

### Appendix C — Model Specification (exploratory) and Legacy KPIs

See **§2.9–§2.10** for complete methodology. Companion: [`kpi_methodology.md`](../kpi_methodology.md).

**GBR (exploratory — not used for operational KPIs):**

- **Algorithm:** GradientBoostingRegressor (`n_estimators=400` campus / `360` pilot, `max_depth=4`, `learning_rate=0.07`)
- **Features:** `wifi_proxy`, 11 weather (`wx_*`), `hour`, `dow`, `month` (+ `meter_name` one-hot in pilot)
- **Test metrics (campus-wide):** MAE = 30.18 kWh/h · RMSE = 380.87 · **R² = −22.40** (pilot CAN+IMS: **−37.64**)
- **Role:** Figure 6 and notebook EDA only

**Operational KPIs (rule-based):**

| KPI | Rule | Baseline |
|-----|------|----------|
| O2′ | `wifi < P20 ∧ kWh > 1.25 × median(dow,hour)` | **4.16%** (1,736 h) |
| O3′ | IsolationForest 8% on kWh, Wi‑Fi, calendar | **8.0%** (3,340 h) |
| WARN′ | `wifi < P10 ∧ kWh > P80` | **273 h** |

**Legacy KPIs (retired — reported for audit trail):**

| KPI | Rule | Baseline |
|-----|------|----------|
| O2_legacy | `wifi < P20 ∧ kWh > GBR_pred` | 7.91% |
| O3_legacy | IsolationForest `auto` on GBR features + residual | 22.9% (9,539 h) |
| WARN_legacy | `wifi < P10 ∧ kWh > pred + 2σ` | ~0 h |

### Appendix D — KPI Baseline Tables

Meter summary exported to [`report/meter_summary.csv`](meter_summary.csv) and [`report/kpi_ei_rank.csv`](kpi_ei_rank.csv).

Top-3 Energy Intensity (pilot targets): CAN (0.60), Reitoria (0.42), RAS_ZF (0.22).

### Appendix E — DSS Wireframes

See [`report/figures/dss_dashboard_mockup.png`](figures/dss_dashboard_mockup.png).

### Appendix F — References

- Giffinger, R. et al. (2007). Smart cities: Ranking of European medium-sized cities.
- ISO 37122:2019. Sustainable cities and communities — Indicators for smart cities.
- EU Smart City model / Digital Economy and Society Index frameworks.
- OECD (2020). Smart City Data Governance.
- Castelnovo, W. et al. (2016). Smart Cities Governance.
- GDPR (EU 2016/679) — aggregation and lawful basis for Wi‑Fi analytics.
- Course resources: Regional Action Plan for Lisbon Metropolitan Area; UN-Habitat people-centred smart cities; novacidade.pt project support document (2025/2026).

---

*Report generated from analysis pipeline [`scripts/generate_report_assets.py`](../scripts/generate_report_assets.py) and notebook [`smart_campus_smart_environment_modelling.ipynb`](../smart_campus_smart_environment_modelling.ipynb). Metrics snapshot: [`report/metrics.json`](metrics.json).*
