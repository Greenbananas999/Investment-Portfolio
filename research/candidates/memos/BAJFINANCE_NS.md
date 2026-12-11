# Bajaj Finance Limited (BAJFINANCE.NS) - international growth candidate

Country IN, currency INR, sector Consumer finance (NBFC). Benchmark EFG/EEM 50/50 (USD), home index ^NSEI (local). Numbers from `python -m research.candidates.intl_growth --ticker BAJFINANCE.NS --write`; JSON `reports/candidates/BAJFINANCE_NS.json`. In-sample 2010-2017, out-of-sample (OOS) 2018-01 to 2026-11.

**Thesis.** India's largest retail non-bank lender (consumer durables, personal, SME and mortgage loans): a direct play on Indian consumer-credit growth.

**Return drivers.** Loan-book growth of 25%+ a year, net interest margin, credit costs and the Indian equity multiple; ROE in the high teens.

| USD, monthly | In-sample | OOS | Benchmark OOS |
|---|---|---|---|
| CAGR | 59.8% | 18.2% | 5.4% |
| Sharpe vs BIL | 1.39 | 0.55 | 0.25 |
| Information ratio (t) | 1.37 (3.9) | 0.49 (1.5) | - |
| Alpha (t) | 47.9% (3.8) | 20.0% (1.5) | - |
| Max drawdown | -41% | -58% | -33% |
| Deflated Sharpe (N=31) | 0.97 | 0.33 | - |
| Local: Sharpe / IR vs home index | 1.45 / 1.67 | 0.59 / 0.56 | - |

Method s8 drop rule 2 (OOS Sharpe below benchmark and OOS IR < 0): **not triggered**.

**Fundamentals** (yfinance current statements (fundamentals not point-in-time); **flagged**). Latest fiscal year 2026-03-31: 3-year revenue CAGR 22.6%, net-income CAGR 18.2%, operating margin n/a, ROE 16.7%, FCF yield -9.8%, trailing P/E 35.7 (1.00x its 5-year median). In-sample fundamental score 0.56 (rank 6 of 31 by composite). Revenue CAGR 23%, ROE about 17%; free cash flow is negative by construction (loan growth), so the DCF is left out.

**Currency.** OOS the stock made 23.3%/yr in INR, the currency -4.1%/yr, so 18.2%/yr in USD; FX was 9% of the USD return variance. A monthly CIP hedge (cost 3.26%/yr incl. 5 bp per roll) would have returned 20.3%/yr (+2.1% vs unhedged; vol 41% vs 43%). Forward: PPP implies -1.4%/yr for the INR, UIP -1.6%/yr, the 10-year trend -3.1%/yr. The largest FX drag of the eight: Indian rates above US rates make the hedge expensive, yet the rupee fell by more than the carry in this window.

**Expected 7-year return (USD).** CAPM global 10.1%, CAPM local via PPP 12.9%, DCF implied n/a, Grinold-Kroner 11.3% (target P/E 20.0). Consensus (median) **11.3%** USD / 12.9% local; with UIP FX 11.1%, with trend FX 9.5%. Monte Carlo (drift set to consensus) 5-95%: -11.5% to 39.5%/yr; historical-drift median 36.5%. DCF not applied: lender (NBFC) (free cash flow not meaningful).

**Stress (USD, stock / benchmark).** GFC -87% / -58%; taper 2013 -32% / -7%; Covid -52% / -18%; 2022 -7% / -30%; strong-USD months (30) -4.3% / -6.7% per month; 2014-15 USD rally 93% / -3%; 2021-22 16% / -33%.

**Technicals.** No technical signal survived the pre-registered OOS test for this type (research/plan/shortlist.md), so none is used here.

**Risks.** INR depreciation; the credit cycle (the 2018 IL&FS shadow-bank crisis and Covid hit NBFCs hardest: -52% in Q1 2020 in USD); RBI regulation (2023 lending curbs); succession; high valuation.

**Verdict.** Possible, not first choice. OOS Sharpe 0.51 and IR 0.43 (t 1.3, deflated Sharpe 0.28) are positive but statistically weak, with a -58% drawdown and the worst Covid and taper stress of the eight; forward about 11% a year in USD.

> **How to explain this pick.** Since 2018 Bajaj Finance returned 18.2% a year in dollars with a worst fall of -58%, against 5.4% a year for the international-growth benchmark (risk-adjusted: Sharpe 0.55 vs 0.25). The INR cost 4.1% a year against the dollar, so the local-currency return was 23.3%; hedging the currency each month would have raised the dollar return by 2.1% a year. Looking forward, the middle of our model estimates is about 11% a year in dollars over 7 years, with a wide 5-95% range of -11% to 39% a year.

Data notes: INR 3M rate: OECD IN_3M from 2011-12; flat 5.61% before - approximate in 2010-2011; home index is a Yahoo price index (no dividends): local IR/alpha are flattered by about its dividend yield; no ADR/US listing on disk to cross-check the USD series; financial: ROE used, net debt/EBITDA skipped; fundamentals: yfinance current statements (fundamentals not point-in-time); traded value (Yahoo volume x USD adj. close): 88M USD/day last 252 days; 23M at 2017-12-31.
