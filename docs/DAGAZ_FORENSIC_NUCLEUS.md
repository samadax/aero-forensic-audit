# PROJECT DAGAZ 3.3 — ÆRØ CLOSED-BASIN ENVIRONMENTAL FORENSICS MONOGRAPH

> **Entity:** Foreningen Mannaz (Selskabet for Økologisk Balance & Folkesundhed) (**CVR `46954483`**, `94.99.00`)  
> **Release:** `v3.3-stone` · **Compiled (UTC):** `2026-11-29 05:23 UTC` · **Zero Hand-Typed Numbers:** Rendered via Jinja2 from locked `truth/*.json` & `truth/*.csv`

---

> **PREPRINT NOTICE — NOT YET EXTERNALLY PEER-REVIEWED (`v3.3-stone`):** This document is an unrefereed technical preprint prepared by **Foreningen Mannaz (Selskabet for Økologisk Balance & Folkesundhed)** (**CVR `46954483`**) to invite independent external specialist peer review. All numerical figures, mass balances, CAS check-digit validations, SHA-256 provenance locks, and live `HTTP 200` bibliographic verifications (`34/34` DOIs) are generated deterministically by auditable Python scripts directly from Danish primary state registries. All analytical conclusions remain subject to independent human peer review across Medicine, Analytical Chemistry, Hydrogeology, and Environmental Law.

# Executive Summary

This preprint establishes a deterministic environmental forensics baseline for **Ærø Island, Denmark (Kommune 492)** under **Foreningen Mannaz (Selskabet for Økologisk Balance & Folkesundhed)** (**CVR `46954483`**, Branchekode `94.99.00`), staged for independent external review. Covering 8800 ha (6160 ha arable; 0 m mainland water pipe; 100% local groundwater recharge), Ærø operates as a closed-basin multi-kingdom exposome observatory. Every quantitative figure in this document is programmatically rendered from SHA-256-locked primary state datasets (GEUS Jupiter Kommune 492, Miljøstyrelsen mandatory digital spray journals `2010/2011–2023`, `middeldatabasen.dk`, and 228 product records backed by `223` public Danish manufacturer REACH Annex II Safety Data Sheets) and 34 live-verified (`HTTP 200`, `0` failed) peer-reviewed/EFSA references.

**Core Empirically Locked Findings (Zero Guessing, Zero Cross-Product Averaging):**

1. **Bounded Commercial Mass Balance & Co-Formulant Dominance:** Within the mandatory digital Danish spray-journal window (`Planperioden 2010/2011–2023 (mandatory digital spray journals, holdings >= 10 ha only)`), net deduplicated commercial formulations total **179,999.59 L/kg** (`147,201.71 L` liquid + `13,772.57 kg` solid + `19,025.32` across 49 missing-unit synthetic rows; excluding 23,600 `Isomate CLR` pheromone dispensers) over 431,648.99 ha-treatments. Individual product-by-product verification of **291/302 products (99.56% of volume)** establishes **66,559.94 kg (66.56 t) verified pure active ingredient** (+`7,683.72 kg` strictly isolated in a missing-unit sensitivity column). By mass conservation — confirmed by a volume-weighted liquid density of **1.0664 kg/L** across 72,288.7 L of SDS-density-verified liquids — **105.76–113.44 tonnes (58.8%+)** consists of non-active co-formulants, petroleum solvents, surfactants, and carriers. Stripping all 5 official SJI dose-rate outliers (15,390.97 L/kg) **strengthens** non-active co-formulant dominance to **61.7%** (`101.54–109.22 t`). Multi-decadal pre-digital loading (`~1955–2010` + holdings `< 10 ha`) remains strictly classified **`[EMPIRICAL_DATA_VACUUM]`**.
2. **Disclosed REACH Section 3.2 Co-Formulant Burdens & Undisclosed Trade-Secret Gap:** Parsing `223` public Danish REACH SDS PDFs (228/302 products = 80.21% volume) identifies **113 check-digit-validated non-AI co-formulant CAS substances** (including `3,171–5,878 kg` C9 aromatic hydrocarbons `CAS 128601-23-0`, `954–1,553 kg` heavy aromatic solvent naphtha `CAS 64742-94-5` across 20 products, `251–2,501 kg` 2-ethylhexanol `CAS 104-76-7`, `2,175–2,408 kg` 2-ethylhexyl lactate `CAS 186817-80-1`, and `881–3,008 kg` calcium dodecylbenzenesulfonate surfactants) plus **223 products** carrying an undisclosed co-formulant remainder $\ge 5\%$ w/w.
3. **Rapid Fractured-Till Transit vs. Two-Layer Surveillance Blindness:** Across 3,520 GEUS Kommune 492 borehole records (100.0% Ærø; 182 Svendborg-479 rows strictly excluded), **0/28 modern sprayed actives** and **0/113 disclosed co-formulant CAS** have ever been assayed (`n = 0` — zero laboratory tests, distinct from `<LOD` non-detects). Yet direct radiogenic **Tritium/Helium dating** in Miljøstyrelsen Report nr. 70 (`GEUS ID 96765`, Bilag 8, p. 108) confirms a **10-year weighted mean groundwater age at 20.5 m depth**, **100% (4/4) active municipal tap works tested TFA-positive on `2025-07-09`** (`0.29–1.00 µg/L`), and official BNBO modeling (`GEUS Rapport 92034`, § 26) modeled effective aquifer thickness **3× thicker** than actual across all 31 active municipal boreholes.
4. **Tripartite Toxicological Separation (Article III Law):** Strictly separating statutory compliance ratios (Gauge 1), EFSA MixTox non-cancer organ-grouped HI open lower bounds (Gauge 2), and EFSA Jan 2024 genotoxic carcinogen Margin of Exposure (Gauge 3) demonstrates: (a) raw production borehole `DGU 178.202_1` PFAS-4 (`0.005–0.006 µg/L`) exceeds EFSA's 2020 infant immunotoxicity TWI by **19%–43%** (`HQ = 1.19–1.43`); (b) **3 of 4 active finished municipal tap works** exhibit **infant Inorganic Arsenic `MOE < 1.0`** (`Rise 0.71`, `Søby 0.87`, `Ærøskøbing 0.91`) relative to EFSA 2024 `BMDL05 = 0.06 µg/kg/d` from predominantly geogenic baseline water alone before dietary or agrochemical co-exposure; and (c) every measured groundwater trace is solely the **attenuated terminal residual** downstream of `14–39 m` of overburden filtration, while upstream air/dust compartments remain `n = 0`.

