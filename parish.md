# Parish Data Ownership and Access — Campolide Integration

**Smart Environment · NOVA IMS Campolide · Companion to [`main.pdf`](main.pdf) §1.4, §1.6, §5, and §7**  
Answers the professor's questions directly: **what data exists at parish level, who owns it, how to access it, who operates the grid, what a legal data-sharing agreement looks like under Portuguese law, who owns each roadmap action (with deadline and authority), and how robust the campus Wi‑Fi occupancy proxy is before parish transfer.**

---

## 1. Executive answer (one paragraph)

The **Junta de Freguesia de Campolide (JFC)** does **not** operate a campus-style sub-metering network. It holds **standard E-REDES electricity CPEs** (one or more per parish-owned building), **monthly billing data** from its **commercializer** (e.g. EDP Comercial, SU Eletricidade), and **operational datasets** (hygiene routes, events, social services). **Parish-wide electricity totals** exist as **open E-REDES statistics** aggregated by freguesia (DICOFRE **110610**), covering **all** consumers in Campolide — campus, hospitals, housing, and commerce — not JFC buildings alone. The **distribution operator** for Campolide is **E-REDES — Distribuição de Eletricidade, S.A.** (legal successor to **EDP Distribuição**, rebranded January 2021); this is separate from **EDP Comercial**, which is only the energy retailer. Legally, campus-to-parish sharing of **aggregated, non-personal KPIs** should be formalised in a **Protocolo de Cooperação** between NOVA IMS and JFC, compliant with **RGPD** and **Lei n.º 58/2019, art. 23.º** (transmission between public entities), with optional **contrato interadministrativo** coordination involving **Câmara Municipal de Lisboa (CML)** where municipal schools or Lisboa E-Nova datasets are involved.

---

## 2. Institutional map — who owns what

```mermaid
flowchart TB
    subgraph grid [Electricity chain — Campolide]
        ER[E-REDES Distribuição S.A.<br/>ORD · ex-EDP Distribuição]
        COM[Comercializador<br/>EDP Comercial / outros]
        CPE[CPE — ponto de entrega<br/>contador E-REDES]
    end

    subgraph owners [Data controllers by asset]
        NOVA[NOVA IMS<br/>Campus buildings · Dynasys meters]
        JFC[Junta de Freguesia Campolide<br/>NIF 506 810 496]
        CML[Câmara Municipal de Lisboa<br/>Escolas · equipamentos estruturantes]
        PRIV[Privados / IPSS / condomínios<br/>Restantes edifícios]
    end

    subgraph open [Open / aggregate data]
        ODS[E-REDES Open Data<br/>consumo por freguesia DICOFRE 110610]
        SUB[Diagrama carga subestação<br/>por freguesia]
    end

    ER --> CPE
    COM --> CPE
    CPE --> NOVA
    CPE --> JFC
    CPE --> CML
    CPE --> PRIV
    ER --> ODS
    ER --> SUB
```

| Entity | Role | Energy data it holds | Smart / occupancy data |
|--------|------|----------------------|-------------------------|
| **NOVA IMS** | Campus operator | Hourly kWh — 10 Dynasys sub-meters; Wi‑Fi eduroam aggregates | `wifi_proxy`, weather panel (this study) |
| **JFC** | Parish authority (autarquia, Lei 75/2013) | **Monthly kWh + € per CPE** on parish buildings; no public hourly API | None systematic; event attendance for cultural bookings |
| **CML** | Municipality | CPEs on **municipal schools** and structural assets in Campolide; SCE Portal monitoring (DL 101-D/2020) | Lisboa E-Nova / Lisboa Clara programmes |
| **E-REDES** | **ORD** — owns/controlls distribution meters | Parish-aggregated consumption (open data); CPE-level readings to contract holder only | Substation load by freguesia |
| **Comercializador** | Retailer — billing | Invoices, tariff, contracted power | — |

