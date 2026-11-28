# insider-lab backtest report

Generated 2026-11-28 15:26 UTC from `reports/results/backtest.json`. Hypotheses registered
2026-11-25 (see HYPOTHESES.md). Everything below is research, not advice.

**Data:** REAL: SEC Insider Transactions Data Sets 2006q1 to 2026q3; daily prices for 3,883 tickers (yfinance 3,883); USD/KRW from FRED DEXKOUS. In-sample 2009-01-02 to 2023-12-29; 2024 onwards is held out and has not been looked at.

**Headline.** 0 of 5 confirmatory hypotheses survive Holm at 5% (none). Officer and director purchases (H1) earned +2.3% a year over SPY after modelled costs (t = 0.83). The best of 36 variants has an annualised information ratio of 0.27 against 0.36 expected from luck alone: **deflated Sharpe ratio 0.35** (0.95 needed), **probability of backtest overfitting 0.39**.

![Cumulative excess](figures/cumulative_excess.png)

## Pre-registered hypotheses (primary specification)

Lag 1 trading day after the filing date,
126-day hold, modelled costs (commission, FX, half-spread by liquidity). Effects are annualised
mean daily excess returns over SPY; "vs" rows are long-short differences between two legs.
Holm and Benjamini-Hochberg run over the five confirmatory hypotheses; H5 is a negative
control and passes when routine buyers show NO significant excess.

| Hypothesis | Events | Effect a year | t (HAC) | p Holm | Verdict |
| --- | --- | --- | --- | --- | --- |
| **H1** Open-market purchases by officers and directors beat the S&P 500 after costs. | 26418 | +2.3% | 0.83 | 0.816 | not supported |
| **H2** Opportunistic buyers beat routine buyers. | 5082 vs 1245 | +6.4% | 1.77 | 0.190 | not supported |
| **H3** Cluster purchases (3+ insiders in 30 days) beat single-insider purchases. | 7805 vs 12410 | +1.4% | 0.75 | 0.816 | not supported |
| **H4** Purchases after a 20%+ drop over 63 trading days beat other purchases. | 6311 vs 18932 | -4.2% | -1.11 | 0.980 | not supported |
| **H5** Negative control: routine buyers show no excess return over the S&P 500. | 1245 | -3.2% | -0.69 | n/a (control) | control passes |
| **H6** Purchases that raise the insider's holding by 10%+ beat smaller ones. | 14864 vs 11554 | +0.0% | 0.03 | 0.980 | not supported |

## Beta check (robustness, not a pre-registered test)

Excess over SPY can come from market exposure rather than information. A leg tilted
towards small, volatile stocks has a beta different from 1; the CAPM alpha removes that
part. Size, value and momentum are not removed yet (LIMITATIONS.md, item 7).

| Hypothesis | Effect a year | Beta to SPY | CAPM alpha a year | t (alpha) |
| --- | --- | --- | --- | --- |
| H1 | +2.3% | +0.21 | -0.7% | -0.30 |
| H2 | +6.4% | +0.01 | +6.3% | 1.75 |
| H3 | +1.4% | +0.06 | +0.5% | 0.30 |
| H4 | -4.2% | +0.29 | -8.5% | -2.42 |
| H5 | -3.2% | +0.23 | -6.5% | -1.49 |
| H6 | +0.0% | -0.03 | +0.4% | 0.39 |

## Overfitting diagnostics (all 36 leg x lag x horizon variants)

| Measure | Value |
| --- | --- |
| Best variant | `nodrop|lag1|h126` |
| Its annualised information ratio | 0.27 |
| Expected best from 36 skill-less variants | 0.36 |
| Deflated Sharpe ratio (raw trial count) | 0.351 |
| Effective independent trials (eigenvalue / average correlation) | 1.4 / 7.2 |
| Deflated Sharpe ratio (effective trials) | 0.826 |
| Probability of backtest overfitting (CSCV, 16 blocks) | 0.393 |
| Share of splits where the in-sample winner lost out of sample | 0.407 |
| Variants significant at 5%: naive / Holm / BH | 0 / 0 / 0 |

## Robustness (annualised effect, t-statistic in brackets)

Other specifications are counted as trials above; they cannot rescue a failed primary test.

| Specification | H1 | H2 | H3 | H4 | H5 | H6 |
| --- | --- | --- | --- | --- | --- | --- |
| lag1|h126|cost1x | +2.3% (0.8) | +6.4% (1.8) | +1.4% (0.8) | -4.2% (-1.1) | -3.2% (-0.7) | +0.0% (0.0) |
| lag1|h63|cost1x | +1.5% (0.5) | +4.5% (0.9) | +1.6% (0.7) | -10.9% (-2.2) | -2.4% (-0.4) | +0.0% (0.0) |
| lag2|h126|cost1x | +1.9% (0.7) | +6.0% (1.6) | +1.6% (0.9) | -4.0% (-1.1) | -3.4% (-0.7) | -0.8% (-0.6) |
| lag2|h63|cost1x | +0.7% (0.2) | +4.7% (1.0) | +1.5% (0.7) | -10.6% (-2.2) | -3.8% (-0.7) | -0.6% (-0.4) |
| primary|cost0x | +3.5% (1.3) | +6.4% (1.8) | +1.7% (0.9) | -3.7% (-1.0) | -1.9% (-0.4) | -0.0% (-0.0) |
| primary|cost2x | +1.1% (0.4) | +6.4% (1.8) | +1.1% (0.6) | -4.7% (-1.2) | -4.4% (-1.0) | +0.1% (0.1) |
| primary|delist-30% | +2.3% (0.8) | +6.4% (1.8) | +1.4% (0.8) | -4.2% (-1.1) | -3.2% (-0.7) | +0.0% (0.0) |

## Sub-periods (primary specification)

A hypothesis needs the same sign in at least three of the four periods (HYPOTHESES.md).

| Period | H1 | H2 | H3 | H4 | H5 | H6 |
| --- | --- | --- | --- | --- | --- | --- |
| 2009-2012 | +6.7% | +8.0% | +4.8% | -3.8% | +1.2% | -1.2% |
| 2013-2016 | +3.2% | -3.7% | +1.0% | -6.3% | +6.1% | +0.1% |
| 2017-2019 | -1.5% | +16.0% | -3.2% | -1.6% | -17.3% | -0.1% |
| 2020-2023 | -0.2% | +7.8% | +1.7% | -4.3% | -6.2% | +1.3% |

## In won: benchmark versus benchmark plus the H1 signal

Both legs are dollar assets, so USD/KRW (1318 to 1291 over
the window) moves them together. Over 15.0 years SPY returned
+13.7% a year in KRW and SPY plus the H1 excess
+14.8% a year, before Korean tax (see docs/TAX.md).

## Data funnel

| Step | Events left |
| --- | --- |
| purchase filings | 363,886 |
| officer or director | 292,522 |
| not 10b5 1 plan | 291,162 |
| price at least min | 202,633 |
| value at least min | 101,929 |
| not fund spac bdc | 96,313 |
| price population | 96,313 |
| price inside price calendar | 96,313 |
| price has prices | 57,324 |
| price ticker check passed | 48,610 |
| price liquid enough | 37,744 |
| in sample events | 26,418 |

## What this cannot tell you

See LIMITATIONS.md. The largest known bias: free price sources mostly lack delisted
companies, so events in firms that later failed are under-represented, which flatters
every leg. The holdout (2024 onwards) stays locked until DECISIONS.md records the decision
to open it.
