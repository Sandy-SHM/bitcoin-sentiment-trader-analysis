# Bitcoin Market Sentiment vs. Hyperliquid Trader Performance

Exploratory data science project analyzing whether Bitcoin market sentiment (Fear & Greed Index) is related to trader performance on [Hyperliquid](https://hyperliquid.xyz), a decentralized perpetual exchange.

## Objective

Merge daily sentiment data with individual trade records to uncover patterns in trader behavior and profitability across different market moods (Extreme Fear → Extreme Greed), and translate those patterns into actionable insights for a sentiment-aware trading strategy.

## Data

- **Bitcoin Fear & Greed Index** — daily sentiment classification, Feb 2018–May 2025 ([source](https://alternative.me/crypto/fear-and-greed-index/))
- **Hyperliquid Historical Trade Data** — 211,224 individual trade executions from 32 unique trader accounts, May 2023–May 2025

## Methods

- Merged trades to same-day sentiment classification (99.997% match rate)
- Computed win rate, average profit/trade, and trade volume by sentiment bucket
- Validated findings with statistical tests (one-way ANOVA, Welch's t-test)
- Robustness check: repeated analysis excluding the single largest trader by profit
- Tested for a lag/momentum effect — does *yesterday's* sentiment predict *today's* performance?
- Coin-level breakdown of aggregate profit and loss

## Key Findings

1. **Extreme sentiment outperforms the "confused middle."** Trades made during Extreme Greed (89.2% win rate) and Fear (87.3%) significantly outperformed Neutral (82.4%) and mild Greed (76.9%) conditions (ANOVA p = 0.000003). Decisive market sentiment appears to correlate with more confident, higher-conviction trading, while ambiguous sentiment correlates with weaker execution.

2. **The pattern isn't driven by a single large trader.** The same ranking holds even after excluding the account responsible for 23% of total profit — confirming this is a broad behavioral pattern, not one trader's idiosyncratic strategy.

3. **Profit is highly concentrated.** Only 32 unique trader accounts appear in the dataset; the top 3 generate ~42–46% of total profit. Results should be read as a case study of this trader cohort, not a market-wide claim.

4. **Sentiment has a lag effect.** A Neutral sentiment day depresses trading performance into the *following* day as well (avg. $39/trade vs. >$97/trade after any Fear or Greed day) — a genuinely actionable timing signal.

5. **Coin selection matters independently of sentiment.** Narrative-driven tokens (TRUMP, FARTCOIN) were significant net losers across the whole period regardless of sentiment regime, flagging a separate risk dimension.

## Files

- `sentiment_trader_analysis.ipynb` — full analysis notebook (data prep, EDA, statistical tests, charts)
- `Sentiment_Trader_Performance_Report.docx` — polished written report with findings and strategy recommendations

## Tools

Python · pandas · NumPy · Matplotlib · SciPy (statistical testing)

## Limitations

This analysis is based on a small, concentrated set of 32 trader accounts on a single exchange over ~2 years. Findings are statistically significant within this dataset but should be validated against a larger, more diverse trader population before being used to inform real capital allocation.
