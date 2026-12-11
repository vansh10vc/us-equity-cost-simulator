# Cross-Border US Equity Cost, Remittance & Breakeven Simulator

[![Live Demo](https://img.shields.io/badge/Live-GitHub%20Pages-c15f3c?style=flat-square)](https://vansh10vc.github.io/us-equity-cost-simulator/)
[![Jurisdiction](https://img.shields.io/badge/India%20LRS-IT%20Act%202025-47699c?style=flat-square)](#regulatory--tax-modeling)
[![Solver](https://img.shields.io/badge/Solver-60--Iter%20Bisection-55703a?style=flat-square)](#exact-math-engine)
[![License: MIT](https://img.shields.io/badge/License-MIT-9b6a10?style=flat-square)](LICENSE)

An interactive, client-side **India-to-US equity cost, remittance, and post-tax breakeven simulator** built for everyday cross-border portfolio decisions under **RBI LRS** and **Income Tax Act 2025** rules. Instead of ignoring FX spreads, forex GST slabs, minimum order commissions, U.S. regulatory fees, and capital-gains taxes, it models the complete INR → USD → US Equities → INR round-trip and solves for the **exact pre-tax and post-tax equity return required to break even in INR**.

**[Open Live Simulator →](https://vansh10vc.github.io/us-equity-cost-simulator/)**

---

## Round-Trip Money Flow

```mermaid
flowchart LR
    INR["Indian Bank Account<br/>INR Permanent Debit + LRS TCS"] -->|"Entry Spot + Bank FX Spread<br/>Wire Fee + 18% GST + Rule 32(2)(b) GST"| USD["US Broker Wallet (USD)"]
    USD -->|"Buy Orders · max(min $, fee %) + 18% GST<br/>+ U.S. CAT Fee ($0.000003/sh)"| EQ["US Equities & ETFs"]
    EQ -->|"Sell Orders · Broker + 18% GST<br/>SEC · FINRA TAF · CAT"| EXIT["Net USD Proceeds + Idle Cash"]
    EXIT -->|"Exit Spot - Inward FX Spread<br/>Inward Fee + GST · Indian Cap Gains Tax"| BACK["Final Net INR in Bank"]
```

---

## Key Capabilities

| Module | What It Models |
| :--- | :--- |
| **US Wallet & LRS Funding** | USD remittance sizing (`$250`–`$250k` / quick presets), **5 bank remittance profiles** (`tiered_standard`, `tiered_card`, `pct_low`, `flat_1000`, `flat_corresp`) plus full `Custom` outward/inward fee and FX spread overrides, Entry/Exit `USD/INR` spot sliders, and prior-FY LRS tracking |
| **Stock & Multi-Order Builder** | Quick-add chips (`AAPL`, `MSFT`, `NVDA`, `GOOGL`, `AMZN`, `VOO`) + custom tickers, `1–10` buy/sell tranche splitting with per-tranche USD editing, configurable broker `%` and minimum fee (`+ 18% GST`), and a **45-iteration Auto-Split Wallet** solver that reserves exact buy fees |
| **Regulatory & Cliff Alerts** | Real-time advisories for over-allocated wallets, `$500` tiered wire-fee cliffs, `< $1,000` broker deposit minimums, **RBI FEMA 9(R)/2015-RB** 180-day idle-cash window, **₹10L LRS 20% TCS cliff**, **₹20L Schedule FA** disclosure threshold, and **$60,000 U.S. Estate Tax** cliff |
| **3 Analytical Views** | **1. Rupee & Dollar Ledger** (3-step outward, buy, and breakeven-exit accounting) · **2. What-If Return & Visuals** (`-50%` to `+150%` return slider, stacked friction bar, 5-stage waterfall) · **3. FX & Order Sensitivity** (single-order vs. split-order drag + 6-scenario Exit FX breakeven table) |
| **One-Click Scenarios & Theme** | Instant presets for *Small Monthly SIP* (`$250`), *Lump Sum Remittance* (`$10,000` LTCG), *High-Fee Comparison*, and *Demo defaults*, plus persisted Light/Dark mode (`xb-theme` in `localStorage`) |

---

## Exact Math & Regulatory Engine

- **CGST Rule 32(2)(b) Forex Conversion GST** (`calcForexGST(aceINR)`):
  - `≤ ₹1,00,000`: $\max(₹45,\ 0.18\% \times \text{ACE})$
  - `₹1,00,001 – ₹10,00,000`: $₹180 + 0.09\% \times (\text{ACE} - ₹1,00,000)$
  - `> ₹10,00,000`: $\min(₹10,800,\ ₹990 + 0.018\% \times (\text{ACE} - ₹10,00,000))$
- **Section 394(1) LRS TCS**: `0%` up to `₹10,00,000` aggregate FY outward remittance; `20%` on incremental excess above `₹10L` (tracked separately from permanent bank debit as refundable/adjustable ITR credit).
- **Indian Capital Gains Tax (IT Act 2025)**:
  - **STCG (`≤ 24 months`)**: Slab presets (`0%`, `5.2%`, `10.4%`, `15.6%`, `20.8%`, `31.2%` incl. 4% cess) or custom rate.
  - **LTCG (`> 24 months`)**: `12.5% + 4% Health & Education Cess = 13.0%`.
  - Capital gain computed in INR as $(\text{Net Sell Proceeds}_{\text{USD}} \times \text{FX}_{\text{exit}}) - (\text{Buy Cost incl. Buy Fees}_{\text{USD}} \times \text{FX}_{\text{entry}})$.
- **U.S. Regulatory Fees (`ceilCent`)**:
  - **CAT Fee** (buy & sell): `$0.000003` per share (same-day aggregated or per-order toggle).
  - **SEC Fee** (sell): `$0.0000206` per dollar of gross sale.
  - **FINRA TAF** (sell, toggleable): `$0.000195` per share, capped at `$9.79` per order/day.
- **60-Iteration Bisection Breakeven Solver** (`solveBreakeven`): Converges over `[-99%, +5000%]` until `finalNetInrAfterTax == permanentBankDebitINR` (post-tax) or `netInrCreditedToBank == permanentBankDebitINR` (pre-tax).

---

## Getting Started

### Online
Open **[vansh10vc.github.io/us-equity-cost-simulator](https://vansh10vc.github.io/us-equity-cost-simulator/)** directly in your browser.

### Local
```bash
git clone https://github.com/vansh10vc/us-equity-cost-simulator.git
cd us-equity-cost-simulator
```
Open [`index.html`](index.html) in any browser.

---

## Disclaimer

> Educational estimator only — not tax, legal, or investment advice. Default figures (`$1,000` wallet, `₹100/$` demo spot, round fee levels, and illustrative stock prices) are placeholders; replace them with your own bank, broker, and market numbers and verify current regulations before transacting.

## License

Released under the [MIT License](LICENSE).
