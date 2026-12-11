# REA Group Limited (REA.AX) - international growth candidate

Country AU, currency AUD, sector Online classifieds (property). Benchmark EFG/EEM 50/50 (USD), home index ^AXJO (local). Numbers from `python -m research.candidates.intl_growth --ticker REA.AX --write`; JSON `reports/candidates/REA_AX.json`. In-sample 2010-2017, out-of-sample (OOS) 2018-01 to 2026-11.

**Thesis.** Australia's dominant online property-listings marketplace (realestate.com.au), majority-owned by News Corp: a network business with pricing power that grows with listing 'depth' fees more than with housing volumes.

**Return drivers.** Annual price rises on premium listings, depth penetration, adjacent mortgage and data products; earnings growth in the low teens; expensive multiple.

| USD, monthly | In-sample | OOS | Benchmark OOS |
|---|---|---|---|
| CAGR | 29.3% | 8.1% | 5.4% |
| Sharpe vs BIL | 0.96 | 0.32 | 0.25 |
| Information ratio (t) | 0.89 (2.5) | 0.24 (0.7) | - |
| Alpha (t) | 24.1% (2.5) | 5.9% (0.7) | - |
| Max drawdown | -33% | -41% | -33% |
| Deflated Sharpe (N=31) | 0.73 | 0.13 | - |
| Local: Sharpe / IR vs home index | 1.03 / 1.18 | 0.40 / 0.38 | - |

Method s8 drop rule 2 (OOS Sharpe below benchmark and OOS IR < 0): **not triggered**.

**Fundamentals** (yfinance current statements (fundamentals not point-in-time); **flagged**). Latest fiscal year 2026-06-30: 3-year revenue CAGR 13.0%, net-income CAGR 15.7%, operating margin 48.6%, ROIC 42.3%, FCF yield n/a, trailing P/E 37.3 (0.56x its 5-year median). In-sample fundamental score 0.68 (rank 2 of 31 by composite). 49% operating margin, ROIC above 40%, net cash; trailing P/E around 40, below its own 5-year median.

**Currency.** OOS the stock made 10.1%/yr in AUD, the currency -1.8%/yr, so 8.1%/yr in USD; FX was 25% of the USD return variance. A monthly CIP hedge (cost 0.17%/yr incl. 5 bp per roll) would have returned 10.8%/yr (+2.6% vs unhedged; vol 28% vs 32%). Forward: PPP implies +0.0%/yr for the AUD, UIP -0.7%/yr, the 10-year trend -1.1%/yr. The AUD is a risk-on, commodity currency: FX was a quarter of USD variance and fell with stocks in 2020 and 2022, which weakens it as a diversifier.

**Expected 7-year return (USD).** CAPM global 9.7%, CAPM local via PPP 10.2%, DCF implied 10.6%, Grinold-Kroner 12.2% (target P/E 24.0). Consensus (median) **10.4%** USD / 10.4% local; with UIP FX 9.6%, with trend FX 9.2%. Monte Carlo (drift set to consensus) 5-95%: -6.9% to 30.4%/yr; historical-drift median 17.8%. 

**Stress (USD, stock / benchmark).** GFC -64% / -58%; taper 2013 1% / -7%; Covid -38% / -18%; 2022 -35% / -30%; strong-USD months (30) -5.5% / -6.7% per month; 2014-15 USD rally -12% / -3%; 2021-22 -40% / -33%.

**Technicals.** No technical signal survived the pre-registered OOS test for this type (research/plan/shortlist.md), so none is used here.

**Risks.** Australian housing cycle and listing volumes; competition from Domain (now owned by CoStar); News Corp control (about 61%); valuation if growth slows; AUD weakness in risk-off episodes.

**Verdict.** Not recommended. OOS Sharpe 0.34 and IR 0.24 (t 0.7) are barely above the benchmark's 0.27, and the Covid drawdown was twice the benchmark's; a high-quality business whose price already reflects it (forward about 10% a year in USD).

> **How to explain this pick.** Since 2018 REA Group returned 8.1% a year in dollars with a worst fall of -41%, against 5.4% a year for the international-growth benchmark (risk-adjusted: Sharpe 0.32 vs 0.25). The AUD cost 1.8% a year against the dollar, so the local-currency return was 10.1%; hedging the currency each month would have raised the dollar return by 2.6% a year. Looking forward, the middle of our model estimates is about 10% a year in dollars over 7 years, with a wide 5-95% range of -7% to 30% a year.

Data notes: AUD 3M: AU_3M (yields.csv), previous month; home index is a Yahoo price index (no dividends): local IR/alpha are flattered by about its dividend yield; no ADR/US listing on disk to cross-check the USD series; fundamentals: yfinance current statements (fundamentals not point-in-time); traded value (Yahoo volume x USD adj. close): 32M USD/day last 252 days; 10M at 2017-12-31.
