# Forensic Accounting Screener — SEC EDGAR Red-Flag Diligence Tool

A Python tool that pulls real financial statements directly from the SEC's public
XBRL database and screens a company universe for earnings-manipulation risk,
financial-distress risk, and earnings-quality issues — the same categories of
red flags used in fundamental diligence and credit analysis.

**[Open the notebook in Google Colab →](Forensic_Accounting_Screener.ipynb)**

![Manipulation risk vs. distress risk](scatter_plot.png)

## What it does

For each ticker, the notebook:

1. Resolves the ticker to a SEC CIK and pulls its full XBRL filing history via the
   `companyfacts` API.
2. Parses out clean, annual (10-K only) financial statement line items — handling
   inconsistent XBRL tagging across filers and keeping the most recently filed
   figure when a prior year has been restated.
3. Computes three forensic-accounting diagnostics:
   - **Beneish M-Score** — likelihood of earnings manipulation (the model that
     flagged Enron before its collapse). Threshold: **> −1.78 = elevated risk.**
   - **Altman Z-Score** — likelihood of financial distress / bankruptcy.
     Thresholds: **< 1.81 = distress, 1.81–2.99 = grey zone, > 2.99 = safe.**
   - **Sloan accruals ratio** — earnings quality; how much of reported profit is
     backed by actual operating cash flow.
4. Ranks the universe by total red flags and generates a per-company diligence
   report and supporting visualizations.

## Results (20-company healthcare/med-device screen)

| Ticker | M-Score | Z-Score | Accruals | Red Flags |
|---|---|---|---|---|
| AMGN | −2.26 | 0.40 | −0.025 | 1 |
| PFE | −2.28 | 1.55 | −0.029 | 1 |
| HCA | −2.98 | 1.10 | −0.096 | 1 |
| TDOC | −3.17 | −6.45 | −0.173 | 1 |
| JNJ | −2.26 | 4.70 | 0.011 | 0 |
| ISRG | −2.44 | 34.74 | −0.009 | 0 |

*(Full 20-company results in [`forensic_screen_results.csv`](forensic_screen_results.csv).)*

![Ranked results table](results_table.png)

**Headline finding:** no company in the universe crossed the Beneish manipulation
threshold — expected for a set of large, audited public companies. Ten companies
tripped the Altman distress flag, however, which leads to the most important
finding of this project (below).

## Key finding: the Altman Z-Score misfires on this sector

Nine of the ten "distress" flags — including **Amgen** ($36.8B revenue, $7.7B net
income) and **HCA Healthcare** ($75.6B revenue, $6.8B net income) — are almost
certainly false positives, not real bankruptcy risk.

The Altman Z-Score was calibrated in 1968 on industrial manufacturers, and its
X4 term (market value of equity ÷ total liabilities) penalizes companies that
carry significant debt relative to market cap — a normal, deliberate capital
structure choice for large pharma and healthcare companies that lever up for
buybacks and M&A. The model is picking up **capital structure**, not
**financial health**.

This is visible directly in the data: device makers with low leverage (ISRG,
EW, DXCM) scored extremely high on Z (safe), while highly profitable but
more-levered names (AMGN, PFE, HCA) scored low (distressed) — despite being
comfortably profitable. A sector-appropriate model (e.g., the Altman Z″-Score
for non-manufacturers, which drops the asset-turnover term) would be a more
honest fit — see Limitations below.

![AMGN M-Score component breakdown](amgn_component_breakdown.png)

*Decomposing AMGN's M-Score: rising receivables (DSRI) and sales growth (SGI)
are the largest positive contributors, but the total score (−2.26) remains
well below the −1.78 manipulation threshold — a clean read despite those two
components moving up.*

## Limitations

- **Altman Z-Score is mis-calibrated for this sector** (see above) — treat
  distress flags as a prompt to investigate leverage, not a verdict.
- **A few tickers pulled stale or incomplete data** (e.g., CVS returned FY2018
  financials, not the most recent year; Boston Scientific's net income parsed
  as $0) due to nonstandard XBRL tagging. The notebook currently fails silently
  in these cases rather than raising a visible warning — a known gap.
- **Market cap is point-in-time (today)** while financials are the latest filed
  annual statement, so the two can be several years apart for companies with
  tagging gaps (see CVS above).
- **Thresholds are fixed and absolute**, not benchmarked against sector peers.

## Potential upgrades

1. Replace the standard Altman Z-Score with the **Z″-Score variant** built for
   non-manufacturers, and add a **Merton distance-to-default** model for a
   more rigorous, structural view of credit risk.
2. Convert the single-year snapshot into a **multi-year, sector-relative panel**
   (z-score each metric within-sector, track trend over time) to catch
   deterioration rather than one-off levels.
3. Backtest the screener against companies with **known historical restatements
   or bankruptcies** to measure precision/recall, rather than relying on
   theoretical thresholds alone.

## Tech

`pandas` · `numpy` · `requests` (SEC EDGAR XBRL API) · `yfinance` (market cap) ·
`matplotlib` / `seaborn` / `plotly` (visualization)

## Running it yourself

Open [`Forensic_Accounting_Screener.ipynb`](Forensic_Accounting_Screener.ipynb) in
Google Colab, set `SEC_USER_AGENT` to your own name and email (the SEC requires a
real contact string in the request header), and run all cells. No paid API keys
required.
