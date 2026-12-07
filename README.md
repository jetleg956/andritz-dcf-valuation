# ANDRITZ AG – DCF Valuation (Equity Research Project)

**Fair value per share: ~€87.8 vs. share price €82.40 (Nov 2026) → +6.5% upside → HOLD**

A fully linked Excel valuation of **ANDRITZ AG** (Vienna Stock Exchange, ATX: ANDR), the Graz-based supplier of plants and services for hydropower, pulp & paper, metals and environmental technology. Built from the company's FY2025 annual report and current market data.

📂 File: [`Andritz_DCF_Valuation.xlsx`](Andritz_DCF_Valuation.xlsx)

---

## Key results (base case)

| Output | Value |
|---|---|
| Enterprise value | €7.8bn |
| Equity value (EV + net cash − pensions) | €8.2bn |
| Value per share (today) | **€87.8** |
| Share price (Tradegate, ~20 Nov 2026) | €82.40 |
| Upside | +6.5% → **HOLD** (BUY > +10%) |
| WACC / terminal growth | 8.4% / 2.0% |
| Implied EV/EBITDA 2025A | 9.5x |
| Terminal value share of EV | 75% |

**Sensitivity:** value per share ranges from **€69 to €124** across WACC ±1pp and terminal growth 1–3%. The result is most sensitive to WACC, which is typical for a long-duration industrial cash-flow profile.

## Investment thesis

1. **Growth is returning.** Order intake rose 7.6% to €8.9bn in 2025, book-to-bill was 1.13x and the backlog reached a record €10.5bn. Revenue grew again in Q4 2025.
2. **Margins held up.** The comparable EBITA margin stayed at 8.9% even though revenue fell 5%. Service business and better project execution drove this.
3. **The balance sheet is strong.** Net liquidity of €713m funds the dividend (€2.70), bolt-on M&A and a 2% share buyback (Dec 2026 – Jun 2027).

**Key risks:** cyclical Pulp & Paper and Metals end-markets, euro strength (FX translation), restructuring costs and execution risk on large projects.

## Model structure

| Sheet | Content |
|---|---|
| `Summary` | Key outputs, recommendation, investment thesis |
| `Historicals` | 2021–2025 P&L, cash flow and balance-sheet items plus derived ratios (margins, capex %, NWC %, FCF conversion, book-to-bill) |
| `Assumptions` | Market data, CAPM/WACC inputs, EV-to-equity bridge and forecast drivers, each with its rationale and source |
| `DCF` | 2026E–2030E unlevered FCF → PV → terminal value → equity value → value per share, rolled forward to today |
| `Sensitivity` | WACC × terminal growth grid. Every cell recomputes the full DCF and is colour-coded against the share price |

## Methodology

- **Revenue 2026E:** midpoint of company guidance (€8.0–8.3bn, +3.4%). Growth then fades from 5% to 3.5%.
- **EBITA margin:** 8.7% rising to 9.0%, in line with guidance of 8.7–9.1% and the mid-term target of above 9%.
- **UFCF** = EBIT × (1 − t) + D&A − capex − Δ operating NWC. Drivers are anchored on 2021–25 history.
- **WACC (CAPM):** risk-free rate 3.4% (10y Bund, Nov 2026), ERP 5.5%, beta 1.0, pre-tax cost of debt 4.0%, tax rate 24%, market-value weights.
- **Terminal value:** Gordon growth model at 2.0%.
- **Equity bridge:** EV + net liquidity (€713m) − pension provisions (€315m). Value at 1 Jan 2026 is rolled forward at the cost of equity, less the €2.70 dividend paid.

## Formatting conventions (banking standard)

Blue = hardcoded input (each has its source in a cell comment) · black = formula · green = link to another sheet · yellow = key lever. There are no hardcoded numbers inside formulas.

## Sources

- ANDRITZ Annual Financial Report 2025 and FY2025 results release (5 Mar 2026) – andritz.com/investors
- Deutsche Bundesbank, daily yields of German federal securities (Nov 2026)
- Share price: Tradegate via t-online.de (Nov 2026)

## What I would add next

- A trading-comparables cross-check against Valmet, Voith, Metso and GE Vernova Hydro, using Bloomberg/Refinitiv multiples
- Segment-level revenue build (Pulp & Paper, Metals, Hydro, Environment & Energy)
- A scenario switch for a hydropower order boom vs. a pulp downturn

---
*Student portfolio project – not investment advice. Assumptions are my own; the market data should be refreshed before use.*
