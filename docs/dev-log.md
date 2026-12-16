# Dev log

## 2026-12-16
- RENE methodology checks part 2: `reneRollups()` feeds `coaCsv()` plus MX `discHtml` / `invHtml` RENE annex — volumen anual por combustible, fuentes móviles — unidades, t por gas por agrupación; per-line detail kept; AR5 threshold + biogenic memo unchanged.
- Verify: CSP OK; 4 scripts `node --check` OK; Playwright `/?demo` 1280+390 US/MX — totals 25,067 / 24,463, MX COA CSV + disc/inv roll-up sections, US `#copyCoa` hidden / US disc unchanged, examples locked, no H-scroll, no console errors. No FACTORS / GWP / example / state changes.

## 2026-12-14
- RENE methodology checks part 1: MX `complianceCard` always shows **Conservar hasta** (year+6) and **Próximo ciclo de Dictamen** (1 Jul–30 Nov, 3-year cadence); MX `checks()` warns blank RFC/SCIAN/site when AR5 S1+S2 ≥ 1% of 25,000 t, empty notes on `mobile` Scope 1 lines, and `kind: 'transport'` Scope 1 (RENE owned/leased only).
- Verify: CSP OK; 4 scripts `node --check` OK; Playwright `/?demo` 1280+390 US/MX — totals 25,067 / 24,463, `#c-comp` dates, identity/mobile/transport probes on `#c-checks`, examples locked, no H-scroll, no console errors. No FACTORS / example / state changes.

## 2026-12-07
- Focus #3 part 2: optional Calculadora RENE refrigerant stage path (`eqType`/`refStage`, `leakKg`); blank = kg leaked; UI in evidence; examples unchanged.
- Verify fix: ledger `input` handler ignores `eqType`/`refStage` (those selects sit in the evidence row without `[data-em]`).
- Verify: CSP OK; scripts `node --check` OK; Playwright `/?demo` 1280+390 US/MX — totals 25,067 / 24,463, locked EN/ES stage controls, own-data smoke qty×%×factor, no H-scroll, no console errors. Xlsm cell check stays under audit *Needs your OK*.

