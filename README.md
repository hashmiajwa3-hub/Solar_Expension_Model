# Solar PV Expansion: Capital Budgeting Model (University of Sargodha)

An Excel financial model and management dashboard that appraises a proposed expansion of the University of Sargodha's existing ~2.6 MW rooftop solar plant. Built as an academic project in corporate financial modelling, investment appraisal and risk analysis.

> **Note:** This is a student project. Only a few inputs are real (see [Data sources](#data-sources)). Most figures are labelled assumptions and should be replaced with university data before any real decision.

## Problem

Should the university invest more capital in solar? If so, how big should the expansion be, how should it be financed, and how sensitive is the decision to uncertain inputs such as tariffs, costs and sunshine?

## Base-case results

| Measure | Result |
|---|---|
| Proposed expansion | 1,213 kWp (limited by roof area) |
| Project cost | Rs 140.2 million |
| NPV at 14% | Rs 113.1 million |
| IRR / MIRR | 25.0% / 15.3% |
| Simple / discounted payback | 4.2 / 6.5 years |
| Profitability index | 1.81x |
| Expected NPV (30/50/20 scenarios) | Rs 117.1 million |
| Probability of negative NPV | 30% |
| Best financing | Bank loan (70%), minimum DSCR 1.37x |

**Recommendation:** expand in phases. NPV is positive in the Base and Optimistic cases but negative in the Conservative case (Rs -29 million).

## Repository contents

| File | Description |
|---|---|
| `UoS_Solar_Simple_Model.xlsx` | The Excel model (9 sheets, formula-driven) |
| `UoS_Solar_Model_Report.docx` | Model documentation and management report |
| `UoS_Solar_Dashboard.html` | Interactive dashboard (open in any browser) |

## Model structure

`Assumptions` → `Sizing` → `CashFlow` → `Returns` → `Financing` → `Scenarios` → `Risk` → `Summary` (plus a `ReadMe` sheet).

- **Assumptions:** all inputs with Conservative / Base / Optimistic values; scenario selector in cell `E3`.
- **Sizing:** capacity limited by target solar share of demand and roof area.
- **CashFlow:** 25-year incremental cash flows (savings, export income, O&M, inverter replacement).
- **Returns:** NPV, IRR, MIRR, payback, discounted payback, profitability index, levelised cost, break-even cost and tariff.
- **Financing:** self-finance vs bank loan vs lease, with DSCR and affordability test.
- **Scenarios:** sensitivity table, tornado chart, probability-weighted expected NPV.
- **Risk:** register scored by likelihood × impact.
- **Summary:** KPIs with traffic lights, recommendation and 7 integrity checks.

## Method in brief

- **Incremental analysis:** only the new expansion counts. The existing plant and its historic cost are sunk.
- **Savings** = self-consumed kWh × avoided variable tariff. Fixed charges are the same with or without solar.
- **Exports** earn the net-billing rate (Rs 8.13/kWh), not the retail tariff.
- **Discount rate** = SBP policy rate (12%) + 2% risk premium = 14%. No tax, because the university is public.
- **Profitability vs affordability** are judged separately.

## How to use

1. Open `UoS_Solar_Simple_Model.xlsx` in Excel (2016 or later).
2. Replace the yellow cells on the `Assumptions` sheet with real data (bills, quotes, roof surveys).
3. Pick a scenario in `Assumptions!E3` and read the `Summary` sheet.
4. Open `UoS_Solar_Dashboard.html` for an interactive view with sliders.

Colour code: blue = input, black = formula, green = link to another sheet, yellow fill = assumed value.

## Data sources

**Real:**
- Existing capacity of about 2.6 MW (University of Sargodha website)
- SBP policy rate of 12% (State Bank of Pakistan, 26 Oct 2026)
- Net-billing export rate of Rs 8.13/kWh (news report, not checked against the regulator notification)

**Assumed:** campus demand and capacity split, roof area, tariff components, cost per kWp, solar yield, loan and lease terms, liquidity, scenario probabilities and risk scores.

## Limitations

- No UoS bills, load profile, roof survey or vendor quotations were available.
- Self-consumption is a single ratio, not an hourly simulation.
- Annual time steps; no Monte Carlo simulation.
- 25-year tariff growth is highly uncertain, and scenario probabilities are subjective.
- Batteries, grants, carbon credits and exchange-rate effects are not modelled.

## Technical notes

- Uses only Excel 2016-compatible functions (`NPV`, `IRR`, `MIRR`, `PMT`, `INDEX`, `MATCH`, `SUMPRODUCT`, `CHOOSE`).
- Sensitivity uses formula rows instead of Data Tables, so results are always current.
- No macros and no external links.

## Skills demonstrated

Capital budgeting, incremental cash-flow analysis, financing comparison (DSCR), sensitivity and scenario analysis, risk registers, financial model documentation and dashboarding.

## License

Add a licence of your choice (for example MIT) before publishing.