---

# 1. Closed-Basin Control Volume & Molecular Complexity Framework

Informed by the irreducible biochemical architecture of living systems (Nobel Prize in Chemistry 1997: rotary $F_0F_1$-ATP synthases; mitochondrial ETC Complexes I–IV, Cytochrome P450 monooxygenases, nuclear receptors, epithelial tight junctions, and multi-kingdom symbioses), environmental risk evaluation on Ærø exploits an isolated `8800 ha` island basin:

- **Hydrological isolation:** Zero mainland drinking-water pipeline; 100% local meteoric recharge ($R \approx 17,600,000\text{ m}^3/\text{yr}$).
- **Active municipal abstraction (4 active works):** **299,341 m³/yr** (**1.7%** of recharge), leaving ~98.3% discharging to coastal marine waters (*Det Sydfynske Øhav*) via submarine groundwater discharge (SGD) and tile drains.
- **Evidentiary governance:** All assertions obey our Five-State Evidentiary Classification (`[T1]` Primary state/registry record, `[T2]` HTTP-200 verified peer-reviewed/EFSA literature, `[T3]` Python-audited deterministic calculation, `[PENDING_PRIMARY_VERIFICATION]`, and `[EMPIRICAL_DATA_VACUUM]`) under strict *Straffeloven §§ 267–268* objectivity.

---

# 2. Product-by-Product Formulation Mass Balance & REACH Section 3.2 Deconvolution

## 2.1 Mass Conservation Equations & Dimensional Integrity

For each deduplicated commercial product $i \in \{1,\dots,302\}$ and active ingredient $a$, real verified active mass $M_{\text{AI},i,a}$ (`kg`) is computed strictly without cross-product averaging:

$$M_{\text{AI},i,a} = \begin{cases} Q_i \cdot c_{i,a} \cdot 10^{-3} & \text{if } (Q_i\text{ in L},\; c_{i,a}\text{ in g/L})\text{ or }(Q_i\text{ in kg},\; c_{i,a}\text{ in g/kg}) \\[4pt] Q_i \cdot \rho_i \cdot c_{i,a} \cdot 10^{-3} & \text{if } Q_i\text{ in L},\; c_{i,a}\text{ in g/kg},\; \rho_i\text{ verified in SDS Sec. 9.1} \\[4pt] \text{excluded from verified sum} & \text{if SJI unit missing or } \rho_i\text{ unverified} \end{cases}$$

For every check-digit-validated non-AI co-formulant CAS $j$ declared in band $[w_{i,j}^{\min}, w_{i,j}^{\max}]$ (% w/w) within product mass $M_{\text{prod},i}$ ($Q_i \cdot \rho_i$ for density-verified liquids; $Q_i$ for solids in kg), island co-formulant mass and the **Undisclosed Co-Formulant Transparency Gap** $G_i$ are:

$$M_{\text{cof},i,j}^{[\min,\max]} = M_{\text{prod},i} \cdot \frac{w_{i,j}^{[\min,\max]}}{100}$$

$$G_i^{\min} = \max\left(0,\; 100 - \sum_{k} w_{i,k}^{\max}\right), \qquad G_i^{\max} = \max\left(0,\; 100 - \sum_{k} w_{i,k}^{\min}\right)$$

**Dimensional & Density Audit:** Because SJI mixes explicit liters (`147,201.71 L`), explicit kilograms (`13,772.57 kg`), and `49` missing-unit rows (`19,025.32`), subtracting pure AI mass (`kg`) from nominal `L/kg` requires density verification. Across `72,288.7 L` of liquid products carrying explicit REACH Section 9.1 densities, volume-weighted mean density is **1.0664 kg/L** (`77,089.9 kg`), confirming that 1:1 nominal subtraction yields a **conservative lower bound** on non-active co-formulant mass.

![Figure 1: Commercial Formulation Mass Balance (Full SJI vs. Anomalies-Excluded Sensitivity) and Top 8 Disclosed REACH Annex II Section 3.2 Co-Formulant CAS Aggregates](figures/fig1_mass_balance_coformulants.svg)

