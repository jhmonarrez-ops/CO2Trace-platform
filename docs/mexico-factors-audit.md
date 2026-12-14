# Mexico factor audit — 2026-11-27

Audit of every `FACTORS` entry used when `region === 'mx'`. Primary sources only for RENE fuels, FESEN and GWPs. Transport / waste / materials that sit on DESNZ or industry averages are listed as **screening (non-RENE)**.

Barrel conversion used by Calculadora RENE: **1 bbl = 158.9873 L**.  
Combustion: `kg gas / unit = HV (MJ/unit) × EF (kg/TJ) / 1e6`.  
CO₂e (AR5): `CO2 + CH4×28 + N2O×265`.

## FESEN by year

| Year | t CO₂e/MWh | Notice | URL | In code? |
|---|---|---|---|---|
| 2014 | 0.454 | CRE / SEMARNAT aviso | (historical; see open-climate / gob.mx archive) | no (single current factor) |
| 2017 | 0.582 | CRE / SEMARNAT aviso | | no |
| 2018 | 0.527 | CRE / SEMARNAT aviso | | no |
| 2019 | 0.505 | CRE / SEMARNAT aviso | | no |
| 2020 | 0.494 | CRE / SEMARNAT aviso | | no |
| 2021 | 0.423 | CRE / SEMARNAT aviso | | no |
| 2022 | 0.435 | [aviso reporte 2022](https://www.gob.mx/cms/uploads/attachment/file/807500/aviso_fesen_2022.pdf) | | no |
| 2023 | 0.438 | [aviso reporte 2023](https://www.gob.mx/cms/uploads/attachment/file/896217/aviso_fesen_2023.pdf) | | no |
| 2024 | **0.444** | CRE → SEMARNAT, 28 Feb 2025 | [aviso_fesen_2024.pdf](https://www.gob.mx/cms/uploads/attachment/file/981194/aviso_fesen_2024.pdf) | **yes** (`elec_mx`, `elec_ren` mx) |
| 2025 | **not published** | SEMARNAT, 29 May 2026: SENER still estimating; **COA 2026 cycle must use 0.444** | [aviso COA 2026](https://www.gob.mx/cms/uploads/attachment/file/1081506/aviso_factor_de_emision_electrico_coa_2026.pdf) | code keeps 0.444; `checks()` warns when year ≥ 2025 |

**FESEN 2025 check (2026-11-27):** not published by CRE / SENER / SEMARNAT. No new year added to code.

## CONUEE heating values (fuels in the library)

Same for the CONUEE lists used with RENE report years 2024 and 2025 (published as listas 2025 and 2026):

| Fuel (CONUEE name) | HV | Unit | CONUEE year used | URL |
|---|---|---|---|---|
| Gas seco | 33,543 | kJ/m³ (= 33.543 MJ/m³) | 2026 list (matches 2025 list) | [lista 2026](https://www.gob.mx/cms/uploads/attachment/file/1071250/lista_de_combustibles_2026.pdf) · [lista 2025](https://www.gob.mx/cms/uploads/attachment/file/981195/lista_de_combustibles_2025.pdf) |
| Diésel | 6,065 | MJ/bbl | same | same |
| Gasolinas y naftas | 5,613 | MJ/bbl | same | same |
| Gas licuado de petróleo | 4,153 | MJ/bbl | same (2025 list 4,152.89) | same |

IPCC 2006 defaults used by Calculadora RENE v9.0 (SEMARNAT, Mar 2025) where SEMARNAT has no own factor (Reglamento art. 8):

| Fuel | CO₂ kg/TJ | CH₄ kg/TJ | N₂O kg/TJ | IPCC table |
|---|---|---|---|---|
| Natural gas (stationary) | 56,100 | 1 | 0.1 | Vol. 2 Table 2.2 commercial / institutional |
| Diesel / gas oil (stationary) | 74,100 | 3 | 0.6 | Vol. 2 Table 2.2 manufacturing / construction |
| Gasoline (stationary) | 69,300 | 3 | 0.6 | Vol. 2 Table 2.2 manufacturing / construction |
| LPG (stationary) | 63,100 | 1 | 0.1 | Vol. 2 Table 2.2 commercial / institutional |
| Diesel road | 74,100 | 3.9 | 3.9 | Vol. 2 Table 3.2.2 |
| Gasoline road (US/Europe/Aus default) | 69,300 | 25 | 8 | Vol. 2 Table 3.2.2 |

## Fuel factors (RENE) — per gas

Official = CONUEE HV × IPCC EF above. Code stores `mx: kg(CO2, CH4_g, N2O_g)` (`kg()` divides CH₄/N₂O grams by 1000 → kg). Match within rounding (≤ 1e-5 kg).

| key | Gas | Code (kg/unit) | Official (kg/unit) | Unit | Source + URL | Match |
|---|---|---|---|---|---|---|
| `natgas` | CO₂ | 1.88176 | 1.88176 | m³ | Calculadora RENE v9.0 · CONUEE gas seco · IPCC 2006; [CONUEE 2026](https://www.gob.mx/cms/uploads/attachment/file/1071250/lista_de_combustibles_2026.pdf) | **yes** |
| `natgas` | CH₄ | 3.3543e-5 | 3.3543e-5 | m³ | same | **yes** |
| `natgas` | N₂O | 3.3543e-6 | 3.3543e-6 | m³ | same | **yes** |
| `natgas` | CO₂e AR5 | 1.884 | 1.884 | m³ | derived | **yes** |
| `diesel` | CO₂ | 2.82674 | 2.82674 | L | same · diésel 6,065 MJ/bbl | **yes** |
| `diesel` | CH₄ | 1.1444e-4 | 1.1444e-4 | L | same | **yes** |
| `diesel` | N₂O | 2.2889e-5 | 2.2889e-5 | L | same | **yes** |
| `diesel` | CO₂e AR5 | 2.836 | 2.836 | L | derived | **yes** |
| `gasoline` | CO₂ | 2.44662 | 2.44662 | L | same · gasolinas 5,613 MJ/bbl | **yes** |
| `gasoline` | CH₄ | 1.05914e-4 | 1.05914e-4 | L | same | **yes** |
| `gasoline` | N₂O | 2.1183e-5 | 2.1183e-5 | L | same | **yes** |
| `gasoline` | CO₂e AR5 | 2.455 | 2.455 | L | derived | **yes** |
| `lpg` | CO₂ | 1.64827 | 1.64827 | L | same · gas LP 4,153 MJ/bbl | **yes** |
| `lpg` | CH₄ | 2.61216e-5 | 2.61216e-5 | L | same | **yes** |
| `lpg` | N₂O | 2.61216e-6 | 2.61216e-6 | L | same | **yes** |
| `lpg` | CO₂e AR5 | **1.650** | **1.650** | L | derived | **yes** (see doc fix) |
| `diesel_veh` | CO₂ | 2.82674 | 2.82674 | L | same · road CH₄/N₂O | **yes** |
| `diesel_veh` | CH₄ | 1.4878e-4 | 1.4878e-4 | L | same | **yes** |
| `diesel_veh` | N₂O | 1.4878e-4 | 1.4878e-4 | L | same | **yes** |
| `diesel_veh` | CO₂e AR5 | 2.870 | 2.870 | L | derived | **yes** |
| `gasoline_veh` | CO₂ | 2.44662 | 2.44662 | L | same · road CH₄/N₂O | **yes** |
| `gasoline_veh` | CH₄ | 8.8262e-4 | 8.8262e-4 | L | same | **yes** |
| `gasoline_veh` | N₂O | 2.8244e-4 | 2.8244e-4 | L | same | **yes** |
| `gasoline_veh` | CO₂e AR5 | 2.546 | 2.546 | L | derived | **yes** |

**Doc note:** `docs/mexico-rene.md` previously listed LPG stationary/mobile as **1.695 kg CO₂e/L**. That figure does not follow CONUEE 4,153 MJ/bbl × IPCC 63,100 kg CO₂/TJ (+ CH₄/N₂O). Correct rounded CO₂e is **1.650**. Code was already correct; the reference doc was updated (no `FACTORS` change).

## Added fuels — 2026-12-02

Sources checked this run: CONUEE lista 2026 (12 Feb 2026, pages 1–2: net calorific values) and Calculadora RENE v9.0 (`calculadora_de_emisiones_para_el_rene_v9_2025.xlsm`, sheets *Combustibles* and *Ecuaciones y FE*: CO₂/CH₄/N₂O in t/MJ). `kg/unit = PCN (MJ/unit) × EF (t/MJ) × 1000`; CH₄ and N₂O are grams in `kg()`.

| key | Calculadora row | PCN | Unit | CO₂ kg | CH₄ g | N₂O g | CO₂e AR5 | Notes |
|---|---|---|---|---|---|---|---|---|
| `combustoleo` | Ea20/21 combustóleo | 6,656 MJ/bbl (41.865 MJ/L) | L | 3.24035 | 0.125595 | 0.025119 | 3.2505 | stationary |
| `coque_petroleo` | Ea23 | 34,518 MJ/t | t | 3365.5 | 103.554 | 20.7108 | 3,373.9 | |
| `carbon_mineral` | Ea13 | 18,900 MJ/t (Calculadora; not on CONUEE list) | t | 1816.29 | 18.9 | 28.35 | 1,824.3 | CONUEE has carbón térmico / siderúrgico instead |
| `coque_carbon` | Ea22 | 26,521 MJ/t | t | 2508.89 | 26.521 | 39.7815 | 2,520.2 | |
| `queroseno` | Ea55 querosenos | 5,888 MJ/bbl (37.034 MJ/L) | L | 2.66277 | 0.111103 | 0.0222206 | 2.6718 | "Diáfano" (35.657 MJ/L) is a separate Calculadora row, not added |
| `turbosina` (mobile) | Ta1–3 aviación | 5,888 MJ/bbl | L | 2.64796 | 0.111103 | 0.0222206 | 2.6570 | stationary turbosina row (Ea57, 1.06e-4 t/MJ) not used |
| `gas_lp_veh` (mobile) | Td03/07/11/15 | 4,153 MJ/bbl | L | 1.64827 | 1.61954 | 0.00522432 | 1.6950 | same CO₂ as `lpg` |
| `gas_nat_veh` (mobile) | Td02/06/10/14 | 33.543 MJ/m³ | m³ | 1.88176 | 3.08596 | 0.100629 | 1.9948 | matches the 1.995 in `mexico-rene.md` |
| `diesel_marino` (mobile) | Tc1 | 6,065 MJ/bbl | L | 2.82674 | 0 | 0 | 2.8267 | the Calculadora lists CH₄ and N₂O as 0 here |
| `bagazo` | Ea03 bagazo de caña | 7,055 MJ/t | t | 0 (bio 705.5) | 211.65 | 28.22 | **13.40** (no CO₂) | biogenic CO₂ memo only |
| `lena` | Ea42 | 14,486 MJ/t | t | 0 (bio 1,622.43) | 434.58 | 57.944 | **27.52** (no CO₂) | biogenic CO₂ memo only |

(Biomass CO₂e in the total is CH₄ × 28 + N₂O × 265 only: bagazo 13.40 kg/t, leña 27.52 kg/t.)

Not added: **gasavión** (aviation gasoline) — no CONUEE row and no Calculadora row found; see *Needs your OK*. Example totals unchanged (no existing factor edited).

## Electricity

| key | Code | Official | Unit | Source + URL | Match |
|---|---|---|---|---|---|
| `elec_mx` | CO₂e 0.444 | 0.444 t/MWh = 0.444 kg/kWh | kWh | FESEN 2024; [28 Feb 2025](https://www.gob.mx/cms/uploads/attachment/file/981194/aviso_fesen_2024.pdf); held for COA 2026 [29 May 2026](https://www.gob.mx/cms/uploads/attachment/file/1081506/aviso_factor_de_emision_electrico_coa_2026.pdf) | **yes** |
| `elec_ren` (mx) | CO₂e 0.444 | same (RENE ignores certificates) | kWh | same; RENE has no market-based method | **yes** |
| `elec_us` / eGRID / `elec_eu` | — | — | — | US / EU only or screening; not used as MX default grid | n/a (US math unchanged) |

## Refrigerants (mass × GWP of selected method)

Pure / blend composition in code; CO₂e depends on method. Official RENE GWPs = Acuerdo DOF 14 Aug 2015 (= IPCC AR5). Constituents missing from the Acuerdo use IPCC AR5 via Reglamento art. 8 (`MORE_GWP`).

| key | Composition in code | AR5 kg CO₂e / kg | Acuerdo / RENE | Match |
|---|---|---|---|---|
| `r134a` | HFC-134a 1 | 1,300 | HFC-134a = 1,300 | **yes** |
| `r410a` | HFC-32 0.5 + HFC-125 0.5 | 1,923.5 | 1,923.5 | **yes** |
| `r404a` | HFC-125 0.44 + HFC-143a 0.52 + HFC-134a 0.04 | 3,942.8 | blend by mass × AR5 | **yes** |
| `r32` | HFC-32 1 | 677 | HFC-32 = 677 | **yes** |
| `r22` | HCFC-22 1 | 1,760 | HCFC-22 = 1,760; reported under RENE; outside GHG Protocol scopes | **yes** |
| `r407c` | HFC-32 0.23 + HFC-125 0.25 + HFC-134a 0.52 | 1,624.21 | blend by mass × AR5 | **yes** (added 2026-12-05) |
| `r507a` | HFC-125 0.5 + HFC-143a 0.5 | 3,985 | blend by mass × AR5 | **yes** (added 2026-12-05) |
| `r422d` | HFC-125 0.651 + HFC-134a 0.315 + HC-600a 0.034 | 2,473.27 | HFC parts Acuerdo; HC-600a = 3 (IPCC AR5, art. 8) | **yes** (added 2026-12-05) |
| `r448a` | HFC-32 0.26 + HFC-125 0.26 + HFC-134a 0.21 + HFC-1234yf 0.20 + HFC-1234ze(E) 0.07 | 1,273.49 | HFC parts Acuerdo; 1234yf/ze = 1 (IPCC AR5, art. 8) | **yes** (added 2026-12-05) |
| `r449a` | HFC-32 0.243 + HFC-125 0.247 + HFC-1234yf 0.253 + HFC-134a 0.257 | 1,281.85 | HFC parts Acuerdo; 1234yf = 1 (IPCC AR5, art. 8) | **yes** (added 2026-12-05) |
| `r513a` | HFC-1234yf 0.56 + HFC-134a 0.44 | 572.56 | 134a Acuerdo; 1234yf = 1 (IPCC AR5, art. 8) | **yes** (added 2026-12-05) |

`GWP.AR5` / `MORE_GWP` AR5 column checked against the Acuerdo table in `docs/mexico-rene.md` (CH₄ 28, N₂O 265, HFC-32 677, HFC-125 3,170, HFC-134a 1,300, HFC-143a 4,800, HCFC-22 1,760, SF₆ 23,500, NF₃ 16,100, CF₄ 6,630, C₂F₆ 11,100, HFC-23 12,400): **match**. Extra blend gases in `MORE_GWP`: HFC-1234yf [0.501, 1, 4], HFC-1234ze(E) [1.37, 1, 7], HC-600a [0, 3, 3] (AR6 / AR5 / AR4) — IPCC, not Acuerdo rows (Reglamento art. 8).

**Stage factors (2026-12-07, Calculadora RENE example defaults → `REF_EQ` / `leakKg`):** optional; blank `eqType`/`refStage` leaves qty as leaked kg. No change to blend gas vectors.

| `eqType` | Equipment | Charge | Recharge | Disposal | Source |
|---|---|---|---|---|---|
| `ac_sc` | Self-contained A/C | 1% | 10% | 90% | Calculadora RENE (as in `docs/mexico-rene.md`) |
| `ac_veh` | Vehicle A/C | 1% | 35% | 75% | Calculadora RENE |
| `super` | Supermarket central | 5% | 25% | 90% | Calculadora RENE |
| `chill` | R-134a chiller | 1% | 10% | 90% | Calculadora RENE |

**Black carbon (Acuerdo GWP 900):** listed in RENE gas scope; no primary emission factor pathway in CO2Trace (no Calculadora black-carbon activity row used here). Documented only — see *Needs your OK*.

## Transport & waste — screening (non-RENE)

SEMARNAT has no freight / passenger / waste / water defaults in the Calculadora for these inventory lines; code uses UK DESNZ conversion factors (pre-characterised CO₂e). **Flagged non-RENE.** Compared to DESNZ 2025 published totals (not applied — see *Needs your OK*):

| key | Code (mx or shared `gas`) | DESNZ 2025 (approx.) | Unit | Match vs DESNZ 2025 | Notes |
|---|---|---|---|---|---|
| `truck` mx | CO₂e 0.107 | HGV avg laden ~0.10163 | t·km | no | mx-only; leave |
| `rail` mx | CO₂e 0.028 | rail freight 0.02779 | t·km | close | mx-only; leave |
| `sea` | CO₂e 0.016 | container ship ~0.01612 | t·km | close | **shared `gas` — US would change** |
| `air` mx | CO₂e 0.60 | long-haul with RF 0.899 / without 0.531 | t·km | no | mx-only; leave |
| `car` mx | CO₂e 0.17 | avg car 0.16725 | km | close | mx-only; leave |
| `flight` | CO₂e 0.15 | economy short/long-haul varies | p·km | no | **shared** |
| `landfill_mixed` | CO₂e 0.467 | C&I landfill ~0.5205 /kg | kg | no | **shared** |
| `landfill_inert` | CO₂e 0.009 | DESNZ metals/plastics class | kg | not re-checked cell-by-cell | **shared** |
| `recycling` | CO₂e 0.021 | open-loop / transport-only class | kg | screening | **shared** |
| `incineration` | CO₂e 0.021 | combustion transport-only class | kg | screening | **shared** |
| `water` | CO₂e 0.15 | supply 0.1913 | m³ | no | **shared** |
| `wastewater` | CO₂e 0.27 | treatment 0.17088 | m³ | no | **shared** |

## Materials & other — screening (non-RENE)

| keys | Code | Official RENE | Match | Notes |
|---|---|---|---|---|
| `steel`, `steel_eaf`, `alu`, `alu_rec`, `copper`, `abs`, `pe`, `pet`, `cement`, `concrete`, `glass`, `cardboard`, `paper` | industry-average CO₂e (`IND`) | none in Calculadora RENE for product materials | n/a | Scope 3 screening; unchanged |
| `custom` | user | — | — | — |

## Fixes applied this run

| # | What | Where |
|---|---|---|
| 1 | Corrected LPG CO₂e in the RENE reference table **1.695 → 1.650** (code already right) | `docs/mexico-rene.md` |
| 2 | Updated “CO2Trace today” fuel column to the live `mx` factors | `docs/mexico-rene.md` |
| 3 | Dated FESEN 2025 status (not published; COA 2026 uses 0.444) | `docs/mexico-rene.md` |
| 4 | Added primary-source URLs on RENE / FESEN `src` / `srcMx` strings | `index.html` `RENE`, `elec_mx`, `elec_ren` |
| 5 | **No** numeric change to `FACTORS` mx fuel / FESEN / refrigerant vectors — already match primary sources | — |

Example totals: **unchanged** (no factor number changed). MX/AR5 Agua Mineral Cerro Alto remains 8,026 / 7,992 / 8,445 t, total **24,463**.

## Needs your OK

1. **DESNZ screening refresh** — several mx-only (`truck`, `air`) and shared (`flight`, `landfill_mixed`, `water`, `wastewater`) values differ from DESNZ 2025. Updating shared keys would move US examples. Prefer locking a DESNZ edition year, or leave as screening until a Mexican Scope 3 set exists.
2. **FESEN by reporting year** — today one factor (0.444). When SENER publishes 2025, decide whether `elec_mx` becomes year-keyed from `state.year` (likely a follow-on major).
3. **Gasavión** (aviation gasoline) and any other fuel still missing — no primary-source row in CONUEE lista 2026 or Calculadora v9.0; add only if you point to the SEMARNAT table. Also: the RENE biomass treatment (CO₂ outside the total) follows the Focus brief; confirm against the COA instructions if a verifier asks.
4. **Black carbon (GWP 900)** — in the Acuerdo gas list; no CO2Trace factor emits it. Add only with a primary emission pathway (e.g. SEMARNAT open-burning / diesel BC row) and a decision on whether it sits inside or outside GHG Protocol scopes.
5. **Refrigerant stage %** — coded from `docs/mexico-rene.md` Calculadora RENE example defaults (self-contained A/C, vehicle A/C, supermarket central, R-134a chillers). Cell-level confirmation against `calculadora_de_emisiones_para_el_rene_v9_2025.xlsm` was not re-run this session (calculator lives in the scratchpad, not the repo). Confirm or correct the four rows if a sheet differs.