## 2026-12-02
- Missing MX fuels (Focus #2): added 11 `only: 'mx'` fuels in `FACTORS` (`combustoleo`, `coque_petroleo`, `carbon_mineral`, `coque_carbon`, `queroseno`, `turbosina`, `gas_lp_veh`, `gas_nat_veh`, `diesel_marino`, `bagazo`, `lena`) from CONUEE lista 2026 + Calculadora RENE v9.0, with Spanish names (`FACTOR_ES`), `NCV_MWH`, `fuelPrice`, vehicular `lpg`/`natgas` check, `bbl`/`kg` import units and `BLL` CFDI code. Gasavión omitted (no primary-source value).
- Biomass (`bagazo`, `lena`): fossil `mx: kg(0, CH4, N2O)` only in totals; `bioF`/`bioU`/`bioT` supplies factor biogenic CO₂ as memo in `dqHtml` placeholder, `inventoryCard`, `csv`, `reportHtml`, `invHtml`, `discHtml` and `coaCsv`.
- Verify: `csp.py --check` OK; 4 inline scripts `node --check` OK; `code_map.py` in sync; Playwright 1280+390 US/MX (`/?demo` + workspace) — MX (24,463/8,125/6,614/128.9 t) & US (25,067/8,259/6,415/120.0 t) totals unchanged, 17 MX Fuels vs 6 US Fuels, bagazo/leña bio & COA/reports & CSV/CFDI `BLL` import OK, 0 H-scroll, 0 console errors.

## 2026-11-27
- MX factor audit (Focus #1): `docs/mexico-factors-audit.md`; `docs/mexico-rene.md` LPG 1.695→1.650; FESEN 2025 still unpublished (COA 2026 = 0.444).
- `index.html`: RENE/FESEN source URLs + `SRC_ES` / `LIBS.mx` only; no numeric `FACTORS` change; example totals unchanged.
- Verify: CSP OK; scripts `node --check` OK; Playwright `/?demo` 1280+390 US/MX — totals 25,067 / 24,463, LPG AR5 ~1.650, LIBS.mx FESEN-2025 note in `#libList`, no H-scroll, no console errors. DESNZ refresh left under *Needs your OK*.

## 2026-11-25
- One-click customer-request reply pack: `crNote` + store `zipBlob`/`crPack`; Download pack / Descargar paquete on `#crList` (examples OK).
- Verify: CSP OK; scripts `node --check` OK; Playwright `/?demo` 1280+390 US/MX — pack button, `.zip` with HTML+CSV+cover note, figures match Open/CSV, EN↔ES, examples locked, no H-scroll, no console errors.

## 2026-11-24
- Practice brand on report covers: `#repBrand` (name + logo) in `ui` / `lca-ui-v1`; `brandMark()` on `reportHtml` / `docPage` / `fwHtml` / `crHtml` covers alongside CO2Trace.
- Verify: CSP OK; scripts `node --check` OK; Playwright `/?demo` 1280+390 US/MX — name+logo on inv/sum/pcf/fw/cr covers, Clear → CO2Trace-only, oversized refused, EN↔ES, examples locked, no H-scroll, no console errors.

## 2026-11-20
- Board-pack uncertainty blurb under `#c-unc`: `uncBlurb` + Copy (`data-unc-copy` → `copyText`).
- Verify: CSP OK; scripts `node --check` OK; Playwright `/?demo` 1280+390 US/MX — blurb figures match KPIs, Copy toast EN↔ES, ≥44 px, examples locked, no H-scroll, no console errors.


## 2026-11-19
- Publish privacy/terms (P-20261117-3 legal wording): footer Company → Privacy / Terms (Privacidad / Términos); dropped `noindex` + draft banner; live EN+ES titles; Contact (not drafts) on terms.
- Verify: CSP OK; scripts `node --check` OK; Playwright `/?demo` + `/privacy.html` + `/terms.html` at 1280+390 — footer hrefs, no banner/noindex, titles clean, no H-scroll, no console errors.
- P-20261117-4 user ideas: `docs/user-ideas.md` (15 ideas); `#start` checklist + monthly `.ics`; Later backlog + P-20261119-1/2 proposals.
- Verify P-4: CSP OK; scripts `node --check` OK; Playwright `/?demo` 1280+390 US/MX — checklist + `.ics` EN↔ES, 12 events, progress persists, examples locked, no H-scroll, no console errors.
- One-page summary: `#repTypes` card `sum` + `sumHtml` (total, scopes, top 10, evidence %); print via `#repView`.
- Verify one-page: CSP OK; scripts OK; Playwright `/?demo` 1280+390 US/MX — card, A4 content, Print, EN↔ES, examples locked, no H-scroll, no console errors.
- Base-year % badge on Total KPI: `renderKpis` pill + “vs base year” subline via `chg`/`baseYear`/`baseTotal` (same as `#c-base`).
- Verify base-year badge: CSP OK; scripts OK; Playwright `/?demo` 1280+390 US/MX — `−4.3 %` pill matches `#c-base`, EN↔ES subline, examples locked, no H-scroll, no console errors.

## 2026-11-17
- Phone use part 1 (P-20261117-2): public pages at 360/390/430 — no sideways scroll, menu sheet, 44 px taps, safe-area, one-column stacks; `site.webmanifest` + theme-color; icons in `brand/`.
- Restored Plans (P-20261117-1): removed `no-plans` from `<html>`; section, nav/footer links and help-chat prices show again; amounts unchanged.
- Verify P-1: CSP OK; scripts `node --check` OK; Playwright `?demo` — 3 cards, US/MX prices, yearly = 10/12, stack at 390 px, help “precios” → three plans, no console errors.
- Verify P-2 part 1: CSP OK; scripts OK; Playwright 360/390/430 × `/` + `/?demo` — no H-scroll, menu Esc/button, stacks, ≥44 px taps, 16 px inputs, manifest/icons, no console errors.
- Phone use part 2 (P-20261117-2): app at 360–430 — ledger cards, contained table/traj/unc scroll, full-screen dialogs/viewer, chart tip + traj on tap, help pad, ≥44 px taps; fixed `.acct.db` width specificity.
- Verify P-2 part 2: CSP OK; scripts OK; Playwright 360/390/430 × `/?demo` — acceptance pass, no console errors.
- Bug sweep: Playwright 1280+390 × `/`, `/?demo`, `/inventory.html` — no console errors / failed requests; all `href="#…"` resolve; US↔MX (menu sheet on phone) OK. Fixes: sheet `.nav-tools` pills ≥44 px; region `data-es-title`; `#clearAll` `data-es`; method notes “Gantt” → Emissions by month. Left as-is: US-only goal labels (EN), social brand names, `inventory.html` draft (load-only, no rewrite).

- Verify bug sweep: CSP OK; scripts OK; Playwright 1280+390 × `/`, `/?demo`, `/inventory.html` — acceptance pass (nav-tools ≥44 px, region titles, Start blank ES, no Gantt); mp4 abort ignored (media absent).
- Missing pages part 1 (P-20261117-3): `#faq` (12 static Q&As), expanded `#support` (reply time + what to include), root `404.html` EN/ES; menu 04 + footer links. Privacy/terms left for part 2.
- Verify P-3 part 1: CSP OK; scripts OK; Playwright `/?demo` + `/404.html` + 390 px — FAQ 12 opens, support mailto/EN↔ES, menu/footer links, no H-scroll, no console errors.
- Missing pages part 2 (P-20261117-3): root `privacy.html` + `terms.html` drafts (EN/ES, draft banner, `noindex`, browser-local storage / no tracking / support@; unlinked). Linking stays AWAITING.
- Verify P-3 part 2: CSP OK; scripts OK; Playwright `/privacy.html` + `/terms.html` at 390 px — draft banner, noindex, EN+ES, home ≥44 px, no H-scroll, no console errors; index has zero privacy/terms links.