## 2.2 Anomalies-Excluded Robustness & Top 10 Disclosed Co-Formulant Aggregates

| Mass-Balance Scenario (`2010/2011–2023`, excl. `Isomate CLR`) | Products | Commercial Load (`L/kg`) | Verified Pure AI (`t`) | Missing-Unit AI Sens. (`t`) | Non-Active Co-Formulants Floor (`t`) | Non-Active Share Floor |
|---|---:|---:|---:|---:|---:|---:|
| **Full Official SJI** | `301` | `179,999.59` | `66.56` | `7.68` | **`105.76`** | **`58.8%`** |
| **Anomalies-Excluded Sensitivity** *(5 SJI outliers removed)* | `296` | `164,608.62` | `55.39` | `7.68` | **`101.54`** | **`61.7%`** |

| CAS Number | Canonical Co-Formulant / Aggregate (REACH Sec. 3.2) | Prod. ($n$) | Verified Island Mass (`kg`) | Sensitivity (`kg`) | CLP Hazards | GEUS 492 |
|---|---|---:|---:|---:|---|---:|
| `128601-23-0` | Hydrocarbons, C9, aromatics (solvent naphtha) | 5 | `3171.04–5877.75` | `3298.86–6133.38` | `EUH066; H226; H304; H335; H336; H4` | `n = 0` |
| `104-76-7` | 2-Ethylhexanol | 9 | `251.25–2501.22` | `265.45–2633.29` | `H315; H319; H332; H335` | `n = 0` |
| `26264-06-2` | Calcium dodecylbenzenesulfonate (anionic) | 10 | `743.78–2481.25` | `782.59–2629.2` | `H302; H315; H318; H319; H412` | `n = 0` |
| `186817-80-1` | 2-Ethylhexyl lactate (solvent ester) | 6 | `2175.2–2408.26` | `3460.98–5537.08` | `H315; H317; H319` | `n = 0` |
| `64742-94-5` | Solvent naphtha (petroleum), heavy aromatic | 20 | `953.6–1552.93` | `1819.0–3473.68` | `EUH066; H304; H336; H411` | `n = 0` |
| `78330-20-8` | C9–11 alcohol ethoxylate (non-ionic surf.) | 1 | `579.04–868.57` | `579.04–868.57` | `H302; H318` | `n = 0` |
| `1332-58-7` | Kaolin clay carrier (aluminium silicate) | 3 | `587.96–783.95` | `587.96–783.95` | `Not CLP-classified` | `n = 0` |
| `68953-96-8` | Calcium dodecylbenzenesulfonate (branched) | 6 | `137.18–527.12` | `141.61–540.41` | `H312; H315; H318; H411` | `n = 0` |
| `68515-73-1` | Alkyl polyglucoside (C8–10 surfactant) | 6 | `0.0–526.86` | `0.0–574.35` | `H317; H318; H411` | `n = 0` |
| `68604-71-7` | Disodium cocoamphodipropionate (amphoteric) | 5 | `0.0–526.86` | `0.0–553.86` | `H318` | `n = 0` |


**Official SJI Anomaly Ledger (`truth/sji_anomaly_ledger.csv`):** Deterministic dose-rate screening flagged 10 structural anomalies inside the state SJI dataset — notably `Row 232 SweDane MCPA 750` (`30.76 L/ha` vs. `1.0 L/ha` DK max), `Row 341 Kumulus S` (`70.01 kg/ha`), soluble-tablet artifacts `Row 366 Express ST` (`1,859.23 kg` reported = `0.491/ha`, ~49× normal sulfonylurea kg/ha) & `Row 272 Ally ST`, `Rows 104/305 Zenit 575 EC` (`4,288.48` missing unit), and `Sonis` trade-name collision (blocked by our AI-overlap gate).

---

# 3. Fractured Glacial Hydrogeology, BNBO Error & Surveillance Blindness

Preferential transport along fractures and macropores in Danish glacial clay till (`10.1029/2001wr000494`) bypasses slow matrix percolation. Three primary state records document this vulnerability on Ærø:

1. **BNBO Modeling Error (`GEUS Rapport 92034`, § 26, PDF pp. 89–90 / printed pp. 83–84):** Across all **31 active municipal boreholes**, effective aquifer thickness was entered **`3×` thicker than actual** (*"den effektive magasintykkelse ved beregningerne var sat tre gange så tyk som den reelle tykkelse"*). Under an idealized radial-flow scaling baseline ($Q$ in $\text{m}^3/\text{yr}$, $t$ in $\text{yr}$, $b$ in $\text{m}$, dimensionless $n_e$):
   $$A_{\text{capture}}(t) = \frac{Q \cdot t}{b \cdot n_e} \quad [\text{m}^2]$$
   overstating $b$ by `3×` contracts nominal protection area to `33.3%`. Critically, in real anisotropic fractured glacial till where fracture porosity $n_{e,\text{frac}} \ll n_{\text{matrix}}$ and regional hydraulic gradients elongate capture plumes, actual preferential breakthrough pathways are narrower, directional, and faster than radial circles — requiring site-specific hydraulic and fracture characterization.
