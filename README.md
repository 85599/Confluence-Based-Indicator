# M·Alpha Confluence Indicator — Signal Audit

**Every number on this page is copied off the indicator's own scoreboard. There is no accuracy percentage claim here.**

[📊 **Open the interactive signal audit →**](https://85599.github.io/Confluence-Based-Indicator/)
· change the exit rule, watch the expectancy change with it.

![TradingView](https://img.shields.io/badge/TradingView-@khushaljain023-1f1f1f?logo=tradingview&logoColor=32a9ee)
![Markets](https://img.shields.io/badge/NSE%20·%20MCX%20·%20Crypto-4%20profiles-b8235c)
![Signals](https://img.shields.io/badge/372%20signals%20measured-2026--11--26-3fb950)
![Pine](https://img.shields.io/badge/Pine%20Script-v6%20·%20closed--bar%20only-58a6ff)
![License](https://img.shields.io/badge/License-Proprietary-8b949e)

Follow the builds: [TradingView @khushaljain023](https://in.tradingview.com/u/khushaljain023/) · [GitHub @85599](https://github.com/85599)

---

## The measured numbers

Captured 2026-11-26 11:00 IST straight from the rolling scoreboard the indicator draws on the chart. Each figure is **cumulative** — "≥1R 45%" means 45% of the last 88 signals traded at least one risk-unit before the stop. The stop column is the exact complement, which is how you can sanity-check the table.

| Market · TF · Exchange | n | ≥1R | ≥2R | ≥3R | Stop <1R |
|---|---|---|---|---|---|
| Nifty 50 Index · 5m · NSE | 88 | 45% | 32% | 17% | 55% |
| Crude Oil Futures · 5m · MCX | 96 | 50% | 25% | 11% | 50% |
| Natural Gas Futures · 15m · MCX | 88 | 51% | 27% | 14% | 49% |
| BTC/USD · 5m · CRYPTO | 100 | 39% | 24% | 16% | 61% |

**So: a 39–51% hit rate at 1R, not 80%.** A ~45% hit rate is not a weakness — it is a completely normal number for a trend-continuation system. What matters is what the ladder does to expectancy:

| Exit rule | Pooled expectancy (372 signals) |
|---|---|
| Take profit at 1R, stop at 1R | **−0.08R** — bleeds |
| Take profit at 3R, stop at 1R | **−0.11R** — bleeds |
| Breakeven at +1R, runner to 3R | **+0.14R** — edge |
| Breakeven at +1R, bank 1R at +2R | **+0.02R** — flat |

That table is the honest pitch. **Fixed take-profit rules lose on this data; the edge comes from managing the 1R/2R/3R ladder.** Which is exactly why the lifetime plan ships with 1-on-1 exit-management training instead of just a script.

Full caveats — sample size, confidence intervals, costs, slippage, regime — are on the [audit page](https://85599.github.io/Confluence-Based-Indicator/). Read them before spending anything.

---

## What it draws

<p align="center">
  <img src="assets/audit-nifty-5m.jpeg" alt="Nifty 50 5m chart with entry, stop and 1R/2R/3R ladder" width="860"/>
</p>

| Element | Purpose |
|---|---|
| **Entry line** | Signal fires on the **closed bar** — no repaint, no lookahead |
| **Stop line** | Defines 1R. Every level below is measured from it |
| **1R / 2R / 3R ladder** | The exit plan, on-screen instead of in your head |
| **Scoreboard labels** | Its own rolling hit rates — the source of the table above |
| **Confluence gate** | ADX strength, DI+/DI− agreement, RSI regime, India-VIX overlay |

Fake-signal suppression is the design priority, not a feature: a flip only counts if the close clears the level by a set ATR multiple, so wick-only reversals are refused rather than silently hidden.

**Coverage:** NSE equities and indices · MCX energy (Crude, Natural Gas) · crypto pairs.

---

## Access

| Plan | Price | Pine source | Support |
|---|---|---|---|
| **Annual** | ₹15,000 / year | ✗ | Standard |
| **Lifetime** | ₹20,000 one-time | ✓ yours to keep | 1-on-1 setup **+ exit-management training** |

[**→ WhatsApp: +91 99827 95020**](https://wa.me/919982795020?text=Hi%20Khushal%2C%20I%20read%20the%20signal%20audit%20README)

---

## ⚠️ Disclaimer

This repository documents an analytical charting tool. Nothing here is investment advice, a recommendation, or a guarantee of returns, and no part of it is intended to induce anyone to trade. Trading equities, derivatives, commodities and crypto carries real risk of loss of capital. The signal statistics above describe a measured sample and do not predict future results. Expectancy figures are **modelled arithmetic** on those statistics, not audited performance. I am not a SEBI-registered investment adviser and do not claim to be.

**License:** proprietary, all rights reserved — see [LICENSE](LICENSE). Redistribution of the Pine source is prohibited. *Indicators don't make money; the management rule behind them does.*
