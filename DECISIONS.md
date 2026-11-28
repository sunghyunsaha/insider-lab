# Decisions log

Every choice that could change a result, with the date and the reason. Changes to the
hypotheses or the config after 2026-11-25 are new trials and must be listed here.

| # | Date | Decision | Reason |
| --- | --- | --- | --- |
| D1 | 2026-11-25 | Build the medium architecture from the Phase 0 memo, starting with the historical backtest. | Saha accepted the memo's defaults. |
| D2 | 2026-11-25 | Main goal: research and career project first; real money only after the gate in POLICY.md. | Memo decision 1 and 2, defaults accepted. |
| D3 | 2026-11-25 | Weekly digest plus alerts, no daily brief, and no scheduled task until the backtest has been read. | Memo decision 3. The signal plays out over months, and a daily feed invites over-trading. |
| D4 | 2026-11-25 | Free price data first (Yahoo via yfinance, Stooq as fallback, Tiingo when a key is set). WRDS/CRSP replaces it if Yonsei offers access. | Memo decision 4. Known cost: delisted firms are mostly missing. |
| D5 | 2026-11-25 | Universe: officers and directors, price at least $5, purchase at least $25k, 20-day median dollar volume at least $1M, no funds, SPACs or BDCs. Market cap is not filtered directly because the free data has no point-in-time shares outstanding; dollar volume is the liquidity screen instead. | Memo decision 5, adapted to the data. |
| D6 | 2026-11-25 | Delisting return: 0% in the primary run, -30% as sensitivity (the memo proposed -30% as default). | Without delisting codes, mergers (usually at a premium) and failures cannot be told apart; -30% on every stopped series would bias the result down as surely as 0% biases it up. Both are reported. |
| D7 | 2026-11-25 | Entry at the close of the first trading day after FILING_DATE (lag 1), not on the filing day. | The data sets have the filing date but not the acceptance time; many filings arrive after the close. |
| D8 | 2026-11-25 | Holdout 2024-01-01 onwards stays locked in the first run. | Lets Saha read the in-sample result and freeze the plan before the one look at fresh data. |
| D9 | 2026-11-25 | Public repo; the ledger holds the system's claims only, never Saha's holdings. | Memo decision 8. |
| D10 | 2026-11-25 | Benchmark: SPY total return in USD as the proxy for TIGER S&P 500. TIGER's own fee and tracking difference are not modelled. | No free daily history of the TIGER ETF in this pipeline; both are unhedged S&P 500 exposure, so USD/KRW moves them together. |
| D11 | 2026-11-25 | SEC data is downloaded on Saha's own PC (`scripts/run_local.ps1`), not in GitHub Actions. | From two separate GitHub runners the SEC answered HTTP 403 "Request Rate Threshold Exceeded" on the first request: GitHub's shared addresses are refused. Not worked around. |
| D12 | 2026-11-25 | Price providers: Yahoo (yfinance) only by default, Tiingo when a key is set. Stooq dropped. Not an analysis parameter; logged because it changes which events have prices. | Stooq's CSV endpoint returned HTTP 404 on 2026-11-25. |
| D13 | 2026-11-26 | Price download paced (batches of 50, 10 s apart) with back-off on rate limits; rate-limited tickers are retried, not labelled missing; SPY is fetched first. Issuer tickers are cleaned ('(AIG)' -> 'AIG') and invalid ones dropped. No analysis parameter changed. | First local run: Yahoo rate-limited after about 2,900 of 7,844 tickers, SPY was among the failures, and some event tickers carried brackets or junk. |
| D14 | 2026-11-29 | First real in-sample run read (reports/REPORT.md, 2026-11-28): none of H1-H6 supported (Holm), H5 control passes, DSR 0.35, PBO 0.39. Per POLICY.md section 4 the gate to real money is not met; the signal stays paper-only. Holdout stays locked: it exists to confirm a pass, and nothing passed. | Pre-registered rule. Notes for later, not claims: H1's +2.3% a year over SPY is market beta (beta 1.21, CAPM alpha -0.7%); the 0% and -30% delisting runs are identical, which shows the Yahoo sample holds almost no stocks that stopped trading, i.e. it is close to survivors only; H4 points the opposite way to the hypothesis (purchases after a drop trailed, CAPM alpha -8.5%, t -2.4), which would need its own pre-registration and a fresh sample to test. |