2. **Radiogenic Tritium/Helium Age-Dating (`GEUS ID 96765`, MST Report nr. 70, May 2026, Bilag 8, Table 25, pp. 106–108):** GRUMO borehole `DGU 178.242_2` (`20.5 m` screen top) exhibits a **10-year weighted mean Tritium/Helium age**, while active municipal wells in `Magasin 852.0` (`18–39 m`) show maximum pesticide ages of `25–30 years`. Yet p. 5 of the same report concluded: *"Det anbefales derfor ikke at tage yderligere vandprøver. (GEUS ID 96765, PDF p. 5, citing Opstartsrapport 2022 [1])"*
3. **100% Municipal TFA Prevalence & Precursor Alignment:** All **4/4 active municipal waterworks** tested TFA-positive on `2025-07-09` (`Rise 1.00`, `Søby 0.68`, `Ærø Vand A/S 0.64`, `Ærøskøbing 0.29 µg/L`), coinciding with GEUS/MST *TriFluPest* nr. 230 (`ISBN 978-87-7038-688-3`) C-CF₃ model precursors heavily applied on Ærø (`Diflufenican 1,624.72 kg` verified AI; `Propulse SE 250 / Fluopyram 4,892.86 L`).

![Figure 2: Multi-Layer Surveillance Blind Spot and 100% (4/4) Active Municipal Waterworks TFA Prevalence on 2025-07-09](figures/fig2_hydrogeology_blindspot_attenuation.svg)

---

# 4. Multi-Compartment Attenuation & Tripartite Toxicology Engine

## 4.1 Physical Attenuation & Common Internal-Dose Framing

Concentrations measured at `14–39 m` aquifer depth represent strictly the **attenuated terminal fraction** after volatilization, spray drift, photolysis, oxidation, microbial degradation, sorption, and glacial overburden filtration:

$$M_{\text{applied}} = \underbrace{M_{\text{air/drift}} + M_{\text{dust/soil}} + M_{\text{transformation}} + M_{\text{biota}} + M_{\text{SGD}}}_{\text{upstream compartments }(n = 0\text{ assays on Ærø})} + \underbrace{M_{\text{deep aquifer}}}_{\text{attenuated residual}}$$

To avoid dimensional errors when comparing airborne vapor ($C_{\text{air}}$ in $\mu\text{g/m}^3$) against drinking water ($C_{\text{water}}$ in $\mu\text{g/L}$), both pathways must be normalized to internal daily dose ($\mu\text{g}/\text{kg bw}\cdot\text{d}$) keeping route-specific absorption fractions ($F_{\text{abs,inh}}$, $F_{\text{abs,oral}}$) explicit:

$$D_{\text{inh}} = \frac{C_{\text{air}} \cdot V_{\text{inh}} \cdot F_{\text{abs,inh}}}{BW}, \qquad D_{\text{oral}} = \frac{C_{\text{water}} \cdot V_{\text{water}} \cdot F_{\text{abs,oral}}}{BW}$$

For a `70 kg` adult ($V_{\text{inh}} = 16\text{ m}^3/\text{d}$ vs. $V_{\text{water}} = 2.0\text{ L/d}$), $1.0\;\mu\text{g/m}^3$ in air delivers the same nominal intake ($0.2286\;\mu\text{g/kg}\cdot\text{d}$) as $8.0\;\mu\text{g/L}$ in drinking water when $F_{\text{abs,inh}} = F_{\text{abs,oral}}$. Because Ærø ambient air and indoor dust currently have `n = 0` assays, direct accredited environmental measurement is required rather than unverified extrapolation. Biologically, nuclear receptors and immune signaling respond at `pg/L–ng/L` (`10.1210/er.2011-1050`).

## 4.2 Three Strictly Separated Toxicological Gauges (Article III Law)

1. **Gauge 1 — Statutory Parametric Ratio ($R_{\text{stat}} = \sum C_i / L_{i,\text{stat}}$, Higher = Worse, Limit = `1.0`):** Regulatory compliance under active Danish `BEK nr. 1272 af 31/10/2025` (in force `2025-12-01`) and EU DWD `2020/2184` — **never** mislabeled as toxicological safety limits.
2. **Gauge 2 — Non-Cancer EFSA MixTox Hazard Index ($HI = \sum D_i / HBGV_i$, Higher = Worse, Limit = `1.0`, Open Lower Bound):** Computed for 70 kg adult (`2.0 L/d`) and 5 kg formula-fed infant (`0.75 L/d`) per `10.2903/j.efsa.2019.5634` using live EFSA HBGVs: **TFA `14 µg/kg/d`** (EFSA July 2026 `10.2903/j.efsa.2026.10227`, lowered `3.6×` for thyroid T4/developmental effects), **BAM `20 µg/kg/d`**, **DPC/M-DPC `100 µg/kg/d`**, **Nitrate `3,700 µg/kg/d`** (`10.2903/j.efsa.2017.4787`), **Nickel `13 µg/kg/d`** (`10.2903/j.efsa.2020.6268`), and **PFAS-4 `0.000629 µg/kg/d`** (`4.4 ng/kg/wk`, `10.2903/j.efsa.2020.6223`). Because `28` modern actives + `113` co-formulants have `n = 0` assays: $HI_{\text{true}} \ge HI_{\text{measured}}$.
3. **Gauge 3 — Genotoxic Carcinogen Margin of Exposure ($\text{MOE} = \text{BMDL}_{05} / D_i$, *SMALLER = WORSE*, `< 1.0` Past Benchmark):** Strictly excludes genotoxic carcinogens (`Inorganic Arsenic` EFSA Jan 2024 `BMDL05 = 0.06 µg/kg/d`, `10.2903/j.efsa.2024.8488`; `Vinyl Chloride` IARC Group 1) from ADI sums.

