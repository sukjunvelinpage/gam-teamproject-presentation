# Trump 1.0 Trade Tweets & Global Asset Reactions

**Asset-level reactions and their duration on days with trade-escalating tweets**  
*글로벌금융자산관리 1조 — 트럼프 1기 무역 트윗과 글로벌 자산 반응*

**Team 1:** Sukjun Kang · Gwanghyun Yoo · Wangryun Jeon · Chinh Nguyen

---

## Research Question & Key Findings

> *Did Trump's first-term trade tweets move markets the way enacted tariffs do? The broad U.S. equity index reversed its dip, while reactions concentrated in China-exposed assets, U.S. Treasury yields, and the yuan.*

Using **1,007 U.S. trading days** across Donald Trump's first presidential term (January 20, 2017 – January 20, 2021) and **792 context-classified trade tweets** (out of 26,239 total first-term tweets from the Trump Twitter Archive), we compare negative-only trade-tweet days against control days with no trade-related tweets via Welch's $t$-test across four horizons (`Day T`, `Day T+1`, `CAR[0,+1]`, `CAR[0,+2]`).

| Asset / Horizon | Mean Gap vs. Control | Welch $p$ | Robustness & Notes |
| :--- | :---: | :---: | :--- |
| **S&P 500** (`Day T` → `Day T+1` → `CAR[0,+1]`) | `−0.25%p` → `+0.26%p` → `+0.01%p` | `0.030` / `0.019` / `0.961` | Same-day dip offset the next trading day |
| **VIX** (`Day T`, Negative-only / Noise-only) | `+2.97%p` / `+2.36%p` | `0.004` / `0.008` | Spiked even on noise-only days (simultaneous anxiety) |
| **Boeing (`BA`)** (`Day T`) | `−0.79%p` | `0.002` | Survives same-month FE & market-beta adjustment (`−0.47%p`, `p = 0.010`) |
| **Apple (`AAPL`) / Semis (`SOXX`)** (`Day T`) | `−0.48%p` / `−0.43%p` | `0.015` / `0.016` | Weaken after beta adjustment (`p = 0.159` / `p = 0.238`) |
| **10Y Treasury Yield (`^TNX`)** (`Day T`) | `−1.25 bp` (`−0.74%p` rel.) | `0.003` (`0.009`) | Survives same-month FE, COVID exclusion, and circular-shift placebo |
| **USD/CNY (`CNY=X`)** (`Day T` → `CAR[0,+1]` → `CAR[0,+2]`) | `+0.06%p` → `+0.10%p` → `+0.15%p` | `0.017` / `0.009` / `0.001` | Weakens under same-month comparison (`p = 0.472`) |
| **Korea Market Appendix** (`KOSPI`, `SEC`, `HYNIX`, `HMC`, `POSCO`, `EWY`, `KRW`) | `0 / 140` BH-adjusted tests | — | Limited recurring daily spillover; sharper moves on major tariff announcements |

---

## Data & Methodology

1. **Tweet Classification (`data/trade_tweets_792.csv`)**
   - Source: Trump Twitter Archive (26,239 first-term tweets, Jan 20, 2017 – Jan 20, 2021).
   - **792 trade-related tweets** coded by what each tweet signaled for trade-policy uncertainty:
     - **Positive (`193`)**: talks ease, tariffs postponed, deal progress.
     - **Negative (`309`)**: tariff threats, hard-line trade stance maintained.
     - **Noise (`290`)**: keyword match without trade-policy content (e.g., unrelated mentions).
2. **New York Trading-Day Alignment (`data/trump_market_analysis_input.csv`)**
   - All timestamps converted to `America/New_York` (ET). Tweets posted after `16:00 ET` or on weekends/holidays map to the next U.S. trading day (`T+1`) to prevent look-ahead bias.
   - Daily market data for 16 indicators retrieved via Yahoo Finance (`yfinance`) across 1,007 U.S. trading days.
3. **Statistical Testing & Robustness**
   - Welch's unequal-variance $t$-test comparing event groups against control days without trade tweets (`656` days).
   - Robustness checks: month fixed effects, pre-2020 & COVID-crash exclusion, volatility standardization, Mann-Whitney $U$, Benjamini–Hochberg FDR (`64` tests per comparison; `5`-asset core hypothesis family), `1,000`-draw within-month & circular-shift placebo checks, fixed/rolling market-beta adjustment, and Newey-West HAC lag regressions.
4. **Motivating Case & Appendix Datasets**
   - `data/tariff_2025_04_prices.csv`: April 2–7, 2025 reciprocal tariff announcement comparison (`^GSPC`, `AAPL`, `^KS11`, `005930.KS`, `000660.KS`).
   - `data/korea_market_data.csv`: Korean market closing series (`2016-12` to `2021-02`) aligned to the first KRX session following U.S. trading day `T`.

---

## Repository Structure

```text
├── data/
│   ├── trump_market_analysis_input.csv                # 1,007 US trading days × 16 market indicators + Merged_* event flags
│   ├── trade_tweets_792.csv                           # 792 classified trade-related tweets (193 Positive / 309 Negative / 290 Noise)
│   ├── trump_omission_candidates_138_classified.csv   # 138 additional scope-checked tweets merged into Merged_* variables
│   ├── korea_market_data.csv                          # KRX & KRW/EWY series for the Korea spillover appendix
│   └── tariff_2025_04_prices.csv                      # April 2–7, 2025 reciprocal tariff comparison closes
├── docs/
│   ├── reanalysis_2026-11-10/                         # Full t-test, COVID/FE robustness, BH multiple-testing, placebo, mixed-day tables
│   ├── korea_spillover_2026-11-11/                    # Korea spillover test & event snapshot tables
│   └── qa_2026-11-27/                                 # Beta-adjusted market model, Newey-West lag, TNX bp, circular placebo tables
├── presentation_charts/                               # High-resolution (300 DPI) slide charts used in the deck
├── scripts/                                           # Reproducible statistical checks & chart generation scripts
└── requirements.txt
```

---

## Reproducibility

Install dependencies (Python 3.10+):

```bash
pip install -r requirements.txt
```

Re-run the empirical tests and robustness tables:

```bash
python scripts/reanalysis_merged_omissions.py
python scripts/multiple_testing_placebo.py
python scripts/mixed_day_robustness.py
python scripts/korea_spillover_analysis.py
python scripts/qa_supplementary_checks.py
```

Regenerate the presentation charts:

```bash
python scripts/generate_tariff_2025_intro_chart.py
python scripts/generate_sp500_rebound_chart.py
python scripts/generate_vix_noise_chart.py
python scripts/generate_boeing_comparison_chart.py
python scripts/generate_treasury_yield_chart.py
python scripts/generate_yuan_return_path_chart.py
python scripts/generate_korea_tariff_cases_chart.py
python scripts/generate_robustness_matrix_chart.py
python scripts/generate_robustness_scorecard.py
```

---

## Data Sources

- **Tweet Archive:** Trump Twitter Archive (2017–2021)
- **Market Data:** Yahoo Finance (`yfinance`)
- **Prior Research Cited:**
  - Born, J. A., Myers, D. H., & Clark, W. J. (2017). *Trump Tweets and the Efficient Market Hypothesis.* Algorithmic Finance, 6(3–4), 103–109.
  - Wolff, L. (2020). *Financial Anomalies in Social Media: Analyzing Potential Effects of Donald Trump’s Tweets on the Stock Market.* Lund University.
