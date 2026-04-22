# Trader Performance vs Market Sentiment — Primetrade.ai Intern Assignment

## Setup

### 1. Install dependencies
```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
```

### 2. Place data files
Put both CSV files in the **same folder** as the notebook:
| File | Source |
|------|--------|
| `fear_greed.csv` | Bitcoin Fear/Greed Index |
| `hyperliquid_trades.csv` | Hyperliquid Historical Trades |

### 3. Run the notebook
```bash
jupyter notebook primetrade_analysis.ipynb
```
Run all cells top-to-bottom via **Kernel → Restart & Run All**.  
Charts are saved automatically to the `charts/` folder.

---

## Methodology
- Loaded and cleaned two datasets: Bitcoin Fear/Greed index (2018–2025) and Hyperliquid trade data (2023–2025)
- Parsed timestamps, resolved duplicate columns, aligned both datasets by date — **479 overlapping days**
- Built daily metrics: PnL, win rate, trade count, long/short ratio
- Created 3 trader segments: Frequent vs Infrequent, Consistent Winner vs Loser vs Mixed
- Applied K-Means clustering (elbow method, k=4) to surface behavioural archetypes
- Built a Random Forest classifier to predict next-day profitability using sentiment + lagged features

---

## Key Insights

### Insight 1 — Fear days generate higher total PnL but lower win rates
Fear days averaged **$39,012 daily PnL** vs **$15,848 on Greed days** — more than 2x higher.
However, the win rate on Fear days (32.9%) is lower than Greed days (38.5%).
Fear days produce bigger wins for those who profit, but more traders lose overall — high risk, high reward.

### Insight 2 — Traders overtrade on Fear days
Average daily trades on Fear days: **793 vs only 294 on Greed days** — nearly 3x more activity.
Traders react emotionally to fear, overtrading despite a lower win rate.
The long/short ratio stays above 1 across all sentiment regimes, meaning traders consistently favour long positions regardless of market mood.

### Insight 3 — Only 2 of 32 traders are Consistent Winners
Just **6% of traders** qualify as Consistent Winners (win rate ≥ 55%, positive total PnL),
averaging **$225,971 total PnL** with a **69.2% win rate**.
Consistent Losers average **-$119,029** with only 34.2% win rate.
Infrequent traders earn higher avg PnL per trade ($137.8) vs Frequent traders ($57.6) — overtrading hurts performance.

---

## Strategy Recommendations

### Strategy 1 — Reduce trade frequency on Fear days
> Fear days see 3x more trades but a lower win rate (32.9% vs 38.5%).  
> **Rule:** If `sentiment == Fear`, cap daily trades to your 7-day average.  
> This targets the overtrading behaviour that drives losses during fearful markets.

### Strategy 2 — Trade less, size better
> Infrequent traders earn $137.8 avg PnL per trade vs $57.6 for Frequent traders.  
> **Rule:** Prioritise trade quality over quantity — fewer, higher-conviction trades only.  
> On Fear days, only take top-tier setups. On Greed days, normal frequency is acceptable.

---

## Output Charts

| File | Description |
|------|-------------|
| `charts/01_performance_fear_vs_greed.png` | Boxplots: PnL and win rate by sentiment |
| `charts/02_behaviour_by_sentiment.png` | Trade frequency and size by sentiment |
| `charts/03_pnl_timeseries_sentiment.png` | Daily PnL time series with Fear/Greed shading |
| `charts/04_segment_performance.png` | Avg PnL by trader segment |
| `charts/05_leverage_segment_sentiment.png` | Segment PnL under Fear vs Greed |
| `charts/06_winrate_heatmap.png` | Win rate heatmap: segment × sentiment |
| `charts/08_elbow_curve.png` | KMeans elbow curve |
| `charts/09_cluster_scatter.png` | Trader clusters: win rate vs total PnL |
| `charts/10_feature_importance.png` | Random Forest feature importances |

---

*479 merged trading days | 32 unique Hyperliquid traders | Primetrade.ai Intern Assignment*