![Figure 3: Tripartite Toxicological Evaluation Across Kommune 492 (Gauge 1 Statutory Ratio, Gauge 2 EFSA MixTox HI Floor, Gauge 3 EFSA 2024 Arsenic MOE)](figures/fig3_tripartite_toxicology_3gauges.svg)

| Site *(Strict Compartment Demarcation)* | Date | Gauge 1 Stat. (`DK 9 / EU 0.5`) | Gauge 2 EFSA HI (`Adult / Infant`) | Gauge 3 As MOE (`Adult / Infant`) | PFAS-4 Inf. HQ |
|---|---|---:|---:|---:|---:|
| **Rise Tap (82864)** *(Finished Tap)* | `2025-07-09` | `1.38 / 3.27` | `≥0.097 / ≥0.512` | `3.75 / 0.71` | `n=0` |
| **Søby Tap (82867)** *(Finished Tap)* | `2025-07-09` | `1.18 / 2.46` | `≥0.073 / ≥0.382` | `4.57 / 0.87` | `n=0` |
| **Ærø Vand (81641)** *(Finished Tap)* | `2025-07-09` | `0.42 / 1.63` | `≥0.074 / ≥0.387` | `5.68 / 1.08` | `n=0` |
| **Ærøskøbing (82863)** *(Finished Tap)* | `2025-07-09` | `0.95 / 1.50` | `≥0.093 / ≥0.490` | `4.77 / 0.91` | `n=0` |
| **DGU 178.42_1** *(Raw Production)* | `2024-10-15` | `5.94 / 5.94` | `≥0.134 / ≥0.704` | `2.96 / 0.56` | `n=0` |
| **DGU 178.202_1** *(Raw Prod. (PFAS-4))* | `2023-10 / MST 2026` | `1.52 / 1.52` | `≥0.397 / ≥2.086` | `4.47 / 0.85` | `1.43182` |
| **DGU 178.242_2** *(GRUMO Non-Drink)* | `2025-10-01` | `9.41 / 11.68` | `≥0.538 / ≥2.826` | `2.53 / 0.48` | `n=0` |


*(Mandatory Scientific Caveat: Inorganic arsenic in Danish glacial aquifers is predominantly geogenic, not sprayed pesticide; furthermore, EFSA 2024's `BMDL05 = 0.06 µg/kg/d` is derived from chronic lifetime epidemiological skin-cancer risk and is applied here conservatively as a precautionary benchmark to infant water intake. Its relevance is that infants on 3 of 4 active tap works already operate below `MOE = 1.0` from water alone prior to diet or any unmonitored agricultural mixture. More broadly, single-substance drinking-water thresholds do not represent validated total-exposome safety bounds when dietary intake, atmospheric TFA deposition, and co-formulant barrier interactions act concurrently.)*

---

# 5. Live Statutory Law (`2025/2026`), EU Co-Formulant Obligations & Empirical Data Vacuum Scope

- **Active Danish Law (`retsinformation.dk`):** `BEK nr. 1272 af 31/10/2025` (drinking water limits: PFAS-4 `0.002 µg/L`, single pesticide `0.10 µg/L`, As `5.0 µg/L`, Nitrate `50 mg/L`), `LBK nr. 1149 af 28/10/2024` (`§ 57` supervision, `§ 60, stk. 3` polluter-funded extended monitoring *udvidet tilsyn*, `§ 62` binding *påbud* orders upon quality breach or imminent health danger), and `LBK nr. 980 af 16/08/2017` (`§ 2, stk. 5` & `§ 4, stk. 3`).
- **EU Disclosure, Assessment & Annex III Provisions (`2016–2026`):** Under Directive `2003/4/EC` Art. 4(2), Reg. `(EC) 1107/2009` Art. 63(2), and **CJEU Cases `C-442/14` (*Bayer CropScience*) & `C-673/13 P`**, field-sprayed co-formulants and impurities constitute *"information on emissions into the environment"* outside commercial secrecy. In **EU General Court Case `T-1148/23`** (`22 Oct 2025`, *PAN Europe v Commission*, `ECLI:EU:T:2025:974`), while dismissing the annulment challenge to Implementing Reg. `(EU) 2023/574`, the Court confirmed that applicants must provide complete co-formulant toxicity data under Art. 27 and **Member States must refuse or suspend authorizations where data are insufficient**. Further, **Commission Regulation `(EU) 2026/1120`** (in force `16 June 2026`, withdrawal deadline `16 June 2028`) added `12` unacceptable co-formulants to Annex III with a `< 0.1% w/w` unintentional impurity ceiling: while `0/12` appear explicitly in public Section 3.2 SDSs, Ærø received **`3,181.2–5,898.1 kg`** of C9 aromatic fractions (`128601-23-0`, `64742-95-6` — subject to `< 0.1% w/w` **cumene `98-82-8`** impurity compliance) and **`771.0–1,437.1 kg`** across `11` ethoxylated surfactants (subject to `< 0.1% w/w` **1,4-dioxane `123-91-1`** and **propylene oxide `75-56-9`** compliance), plus reprotoxic `2-pyrrolidone` (`616-45-5`, `H360D`) in `Balaya`.
- **2025–2026 Danish Fluorinated (PFAS) Active Split on Ærø:** Of Denmark's `6` TFA-forming actives withdrawn in 2025, `5` accounted for **`11,933.90 L/kg`** (`13` products) on Ærø; however, `3` of the `5` **still-approved PFAS actives under GEUS DKK 1.8M review** (`lambda-cyhalothrin`, `pyroxsulam`, `picolinafen`) represent **`5,426.13 kg/L` (`31.3%`** of Ærø's combined 11-active fluorinated load across `8` products) continuing legally into 2027. *(Framed as an administrative legal position for review by Danish counsel and filing via Foreningen Mannaz Digital Post `CVR 46954483` → Miljøstyrelsen `CVR 25798376`.)*
- **Documented Empirical Data Vacuums (`n = 0`) & Confidential Next-Phase Governance:** Primary state datasets document zero assays (`n = 0`) across four core environmental compartments on Ærø: (i) modern sprayed actives (`0/28`) and disclosed REACH Section 3.2 co-formulants (`0/113`) in Kommune 492 boreholes, (ii) source partitioning of municipal TFA and inorganic arsenic speciation, (iii) seasonal rural ambient air and residential indoor dust, and (iv) coastal submarine groundwater discharge (SGD) porewater. Detailed next-phase accredited study designs, sampling protocols, and institutional research budgets are maintained under confidential governance by **Foreningen Mannaz (`CVR 46954483`)** strictly for formal discussion with accredited laboratories, regulatory authorities, and funding committees.