**Contact (JFC):** Rua de Campolide 24B, 1070-036 Lisboa · geral@jf-campolide.pt · 213 884 607 · [jf-campolide.pt](https://www.jf-campolide.pt)

---

## 3. Does JFC have energy meters in its public buildings?

**Yes — but as standard utility CPEs, not as a research-grade sub-metering system like the campus.**

JFC owns and operates parish **equipamentos** ([jf-campolide.pt/equipamentos](https://www.jf-campolide.pt/equipamentos/)). Each building with a permanent supply has at least one **Código de Ponto de Entrega (CPE)** registered to the parish NIF **506 810 496**, with:

- **Physical meter** installed and read by **E-REDES** (ORD);
- **Supply contract** with a **comercializador** (retailer);
- **Billing** typically **monthly**, held by JFC finance / facilities.

### Parish-owned buildings with electricity CPEs (indicative)

| Building | Address (indicative) | Likely load profile | Notes |
|----------|---------------------|---------------------|-------|
| Sede + Posto de Saúde JFC | Rua de Campolide 24A–24B | Offices + clinics | Shared block |
| Auditório Adácio Pestana | Rua de Campolide 26A | Events / HVAC peaks | Evening/weekend use |
| Pavilhão Polidesportivo | Rua Cardeal Saraiva | Sports hall HVAC + lighting | Hourly rental (€35/h weekday) |
| Balneário Público Serafina | Rua Miguel Ângelo de Blasco | Water heating | Social tariff |
| Postos de Higiene Urbana | Rua Marquês de Fronteira 155; Rua M. Â. Blasco 43 | Workshop + charging | Operational |
| Dog Park | Calçada dos Mestres | Minimal | Lighting only |

**What JFC does *not* typically hold:** hourly kWh time series, BACnet/BMS telemetry, or Wi‑Fi occupancy proxies. Access path = **CPE list + monthly invoices + optional E-REDES Balcão Digital** (for CPE holders).

### Buildings in Campolide that are *not* JFC meters

| Asset | Owner | Relevance to pilot |
|-------|-------|-------------------|
| Escolas do Agrupamento Marquesa de Alorna | **CML** | Large public-building energy; separate data controller |
| NOVA IMS campus | **NOVA** | Already in study panel |
| Hospital / private commerce | Private / Estado | Included in **freguesia aggregate** only |

Schools are **CML**, not JFC — any parish transfer pilot on "public buildings" must clarify **which autarquia holds the CPE** before requesting data.

---

## 4. Distribution operator — E-REDES, not "EDP" generically

| Question | Answer |
|----------|--------|
| **Who operates the grid in Campolide?** | **E-REDES — Distribuição de Eletricidade, S.A.** (ORD for mainland Portugal) |
| **Is it EDP Distribuição?** | **Historically yes; legally renamed** to E-REDES on **29 January 2021**. Same entity, new brand ([e-redes.pt](https://www.e-redes.pt/en/about-us)) |
| **What does E-REDES do?** | Owns/operates LV/MV network, meters, readings, outages, new connections ([ERSE framework](https://www.erse.pt/en/activities/market-regulation/tariffs-and-prices-electricity/)) |
| **What does EDP Comercial do?** | **Retailer only** — sells kWh under contract; does **not** operate street-level network |
| **How campus / parish get readings** | E-REDES reads meter → data to comercializador → invoice to CPE holder; holder may also use **E-REDES Balcão Digital** |

**Campolide substation / load data:** E-REDES publishes **open datasets** with freguesia field, e.g. *Diagrama de Carga de Subestação* ([opendatasoft](https://e-redes.opendatasoft.com/explore/dataset/diagrama_carga_subestacao_11_a_12/)).

---

## 5. What parish-level energy data actually exists (three tiers)

### Tier A — Open, parish aggregate (already in course datasets)

**Source:** E-REDES consumption statistics by freguesia — file `NOVA_Campus_Datasets/lab3-data/Data/E-Redes Consumo.csv`

| Field | Campolide example |
|-------|-------------------|
| Freguesia | **CAMPOLIDE** |
| DICOFRE | **110610** |
| Tension level | Low Tension + Very High/High/Medium (reported separately) |
| Granularity | **Monthly** active energy (kWh) |
| Scope | **All electricity consumed geographically in Campolide** — includes NOVA campus, residents, shops, CML schools, etc. |

**2023 parish total (LT + HT, all records):** **≈ 72.6 GWh/year** (~6.0 GWh/month average).  
**Campus study panel (10 NOVA meters):** **≈ 1.22 GWh** over 347 days — roughly **~4–5%** of parish monthly aggregate, order-of-magnitude consistent with a university block within a mixed-use freguesia.

**Access:** Download from E-REDES open-data portal or reuse lab CSV — **no protocol required** (open data). **Limitation:** not building-level; not JFC-only.

### Tier B — JFC parish-building data (contractual, internal)

| Data | Owner | Granularity | How to access |
|------|-------|-------------|---------------|
| kWh + € per CPE | **JFC** (as contract holder) | Monthly invoice | Request via **Protocolo** (§6) to Direção Financeira / facilities |
| CPE list, contracted power | **JFC** | Static registry | Same |
| Half-hourly curves (if smart meter) | E-REDES → JFC via portal | Hourly/sub-hourly | JFC login to E-REDES Digital; shared under protocol |

**Expected volume:** parish buildings likely **< 500 MWh/year** combined (estimate from typical public-equipment loads) — **orders of magnitude below** Tier A freguesia total.

### Tier C — Campus + Wi‑Fi panel (NOVA IMS)

| Data | Owner | Access |
|------|-------|--------|
| Hourly Dynasys kWh (10 meters) | **NOVA IMS** | Already in study — [`report/metrics.json`](report/metrics.json) |
| Wi‑Fi `wifi_proxy` (aggregated) | **NOVA IT** | Internal ETL; share **meter-hour aggregates only** to parish |
| KPI outputs (O1–O4) | **NOVA** (derived) | Lowest risk — recommended Phase 1 share |

### Other parish-relevant data (non-energy)

| Dataset | Owner | Use |
|---------|-------|-----|
| Quality of Life survey | Course lab / JFC territory | [`QualityOfLife_grouped.csv`](NOVA_Campus_Datasets/lab4-qol-data/Data/QualityOfLife_grouped.csv) — Campolide row |
| Freguesia boundary | INE/CML | [`Freguesias.geojson`](NOVA_Campus_Datasets/Freguesias.geojson) |
| Higiene / events | JFC operational | Qualitative spillover context |

---

## 6. Legal framework — data-sharing under Portuguese law

### 6.1 Applicable law (concrete citations)

| Instrument | Relevance |
|------------|-----------|
| **RGPD** (Reg. UE 2016/679) | All processing; **Art. 6(1)(e)** — public interest for environmental/energy efficiency KPIs |
| **Lei n.º 58/2019, de 8 agosto** | Portuguese GDPR law; **Art. 23.º** — **protocol required** for transmission between public entities for **different purposes** than original collection |
| **Lei n.º 59/2019** | Processing in employment/public security context (minimal here) |
| **Lei n.º 75/2013, de 12 setembro** | Local authority organisation; **Art. 15.º-A** — cooperation with other entities |
| **Lei n.º 50/2018, de 16 agosto** | CML–freguesia competence split via **contrato interadministrativo** |
| **Lei n.º 170/2012, de 3 agosto** | Interoperability; **iAP** platform for public-sector document exchange ([AMA](https://www.ama.gov.pt)) |
| **DL n.º 101-D/2020** | SCE — public buildings must monitor/report energy via **Portal SCE** (CML schools path) |

**Key provision for this project — Lei 58/2019, art. 23.º:**

> *A transmissão de dados pessoais entre entidades públicas para finalidades diferentes das determinadas pela recolha tem natureza excecional, deve ser devidamente fundamentada […] e **deve ser objeto de protocolo** que estabeleça as responsabilidades de cada entidade interveniente, quer no ato de transmissão, quer em outros tratamentos a efetuar.*

For **non-personal aggregated KPIs** (O1 waste %, total kWh trends), RGPD personal-data rules are secondary — but a **protocol remains best practice** for public-sector data governance and CNPD expectations.

### 6.2 Recommended instrument: Protocolo de Cooperação NOVA IMS ↔ JFC

**Type:** *Protocolo de cooperação* (not a commercial contract) under public-interest collaboration — mirror structures used by Portuguese universities ([ex. U.Porto protocol norms](https://sigarra.up.pt/up/pt/legislacao_geral.legislacao_ver_ficheiro?pct_codigo=2&pct_gdoc_id=714488)).

**Parties:**

1. **Universidade Nova de Lisboa — NOVA IMS** (campus data controller for campus KPIs)
2. **Junta de Freguesia de Campolide** (controller for parish-building CPE data)
3. *(Optional third party)* **Câmara Municipal de Lisboa** / **Lisboa E-Nova** — if school buildings or municipal SCE data included

**Lawful basis (Annex I of protocol):**

- Processing: **Art. 6(1)(e) RGPD** — task in the public interest (energy efficiency, local sustainability);
- No personal data in Phase 1 exchange; Wi‑Fi stays aggregated at **meter-hour** on campus side only;
- If any personal data later: **Art. 23.º Lei 58/2019** protocol + DPIA.

### 6.3 Protocol outline (clauses to include)

| Clause | Content |
|--------|---------|
| **1. Object** | Joint Smart Environment monitoring; share **aggregated** energy-efficiency KPIs; evaluate transfer of occupancy–energy methodology to **one JFC pilot building** (e.g. Pavilhão Polidesportivo) in Phase 3 |
| **2. Definitions** | CPE, KPI, O1–O4, `wifi_proxy`, "Aggregated Data" (= no MAC addresses, no individual Wi‑Fi records) |
| **3. Data categories exchanged** | **NOVA → JFC:** monthly campus total kWh, O1 waste %, EI rank table, alert counts. **JFC → NOVA:** monthly kWh per parish CPE (list in Annex II), optional occupancy hours for pavilhão bookings |
| **4. Responsibilities** | NOVA = controller for campus-derived KPIs; JFC = controller for parish CPE data; each names contact + **Encarregado de Proteção de Dados** (both mandatory public entities — Lei 58/2019, art. 12.º) |
| **5. Access method** | Phase 1: **monthly CSV** to secure SFTP or encrypted email; Phase 2: read-only dashboard token; no iAP required for non-personal aggregates |
| **6. Security** | TLS 1.2+; retention max **24 months** operational / **5 years** audit log; breach notification **72 h** |
| **7. Publication** | JFC may publish **campus aggregate KPIs** in annual environment report; no building-level detail without NOVA written approval |
| **8. Duration** | 3 years, renewable; aligned with main report Phase 3 (18+ months) |
| **9. Termination** | 90-day notice; data return/delete |
| **10. CNPD** | Optional prior consultation if scope expands to personal data |
| **Annex II** | Table of JFC CPEs (to be completed by JFC finance — **action item for MoU signing**) |

### 6.4 Access workflow (practical)

```mermaid
sequenceDiagram
    participant NOVA as NOVA IMS<br/>(Dynasys + Wi‑Fi ETL)
    participant DPO as DPOs NOVA + JFC
    participant JFC as Junta Campolide<br/>(CPE invoices)
    participant ER as E-REDES Open Data
    participant DASH as Shared dashboard

    Note over NOVA,JFC: Month M — after KPI close
    NOVA->>DPO: Internal sign-off aggregated KPIs
    NOVA->>JFC: CSV/API O1 O2 kWh trend (no personal data)
    JFC->>JFC: Extract monthly CPE kWh from comercializador bills
    JFC->>DASH: Upload parish-building totals
    ER->>DASH: Public freguesia aggregate (Tier A) — no protocol
    NOVA->>DASH: Campus KPI feed under Protocolo
    Note over DASH: JFC compares parish CPE vs campus methodology
```

---

## 7. What to request from each entity (action checklist)

| Step | Entity | Request | Expected deliverable |
|------|--------|---------|----------------------|
| 1 | **JFC** (geral@jf-campolide.pt) | List of **CPE codes** on parish buildings + annual kWh 2024 | Annex II to protocol |
| 2 | **JFC** | Sign **Protocolo de Cooperação** (§6.3) | Signed PDF + deliberação assembleia if required |
| 3 | **NOVA IMS** | DPO sign-off on aggregated KPI export | Internal compliance memo |
| 4 | **E-REDES** | None for Tier A — use [open data](https://e-redes.opendatasoft.com/) | Campolide DICOFRE 110610 series |
| 5 | **CML** / Lisboa E-Nova | Only if extending to **Escola Marquesa de Alorna** | Separate MoU or tri-party protocol |
| 6 | **Comercializador** | JFC requests **hourly load curve** if smart meter installed | Optional Phase 2 |

---

## 8. How this connects to the main report

| Main report gap (§5) | This document resolves |
|--------------------|----------------------|
| "Shared dashboard" proposed but vague | Tier A/B/C data map + access paths |
| JFC stakeholder listed | **NIF 506 810 496**, owned equipamentos, contact |
| GDPR mentioned | **Lei 58/2019 art. 23.º** protocol template |
| Parish spillover | Freguesia aggregate **72.6 GWh/yr** vs campus **~1.3 GWh/yr** — scale context |
| Phase 3 parish building pilot | Candidate: **Pavilhão Polidesportivo** (JFC CPE, high community use) |
| Table 14 governance — strategic roles only | **§9** — named owner, deadline, and authority **per concrete action** |
| §1.4 Wi‑Fi limitations listed but not quantified | **§10** — device-bias stress test on P10/O1 and intervention triggers |
| §5 parish value vague / "transferable" only | **[`casestudy.md`](casestudy.md)** — Pavilhão Polidesportivo O1 ≈ 4%, **~950 kWh/yr** savings, €/tCO₂ |

---

## 9. Responsible actors per roadmap action

The main report's governance table (§5.4 / Table 14) assigns **strategic functions** — KPI analytics, facilities response, parish coordination, legal — but the phased plan (§7.2 / Table 17) lists **bundled actions** without a named owner, deadline, or decision instrument for each step. Table 14 does not map to individual roadmap tasks.

This section closes that gap. Each row is one **concrete deliverable** derived from Table 17, with a **specific role** (not a generic "campus team"), a **deadline** aligned to the phase timeline (T₀ = project kick-off, assumed **September 2026**), and the **authority** under which the action is taken in a Portuguese public-university / autarquia context.

### 9.1 How strategic roles map to actions

| Table 14 function | Named role (NOVA IMS / JFC) | Roadmap actions owned (§9.2) |
|-------------------|----------------------------|------------------------------|
| KPI definition & analytics | **Coord. Sustentabilidade NOVA IMS** + **Analista de dados (0,2 ETC)** | 1.3, 1.4, 2.3, 3.5 |
| Operational response | **Chefe de Divisão de Infraestruturas / Facilities** | 2.1, 2.2, 2.4, 3.2 |
| Parish coordination | **Vogal do Ambiente, JFC** + **Ponto focal NOVA IMS** | 1.7, 2.5, 2.6, 3.4 |
| Legal / privacy | **EPD NOVA IMS** + **EPD JFC** | 1.5, 2.5 |

### 9.2 Action register — owner, deadline, authority

**Phase 1 — 0–6 months (T₀ → T₀+6 mo)**

| ID | Concrete action | Owner (does the work) | Support | Deadline | Authority / instrument |
|----|-----------------|----------------------|---------|----------|------------------------|
| 1.1 | Productionise hourly ETL: Dynasys kWh + eduroam Wi‑Fi → panel DB | **Eng. responsável DSI NOVA IMS** | Coord. Sustentabilidade | T₀+8 w | **Despacho** Dir. Serviços Informáticos |
| 1.2 | Integrate Lisbon weather feed; validate 41,750 meter-hour panel | **Analista de dados (0,2 ETC)** | DSI | T₀+10 w | Despacho Coord. Sustentabilidade |
| 1.3 | Sign off KPI baselines (O1–O4) from [`metrics.json`](report/metrics.json) | **Coord. Sustentabilidade NOVA IMS** | Chefe Facilities | T₀+12 w | **Acta** reunião mensal KPI (≥1.ª reunião) |
| 1.4 | Deploy dashboard prototype (Streamlit / Grafana) — campus view | **Analista de dados** | DSI | T₀+16 w | Despacho Coord. Sustentabilidade |
| 1.5 | Complete DPIA on Wi‑Fi aggregation; DPO sign-off | **EPD NOVA IMS** | DSI, jurídico | T₀+12 w | **Parecer EPD** (Art. 35.º RGPD) |
| 1.6 | Document class-schedule data gap; request timetable API from Secretariado | **Ponto focal NOVA IMS** | DSI | T₀+20 w | Email + **deliberação** Conselho Pedagógico (if API needed) |
| 1.7 | Request JFC CPE inventory (Annex II) | **Ponto focal NOVA IMS** | Vogal Ambiente JFC | T₀+8 w | Ofício to **JFC Dir. Financeira** |
| 1.8 | Ingest E-REDES Tier A open data (DICOFRE 110610) into dashboard | **Analista de dados** | — | T₀+6 w | None — open data |

**Phase 2 — 6–18 months (T₀+6 → T₀+18 mo)**

| ID | Concrete action | Owner | Support | Deadline | Authority / instrument |
|----|-----------------|-------|---------|----------|------------------------|
| 2.1 | BACnet/IP gateway commissioning — Reitoria pilot (`Dynasys_Contador_Reitoria`) | **Chefe Div. Infraestruturas** | Fornecedor BMS, DSI | T₀+10 mo | **Despacho** Dir. Infraestruturas + nota encomenda |
| 2.2 | Pilot HVAC threshold alerts — top-3 EI meters (CAN, Reitoria, RAS_ZF) | **Técnico HVAC sénior (Facilities)** | Analista dados | T₀+12 mo | Despacho Chefe Facilities |
| 2.3 | Calibrate anomaly engine (IsolationForest + per-meter σ); tune WARN/O2 rules | **Analista de dados** | Chefe Facilities | T₀+14 mo | Acta reunião KPI |
| 2.4 | Facilities staff training — dashboard, alert response, override UI | **Chefe Div. Infraestruturas** | Coord. Sustentabilidade | T₀+15 mo | **Formação** registada RH |
| 2.5 | Sign **Protocolo de Cooperação NOVA IMS ↔ JFC** (§6.3) | **Director NOVA IMS** + **Presidente JFC** | EPD NOVA + EPD JFC | T₀+12 mo | **Protocolo** + **deliberação assembleia JFC** (Art. 23.º Lei 58/2019) |
| 2.6 | Issue parish read-only dashboard token; first monthly KPI CSV exchange | **Eng. DSI** + **Vogal Ambiente JFC** | Analista dados | T₀+14 mo | Protocolo §6.3 cl. 5 |
| 2.7 | Closed-loop HVAC setback pilot — Reitoria (see [`intervention.md`](intervention.md)) | **Técnico HVAC sénior** | Analista dados, DSI | T₀+16 mo | Despacho Dir. Infraestruturas |

**Phase 3 — 18+ months (T₀+18 → T₀+30 mo)**

| ID | Concrete action | Owner | Support | Deadline | Authority / instrument |
|----|-----------------|-------|---------|----------|------------------------|
| 3.1 | Campus-wide DSS rollout (all 10 meters) | **Eng. DSI** | Analista dados | T₀+22 mo | Despacho Dir. Serviços Informáticos |
| 3.2 | Institutionalise energy KPIs in Facilities SLA / contrato de gestão | **Dir. Infraestruturas NOVA** | Coord. Sustentabilidade | T₀+24 mo | **Deliberação** Conselho de Gestão NOVA |
| 3.3 | CML tri-party protocol if **Escola Marquesa de Alorna** included | **Director NOVA IMS** + **CML Lisboa E-Nova** | JFC | T₀+24 mo | Contrato interadministrativo (Lei 50/2018) |
| 3.4 | JFC parish-building pilot — **Pavilhão Polidesportivo** (monthly CPE + booking hours) | **Vogal Ambiente JFC** + **Chefe Facilities JFC** | NOVA analista | T₀+26 mo | Aditamento protocolo §6.3 |
| 3.5 | Publish impact evaluation (O1 delta, € savings, tCO₂) | **Coord. Sustentabilidade** | Analista dados | T₀+30 mo | Relatório público + acta KPI |

### 9.3 RACI snapshot (parish-critical path)

```mermaid
flowchart LR
    subgraph phase1 [Phase 1]
        A1[1.7 CPE inventory]
        A2[1.5 DPIA]
    end
    subgraph phase2 [Phase 2]
        B1[2.5 Protocolo sign]
        B2[2.6 Dashboard share]
    end
    subgraph phase3 [Phase 3]
        C1[3.4 Pavilhão pilot]
    end

    NOVA[NOVA IMS<br/>Dir. + Coord. + DSI]
    JFC[JFC<br/>Presidente + Vogal + Finanças]
    DPO[EPDs both entities]

    NOVA --> A1
    JFC --> A1
    DPO --> A2
    NOVA --> B1
    JFC --> B1
    DPO --> B1
    B1 --> B2
    B2 --> C1
```

**Critical path for parish integration:** 1.7 (CPE list) → 1.5 (DPO) → 2.5 (protocol) → 2.6 (first exchange) → 3.4 (building pilot). Slippage on **2.5** blocks all Tier B JFC data and the Phase 3 Pavilhão pilot.

---

## 10. Wi‑Fi proxy stress test — error bounds and intervention sensitivity

§1.4 of the main report lists Wi‑Fi limitations qualitatively but does not answer: **how wrong could the proxy be, and does that materially change the intervention?** This section stress-tests the proxy against published multi-device rates and two bias models, using **Reitoria** (`Dynasys_Contador_Reitoria`) as the Phase 2 pilot meter and campus-wide O1 as the strategic KPI.

### 10.1 What the proxy actually measures

`wifi_proxy` = sum of **concurrent eduroam associations** on APs linked to a meter (180 m BallTree radius). It is **not** headcount. Known error sources:

| Bias type | Mechanism | Direction vs true occupancy |
|-----------|-----------|----------------------------|
| Multi-device | Laptop + phone + tablet per person | **Overcount** occupancy |
| Staff / IoT baseline | Permanent connections (desktops, printers, sensors) | **Overcount** at all hours |
| Device persistence | Laptop stays connected after person leaves | **Overcount** during waste windows |
| Wi‑Fi blind spots | Occupants without eduroam | **Undercount** (rare in campus core) |

### 10.2 Citable devices-per-person range

| Source | Population | Devices per person | Notes |
|--------|------------|-------------------|-------|
| Gartner / industry survey (2025) | Higher-ed students | **2.3** | 91% connect in week 1 ([MyWiFi Networks summary](https://www.mywifinetworks.com/blog/university-campus-wifi-analytics)) |
| Boldyn / EDUCAUSE (2025) | Residential students | **3.5** | Includes consoles, wearables ([Key2Optics campus bandwidth](https://key2optics.com/campus-internet-bandwidth-how-much-do-you-really-need/)) |
| ACUHO-I ResNet study | On-campus residents | **5–7** | Upper bound — dormitory context ([eCampus News](https://www.ecampusnews.com/it-leadership/2020/11/17/how-campus-cios-can-keep-up-with-rising-network-demands/)) |

For **administrative / lecture buildings** (Reitoria profile), we use **d = 1.8** as a **conservative lower-bound** multi-device factor (between one and two devices per present person on average). Stress tests also use **d = 2.3** (Gartner) and **d = 3.5** (residential upper bound).

### 10.3 Reitoria baseline percentiles (study panel)

Computed from the integrated panel (Sep 2024 – Aug 2025; 4,151 Reitoria meter-hours):

| Percentile | `wifi_proxy` (devices) | Person-equivalent @ **d = 1.8** | Person-equivalent @ **d = 2.3** |
|------------|------------------------|--------------------------------|--------------------------------|
| **P10** | **4** | **2.2 persons** | 1.7 persons |
| **P20** | **10** | 5.6 persons | 4.3 persons |
| **P50** | **80** | 44.4 persons | 34.8 persons |
| Mean | 487.5 | — | — |

**Reitoria O1 waste fraction:** **4.33%** of meter kWh occurs in hours below P10 — consistent with campus-wide **4.06%** ([`kpi_waste_by_meter.csv`](report/kpi_waste_by_meter.csv)).

### 10.4 Stress test A — uniform multiplicative bias (devices per person)

**Question:** If each person carries *d* devices on average, what happens to P10 and O1?

**Result:** Percentile ranks are **invariant** under uniform scaling. If true persons = `wifi_proxy / d`, then:

- P10 in person-units = 4 / 1.8 ≈ **2.2 persons** — but the **same hours** remain in the bottom decile.
- **O1 waste fraction unchanged** at 4.33% (Reitoria) and 4.06% (campus) for any d > 0.
- **WARN / O2 triggers unchanged** (rules compare `wifi_proxy` to `P10_m` on the same scale).

| Scenario | P10 threshold | O1 (Reitoria) | Intervention hours flagged |
|----------|---------------|---------------|---------------------------|
| d = 1.0 (naïve: 1 device = 1 person) | 4 devices | 4.33% | Baseline |
| d = 1.8 (conservative admin building) | 4 devices (= 2.2 persons) | **4.33%** | **Same** |
| d = 2.3 (Gartner student avg) | 4 devices (= 1.7 persons) | **4.33%** | **Same** |
| d = 3.5 (residential upper bound) | 4 devices (= 1.1 persons) | **4.33%** | **Same** |

**Interpretation:** Multi-device inflation **overstates** true occupancy → the proxy is **conservative for waste detection**. True headcount during "low Wi‑Fi" hours is **lower** than the proxy implies, so O1 likely **understates** real waste rather than overstating it. The intervention (HVAC setback when Wi‑Fi is in the bottom decile **and** kWh is high) is **not weakened** by multi-device bias; if anything, the case for action is **stronger**.

**Worked hour — 24 Dec 2024 (Reitoria, holiday closure):**

| Hour (UTC) | `wifi_proxy` | kWh/h | Below P10 (= 4)? |
|------------|-------------|-------|------------------|
| 01:00 | 3 | 22.8 | **Yes** |
| 02:00 | 2 | 22.4 | **Yes** |
| 07:00 | 2 | 66.6 | **Yes** |

kWh remains **22–67 kWh/h** while Wi‑Fi drops to **2–3 devices** (~**1–2 persons** at d = 1.8). This is exactly the waste-window pattern O1 captures; multi-device correction does not remove these hours from the bottom decile.

### 10.5 Stress test B — additive baseline (staff / IoT always connected)

**Question:** What if *S* devices are permanently connected regardless of human presence (staff desktops, AV, IoT)?

Subtract *S* from `wifi_proxy` before recomputing per-meter P10:

| Baseline *S* (devices) | Reitoria P10 after adjustment | Reitoria O1 | Effect |
|------------------------|------------------------------|-------------|--------|
| 0 | 4 | **4.33%** | Baseline |
| 5 | 0 | **0.00%** | **Material** — decile collapses |
| 10 | 0 | **0.00%** | Campus O1 → **0%** |
| Night-only 1.5× deflation | 3 | **4.10%** | Minor (−0.23 pp) |

**This is the dominant risk:** not average devices-per-person, but **always-on connections** that compress the lower tail of the distribution. If Reitoria has ~5+ persistent associations, bottom-decile classification **breaks down** and O1 **under-reports** waste.

**Mitigation (Phase 2):**

1. **Per-meter baseline subtraction** — estimate *S* as the 5th percentile of off-peak (02:00–05:00, non-exam) Wi‑Fi counts; subtract before P10/P20.
2. **Class-schedule overlay** — expected-zero occupancy hours override Wi‑Fi floor.
3. **Spot audits** — 3 nights per semester compare Wi‑Fi proxy to manual headcount; calibrate *S*.

See [`intervention.md`](intervention.md) §4 — rolling 90-day P10 window partially absorbs slow drift in baseline.

### 10.6 Does proxy error shift the intervention materially?

| Intervention element | Sensitive to d = 1.8 multiplicative? | Sensitive to additive baseline S? |
|---------------------|--------------------------------------|-------------------------------------|
| O1 KPI (bottom-decile kWh share) | **No** — rank invariant | **Yes** — if S ≥ P10 |
| WARN rule (`wifi < P10` + high kWh) | **No** | **Yes** |
| O2 mismatch rule (`wifi < P20` + kWh > 1.25× cal median) | **No** — no ML | **Yes** — calendar only |
| Energy Intensity ranking (kWh / wifi) | **Yes** — scales with 1/d | **Yes** |
| Parish transfer (no eduroam) | N/A — different modality | N/A |

**Conclusion for the professor:**

1. **Multi-device rate (1.8–2.3 devices/person) does not shift P10 triggers or O1** — the waste window is stable.
2. At d = 1.8, P10 = 4 devices ≈ **2 persons** — the threshold is plausibly "near-empty" for a building with P50 = 80.
3. **Additive persistent devices** are the material error source; Phase 2 baseline calibration is mandatory before closed-loop HVAC.
4. **Parish buildings** (Pavilhão Polidesportivo) have **no eduroam proxy** — Phase 3 should use **booking hours + monthly CPE** (Tier B), not Wi‑Fi. Campus stress-test validates the **logic** (low utilisation + high kWh → act), not the **sensor**.

---

## 11. References

1. Junta de Freguesia de Campolide — equipamentos e contactos: [jf-campolide.pt/equipamentos](https://www.jf-campolide.pt/equipamentos/) · [contactos-uteis](https://www.jf-campolide.pt/contactos-uteis/)  
2. E-REDES — about / ex-EDP Distribuição: [e-redes.pt/en/about-us](https://www.e-redes.pt/en/about-us)  
3. ERSE — electricity market regulation: [erse.pt](https://www.erse.pt/en/activities/market-regulation/tariffs-and-prices-electricity/)  
4. E-REDES Open Data — subestação / freguesia: [e-redes.opendatasoft.com](https://e-redes.opendatasoft.com/)  
5. Lei n.º 58/2019 — art. 23.º (protocolo entre entidades públicas): [UC.pt RGPD legal summary](https://www.uc.pt/protecao-de-dados-e-informacao-administrativa/suporte-legal/lei-que-assegura-a-execucao-do-rgpd-em-portugal/)  
6. Lei n.º 75/2013 — autonomia local / freguesias: [pgdlisboa.pt](https://www.pgdlisboa.pt/leis/lei_mostra_articulado.php?ficha=1&nid=2782)  
7. Lei n.º 50/2018 — contrato interadministrativo CML–freguesia: [Diário da República](https://files.diariodarepublica.pt/1s/2018/08/15700/0410204108.pdf)  
8. DL 101-D/2020 — SCE monitoring public buildings: [pgdlisboa.pt](https://pgdlisboa.pt/leis/lei_mostra_articulado.php?artigo_id=3359A0017&ficha=1&nid=3359&tabela=leis)  
9. Course dataset — E-REDES Consumo Campolide: [`NOVA_Campus_Datasets/lab3-data/Data/E-Redes Consumo.csv`](NOVA_Campus_Datasets/lab3-data/Data/E-Redes%20Consumo.csv)  
10. Main report §5 — Smart Campus–Parish Integration: [`report/Smart_Environment_Report.md`](report/Smart_Environment_Report.md)  
11. Gartner (2025) Higher Education Technology Survey — via [MyWiFi Networks, university Wi‑Fi analytics](https://www.mywifinetworks.com/blog/university-campus-wifi-analytics) (2.3 devices/student)  
12. Boldyn / EDUCAUSE campus connectivity (2025) — via [Key2Optics bandwidth guide](https://key2optics.com/campus-internet-bandwidth-how-much-do-you-really-need/) (3.5 devices/student)  
13. ACUHO-I ResNet study — via [eCampus News](https://www.ecampusnews.com/it-leadership/2020/11/17/how-campus-cios-can-keep-up-with-rising-network-demands/) (5–7 devices, residential)  
14. Occupancy-to-HVAC intervention spec: [`intervention.md`](intervention.md)

---

*Document version: May 2026 · JFC CPE inventory (Annex II) to be completed with parish finance upon protocol initiation.*