---

# 6. Methodological Reproducibility, Limitations & External Review Readiness

This preprint has **not yet undergone independent external academic peer review**. To enable rapid verification by independent specialists, all quantitative evidence is separated cleanly from open hypotheses:

1. **Deterministic Data Audit & Reproducibility:** All mass balances (`302` products, `179,999.59 L/kg`, `66.56 t` verified AI, `1.0664 kg/L` density check, `61.7%` anomalies-excluded sensitivity), REACH Section 3.2 CAS check-digit parses (`223` SHA-256 SDS PDFs), GEUS Kommune 492 queries (`3,520` rows), tripartite EFSA 2024–2026 toxicology equations, and `34/34` live `HTTP 200` bibliographic verifications are executed by deterministic Python scripts accompanied by automated unit tests (`tests/test_gate_a..e`).
2. **Pre-Submission Sensitivity & Counter-Argument Matrix:** Ten primary methodological objections (dimensional L-vs-kg density, SJI reporting anomalies, `n = 0` vs. `<LOD`, geogenic arsenic baseline, anisotropic fractured till, air-vs-water bioavailability, atmospheric TFA partitioning, Baltic seagrass confounders, and administrative legal scope) are addressed explicitly in `manuscript/red_team_defense_matrix.md`.
3. **External Specialist Review Kits:** Three domain-specific packets are staged in `manuscript/review_kits/` to solicit independent human peer review: `KIT_A_CLINICAL_MD_REVIEW.md` (Clinical Medicine / Toxicology with dot-free SKS codes `DZ581/DZ582/DZ583/DT609`), `KIT_B_ANALYTICAL_CHEMIST_REVIEW.md` (ISO 17025 Analytical Chemistry), and `KIT_C_ENVIRONMENTAL_LAWYER_REVIEW.md` (Danish & EU Environmental Law).

---

# 7. Verified Primary Bibliography (`34/34` DOIs `HTTP 200`, `0` Failed)

- [2020] Thomas C. Malone, Alice Newton. *The Globalization of Cultural Eutrophication in the Coastal Ocean: Causes and Consequences*. Frontiers in Marine Science. DOI: `10.3389/fmars.2020.00670` (`OpenAlex` `HTTP 200`).
- [2019] Carmen B. de los Santos, Dorte Krause‐Jensen, Teresa Alcoverro et al.. *Recent trend reversal for declining European seagrass meadows*. Nature Communications. DOI: `10.1038/s41467-019-11340-4` (`OpenAlex` `HTTP 200`).
- [2018] Robin Mesnage, Michael Nicolas Antoniou. *Ignoring Adjuvant Toxicity Falsifies the Safety Profile of Commercial Pesticides*. Frontiers in Public Health. DOI: `10.3389/fpubh.2017.00361` (`OpenAlex` `HTTP 200`).
- [2017] Robin Mesnage, Alexia Phedonos, Martina Biserni et al.. *Evaluation of estrogen receptor alpha activation by glyphosate-based herbicide constituents*. Food and Chemical Toxicology. DOI: `10.1016/j.fct.2017.07.025` (`OpenAlex` `HTTP 200`).
- [2017] Nicolas Defarge, Joël Spiroux de Vendômois, Gilles‐Éric Séralini. *Toxicity of formulants and heavy metals in glyphosate-based herbicides and other pesticides*. Toxicology Reports. DOI: `10.1016/j.toxrep.2017.12.025` (`OpenAlex` `HTTP 200`).
- [2018] Jörg Schullehner, Birgitte Guldberg Hansen, Malene Thygesen et al.. *Nitrate in drinking water and colorectal cancer risk: A nationwide population‐based cohort study*. International Journal of Cancer. DOI: `10.1002/ijc.31306` (`OpenAlex` `HTTP 200`).
- [2002] Peter R. Jørgensen, Martin Hoffmann, Jens P. Kistrup et al.. *Preferential flow and pesticide transport in a clay‐rich till: Field, laboratory, and modeling analysis*. Water Resources Research. DOI: `10.1029/2001wr000494` (`OpenAlex` `HTTP 200`).
- [2026] EFSA (European Food Safety Authority), Adeline Cavelier, Tamara Čoja et al.. *Scientific Report on consumer health‐based guidance values for trifluoroacetic acid*. EFSA Journal. DOI: `10.2903/j.efsa.2026.10227` (`OpenAlex` `HTTP 200`).
- [2024] EFSA Panel on Contaminants in the Food Chain (CONTAM), Dieter Schrenk, Margherita Bignami et al.. *Update of the risk assessment of inorganic arsenic in food*. EFSA Journal. DOI: `10.2903/j.efsa.2024.8488` (`OpenAlex` `HTTP 200`).
- [2020] EFSA Panel on Contaminants in the Food Chain (EFSA CONTAM Panel), Dieter Schrenk, Margherita Bignami et al.. *Risk to human health related to the presence of perfluoroalkyl substances in food*. EFSA Journal. DOI: `10.2903/j.efsa.2020.6223` (`OpenAlex` `HTTP 200`).
- [2020] EFSA Panel on Contaminants in the Food Chain (CONTAM), Dieter Schrenk, Margherita Bignami et al.. *Update of the risk assessment of nickel in food and drinking water*. EFSA Journal. DOI: `10.2903/j.efsa.2020.6268` (`OpenAlex` `HTTP 200`).
- [2017] EFSA Panel on Food Additives and Nutrient Sources added to Food (ANS), Alicja Mortensen, Fernando Aguilar et al.. *Re‐evaluation of sodium nitrate (E 251) and potassium nitrate (E 252) as food additives*. EFSA Journal. DOI: `10.2903/j.efsa.2017.4787` (`OpenAlex` `HTTP 200`).
- [2019] Simon J. More, Vasileios Bampidis, Diane Benford et al.. *Guidance on harmonised methodologies for human health, animal health and ecological risk assessment of combined exposure to multiple chemicals*. EFSA Journal. DOI: `10.2903/j.efsa.2019.5634` (`OpenAlex` `HTTP 200`).
- [2012] Laura N. Vandenberg, Theo Colborn, Tyrone B. Hayes et al.. *Hormones and Endocrine-Disrupting Chemicals: Low-Dose Effects and Nonmonotonic Dose Responses*. Endocrine Reviews. DOI: `10.1210/er.2011-1050` (`OpenAlex` `HTTP 200`).
- [2007] Camilla Taxvig, Ulla Hass, Marta Axelstad et al.. *Endocrine-Disrupting Activities In Vivo of the Fungicides Tebuconazole and Epoxiconazole*. Toxicological Sciences. DOI: `10.1093/toxsci/kfm227` (`OpenAlex` `HTTP 200`).
- [2026] Kojo Eghan, Suyeon Lee, Aesha Samawat Kamrus et al.. *Oxidative stress-mediated cardio- and neurotoxicity of 2-ethylhexanol in Daphnia magna*. Environmental Pollution. DOI: `10.1016/j.envpol.2026.128033` (`OpenAlex` `HTTP 200`).
- [2026] Nicoleta Suciu, Marco Trevisan, Georgios Fragkoulis et al.. *One Health perspective: an integrated in-silico approach to assess the environmental fate of pesticides, the exposure of aquatic and soil organisms and the risks for human health*. Environmental Research. DOI: `10.1016/j.envres.2026.123805` (`OpenAlex` `HTTP 200`).
- [2025] Anna Kuczyńska. *New organic groundwater pollutants in the national groundwater monitoring network of Poland*. Geological Quarterly. DOI: `10.7306/gq.1842` (`OpenAlex` `HTTP 200`).
- [2024] María de los A. Garavagno, Rayne E. T. Holland, Mohammad Anwar H. Khan et al.. *Trifluoroacetic Acid: Toxicity, Sources, Sinks and Future Prospects*. Sustainability. DOI: `10.3390/su16062382` (`OpenAlex` `HTTP 200`).
- [2005] Sandro Nalli, Owen J. Horn, Adam R. Grochowalski et al.. *Origin of 2-ethylhexanol as a VOC*. Environmental Pollution. DOI: `10.1016/j.envpol.2005.06.018` (`OpenAlex` `HTTP 200`).
- [2026] Melissa Chernick, Lindsay Jasperse, Prabha Ranasinghe et al.. *Evaluating the use of the extracellular flux analyzer assay to determine mitochondrial effects of pesticides with zebrafish (Danio rerio)*. Comparative Biochemistry and Physiology Part C Toxicology & Pharmacology. DOI: `10.1016/j.cbpc.2026.110618` (`OpenAlex` `HTTP 200`).
- [2019] Paule Bénit, Agathe Kahn, Dominique Chrétien et al.. *Evolutionarily conserved susceptibility of the mitochondrial respiratory chain to SDHI pesticides and its consequence on the impact of SDHIs on human cultured cells*. PLoS ONE. DOI: `10.1371/journal.pone.0224132` (`OpenAlex` `HTTP 200`).
- [2026] Małgorzata Baćmaga, Jadwiga Wyszkowska, Jan Kucharski. *Effects of prosulfocarb and hydrogels on soil fungal communities*. Environmental Research. DOI: `10.1016/j.envres.2026.124074` (`OpenAlex` `HTTP 200`).
- [2025] Preetam Kishore, Danish Sultan, Stan W. van Wijk et al.. *Impact of agricultural pesticides on survival, behavior, and reproductive capacity in Drosophila melanogaster at real-world exposure levels*. Journal of Environmental Management. DOI: `10.1016/j.jenvman.2025.128324` (`OpenAlex` `HTTP 200`).
- [2021] A.H.C. van Bruggen, Maria R. Finckh, Min He et al.. *Indirect Effects of the Herbicide Glyphosate on Plant, Animal and Human Health Through its Effects on Microbial Communities*. Frontiers in Environmental Science. DOI: `10.3389/fenvs.2021.763917` (`OpenAlex` `HTTP 200`).
- [2023] Kimberly C. Paul, Richard C. Krolewski, Edinson Lucumi Moreno et al.. *A pesticide and iPSC dopaminergic neuron screen identifies and classifies Parkinson-relevant pesticides*. Nature Communications. DOI: `10.1038/s41467-023-38215-z` (`OpenAlex` `HTTP 200`).
- [2007] European Food Safety Authority (EFSA). *Conclusion regarding the peer review of the pesticide risk assessment of the active substance prosulfocarb*. EFSA Journal. DOI: `10.2903/j.efsa.2007.111r` (`OpenAlex` `HTTP 200`).
- [2024] Christian Nyrop Albers, Jürgen Sültenfuß. *A 60-Year Increase in the Ultrashort-Chain PFAS Trifluoroacetate and Its Suitability as a Tracer for Groundwater Age*. Environmental Science & Technology Letters. DOI: `10.1021/acs.estlett.4c00525` (`OpenAlex` `HTTP 200`).
- [2024] Hanna Joerss, Finnian Freeling, Stefan P. J. van Leeuwen et al.. *Pesticides can be a substantial source of trifluoroacetate (TFA) to water resources*. Environment International. DOI: `10.1016/j.envint.2024.109061` (`OpenAlex` `HTTP 200`).
- [2024] Hans Peter H. Arp, Andrea Gredelj, Juliane Glüge et al.. *The Global Threat from the Irreversible Accumulation of Trifluoroacetic Acid (TFA)*. Environmental Science & Technology. DOI: `10.1021/acs.est.4c06189` (`OpenAlex` `HTTP 200`).
- [2023] Thirasant Boonupara, Patchimaporn Udomkun, Eakalak Khan et al.. *Airborne Pesticides from Agricultural Practices: A Critical Review of Pathways, Influencing Factors, and Human Health Implications*. Toxics. DOI: `10.3390/toxics11100858` (`OpenAlex` `HTTP 200`).
- [2019] Damien Alain Devault, Jean‐Philippe Guillemin, Maurice Millet et al.. *Prosulfocarb at center stage!*. Environmental Science and Pollution Research. DOI: `10.1007/s11356-019-06928-8` (`OpenAlex` `HTTP 200`).
- [2016] Karsten E. Braun, Ann-Katrin Luks, Burkhard Schmidt. *Fate of the 14C-labeled herbicide prosulfocarb in a soil and in a sediment-water system*. Journal of Environmental Science and Health Part B. DOI: `10.1080/03601234.2016.1248140` (`OpenAlex` `HTTP 200`).
- [2007] Anette Ravn Jensen, Niels Henrik Spliid, Bo Svensmark. *Determination of volatilization (dissipation) and secondary deposition of pesticides in a field study using passive dosimeters*. International Journal of Environmental & Analytical Chemistry. DOI: `10.1080/03067310701455955` (`OpenAlex` `HTTP 200`).


---

## Cryptographic Provenance Lock (`v3.3-stone`)

- `VAULT_SHA256_MANIFEST.json` (`217` primary files): `c9464c9417d5ce323b0946d7a6ff97f99179d1d736fd25da58a5bccc27f3fcd8`
- `dagaz_aero_492_truth.json` (Gate B): `71db0ed221bfb90a0560849af91f9de65d6e7a635aa435c7b30abf1f432bcb7a`
- `dagaz_dual_toxicology_2026.json` (Gate C): `3bcf709f57213683e153836e2aa13e8c9b4f986f9aba2875ce510a74010ad376`
- `dagaz_verified_bibliography.json` (`34` DOIs): `791c22586a09f5e376dfd3423b8fe4edd92aa1bdb51f459a655c9f0a2fbb4dc1`
- `dagaz_gate_d_sensitivity.json` (Gate D): `6ea2840054c8bc34f8fe8a18bb4a05bb38708963dc6ea8584094b7c000091aea`
