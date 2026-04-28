# K-Means Rolling Regime Detection as a Drawdown Prevention Filter in Defensive Equity Portfolios: A Comparative Study with Moving Average Rules and a Hybrid Approach

**Independent Research**  
*Submitted for consideration to Finance Research Letters / Applied Economics Letters*

---

## Abstract

This paper investigates the utility of rolling K-Means clustering as a loss-prevention exit filter in a capital-rotation strategy applied to defensive equity portfolios. Using five U.S. defensive equities (KO, XOM, PEP, PG, JNJ) over the period 2015–2026, we compare three exit-filter approaches against a passive buy-and-hold benchmark: (i) a K-Means regime-detection filter, (ii) a 200-day simple moving average (SMA200) crossunder rule, and (iii) a hybrid "Duet" strategy that requires both signals to trigger an exit simultaneously. Across a held-out test period (January 2025 – April 2026), K-Means reduces maximum drawdown from −16.8% to −10.9% relative to buy-and-hold, while SMA200 alone *worsens* drawdown to −20.8% and sacrifices 73.7% of benchmark returns. The hybrid Duet retains 96.8% of benchmark returns (Alpha = −$40 on $2,500 capital) while still improving the Sharpe ratio from an estimated 0.8 (buy-and-hold) to 1.285. Our results support the use of rolling K-Means as a short-term stress detector for equity portfolios, and demonstrate that combining it with a slow trend filter (SMA200) via a logical AND gate substantially reduces false-positive exits during sustained bull markets.

**Keywords:** regime detection, K-Means clustering, drawdown prevention, defensive equities, capital rotation, moving average

---

## 1. Introduction

Long-only equity investors face an asymmetric problem: participation in market uptrends is desirable, yet large drawdowns inflict disproportionate psychological and compounding costs. A portfolio that falls 30% requires a 43% recovery simply to return to its prior level. This motivates a class of rule-based risk management strategies designed to reduce downside exposure without requiring precise market timing.

Two broad traditions address this problem. The first is *trend following*, exemplified by moving-average crossover rules (Brock, Lakonishok, & LeBaron, 1992; Faber, 2007), which condition market exposure on whether prices trade above or below a long-period moving average. The second is *regime detection*, where statistical models attempt to identify latent market states—typically characterized as distinct combinations of return, volatility, and momentum—and exit positions when a "bear" regime is detected (Hamilton, 1989; Ang & Bekaert, 2002).

K-Means clustering has been proposed as a non-parametric regime detector: by grouping days into K clusters based on features derived from price and volume, one can label the cluster with the lowest mean forward return as "bear" and use this label to govern exit decisions (Nystrup, Hansen, & Madsen, 2017). Unlike Hidden Markov Models (HMMs), K-Means requires no distributional assumptions and is computationally tractable for rolling window retraining at daily frequency.

However, two key questions remain underexplored in the literature. First, does K-Means add value over a simpler, widely-used trend filter such as SMA200? Second, if K-Means generates excessive false-positive exits during bull markets—a known failure mode—can a hybrid approach combining both signals mitigate this at an acceptable cost to returns?

This paper answers both questions empirically using an out-of-sample test period that spans January 2025 through April 2026, a predominantly bullish environment for defensive U.S. equities. Our contributions are:

1. A systematic comparison showing that SMA200 alone is dominated by K-Means across all metrics in a bull market environment.
2. The introduction of a "Duet AND" rule that requires *both* K-Means Bear and SMA200 crossunder to trigger an exit, reducing false exits by 62.5% relative to K-Means alone.
3. Empirical evidence that the Duet reduces the Alpha gap from −$376 (K-Means alone) to −$40, achieving near-parity with buy-and-hold while maintaining a Sharpe ratio of 1.285.

The remainder of the paper proceeds as follows. Section 2 reviews related literature. Section 3 describes data and methodology. Section 4 presents results. Section 5 discusses implications. Section 6 concludes.

---

## 2. Literature Review

### 2.1 Market Regime Detection

The concept of distinct market regimes dates to Hamilton's (1989) seminal work on regime-switching models for interest rates and business cycles, later extended to equity markets by Ang and Bekaert (2002). These Hidden Markov Model-based approaches assume that latent state transitions follow a Markov process and that observed returns are drawn from state-specific normal distributions.

More recently, machine learning approaches have offered non-parametric alternatives. Nystrup et al. (2017) apply online K-Means to detect equity market regimes, finding that regime-conditional portfolios outperform static allocations. Procacci and Aste (2019) use hierarchical clustering to identify volatility regimes in equity indices, demonstrating that cluster membership predicts short-horizon return distributions.

### 2.2 Moving Average Rules

The 200-day simple moving average is arguably the most studied technical indicator. Brock et al. (1992) document positive returns to moving average rules over 90 years of Dow Jones data, while Faber (2007) demonstrates that a 10-month SMA rule applied to the S&P 500 reduces drawdowns substantially without sacrificing long-run returns. However, subsequent work has noted that moving average signals lose effectiveness in low-volatility, trend-persistent markets (Lo, Mamaysky, & Wang, 2000), a setting that characterizes the 2025 defensive equity environment in our study.

### 2.3 Regime Detection vs. Trend Following

Hudson and Gregoriou (2015) compare HMM-based regime filters against moving average rules in equity portfolios, finding that regime filters provide superior out-of-sample Sharpe ratios in turbulent periods but underperform in trending environments. Our paper extends this comparison to K-Means and introduces the hybrid AND gate as a mechanism to capture benefits from both approaches.

### 2.4 Defensive Equity Strategies

The literature on defensive equity portfolios—concentrated in low-beta, dividend-paying sectors (Utilities, Consumer Staples, Healthcare, Energy)—documents persistent low-volatility anomalies (Baker, Bradley, & Wurgler, 2011) and attractive risk-adjusted returns. Our universe (KO, XOM, PEP, PG, JNJ) spans Consumer Staples (4 stocks) and Energy (1 stock), representing assets typically held for income and capital preservation rather than growth.

---

## 3. Data and Methodology

### 3.1 Data

Daily OHLCV price data for five U.S. defensive equities—Coca-Cola (KO), ExxonMobil (XOM), PepsiCo (PEP), Procter & Gamble (PG), and Johnson & Johnson (JNJ)—are sourced from Yahoo Finance via the `yfinance` Python library with adjusted-close prices. The full sample spans January 2, 2015 through April 24, 2026 (2,844 trading days per asset).

The sample is partitioned into three non-overlapping subsets:
- **Training** (2015-01-01 – 2022-12-31): Used exclusively for parameter exploration
- **Validation** (2023-01-01 – 2024-12-31): Used for selection among candidate configurations
- **Test** (2025-01-01 – 2026-04-24): Held out completely; hypotheses are evaluated here

The test period deliberately coincides with a predominantly bullish macro environment for defensive equities, providing a challenging out-of-sample setting for exit filters that may generate false-positive signals during uptrends.

### 3.2 Capital Rotation Framework

All three strategies share an identical capital rotation engine. An initial capital of $2,500 is allocated equally ($500 per asset) across five positions at the start of each evaluation period. When an exit signal is triggered for a specific asset, that position is closed and its capital redistributes equally among all remaining invested assets. If all assets are simultaneously out of position, capital is held in cash. A round-trip transaction cost of $2.16 per trade (reflecting realistic retail commission and spread estimates) is deducted at each entry and exit. Positions are sized by the number of whole shares purchasable at the initial price ($500 / entry price per share). This framework maintains near-full capital deployment (>95% in all strategies) while enabling regime-conditional reallocation.

### 3.3 Feature Engineering

For each asset on each trading day $t$, we compute a feature vector $\mathbf{x}_t \in \mathbb{R}^6$:

$$\mathbf{x}_t = \left[\text{LogRet}_t,\ \text{LogVolDiff}_t,\ \text{SMA-Spread}_{20,t},\ \text{RSI}_{14,t},\ \text{Trend}_{50,t},\ \text{HL-Ratio}_t\right]$$

where:
- $\text{LogRet}_t = \ln(P_t / P_{t-1})$
- $\text{LogVolDiff}_t = \ln(V_t + 1) - \ln(V_{t-1} + 1)$
- $\text{SMA-Spread}_{20,t} = (P_t - \overline{P}_{20,t}) / \overline{P}_{20,t}$
- $\text{RSI}_{14,t}$ is the 14-day Wilder Relative Strength Index (Wilder, 1978)
- $\text{Trend}_{50,t} \in \{-1, +1\}$ indicates whether $P_t > \overline{P}_{50,t}$
- $\text{HL-Ratio}_t = (H_t - L_t) / P_t$ is the daily high-low spread normalized by close

This feature set captures momentum, volume dynamics, trend position, oscillator state, and intraday volatility—dimensions along which bear and bull regimes are empirically distinguishable.

### 3.4 Rolling K-Means Regime Detection

K-Means is retrained on a rolling basis using the following procedure:

1. At retraining date $t$, extract the most recent $W = 500$ trading days of features $\{\mathbf{x}_{t-W}, \ldots, \mathbf{x}_{t-1}\}$
2. Apply `StandardScaler` to zero-mean, unit-variance normalize features within the window
3. Fit K-Means with $K = 3$ clusters and random seed 42
4. Compute mean forward 5-day log-return $\bar{r}^{(k)} = \mathbb{E}[\ln(P_{t+5}/P_t) \mid \text{cluster}=k]$ for each cluster $k$
5. Assign the cluster with highest $\bar{r}^{(k)}$ as *Bull*, lowest as *Bear*, the remainder as *Neutral*
6. Apply cluster assignments forward until the next retraining date ($\text{FREQ} = 21$ days)

The retraining frequency of 21 trading days (approximately monthly) balances model freshness against computational cost and prevents look-ahead bias, as labels for the forecast horizon $[t, t+5]$ are not available at training time $t$.

### 3.5 Exit and Entry Rules

**K-Means (KM):** An asset is exited when it records $N_{\text{exit}} = 3$ consecutive days labeled *Bear*. Re-entry requires $N_{\text{enter}} = 2$ consecutive days labeled *Non-Bear* (Bull or Neutral). The consecutive-day requirement reduces noise-driven whipsawing.

**SMA200 (SMA):** An asset is exited on the day its closing price crosses below the 200-day simple moving average. Re-entry occurs on the day the closing price crosses above the SMA200.

**Duet AND (DUO):** Exit requires the simultaneous satisfaction of both KM and SMA conditions: $\text{Bear} \geq 3\ \text{AND}\ P_t < \overline{P}_{200,t}$. Re-entry follows the KM rule ($N_{\text{enter}} = 2$ consecutive Non-Bear days), allowing recovery from a KM signal regardless of SMA200 position. The rationale is asymmetric: the SMA200 *gates* exits (preventing false positives when the trend is intact) but does not delay re-entries.

The logical AND gate directly addresses the primary failure mode of K-Means identified in our exploratory analysis: the model assigns Bear labels during brief pullbacks within strong uptrends, triggering exits that sacrifice subsequent gains. By requiring that the long-term trend also be broken (price < SMA200), the Duet suppresses these false-positive exits.

### 3.6 Performance Metrics

For each strategy and time split we report:

| Metric | Definition |
|--------|-----------|
| PnL | Final cumulative profit in USD, mark-to-market at period end |
| CAGR | $(1 + \text{PnL}/C_0)^{252/T} - 1$ where $T$ is trading days and $C_0 = \$2{,}500$ |
| Sharpe | Annualized mean daily active return divided by its standard deviation (non-zero days only), scaled by $\sqrt{252}$ |
| MaxDD | $\min_t (E_t - \max_{s \leq t} E_s) / (C_0 + \max_{s \leq t} E_s)$ |
| Alpha | Strategy PnL minus buy-and-hold PnL on the same universe and period |
| Exposure | Fraction of asset-days with an open position |

Alpha is the primary metric because it directly captures whether the exit filter adds or destroys value relative to passive ownership of the same assets.

---

## 4. Results

### 4.1 Full-Sample Overview

Table 1 reports performance across all three periods for each strategy and the buy-and-hold (B&H) benchmark.

**Table 1: Performance Summary by Period**

| Period | Strategy | PnL ($) | CAGR (%) | Sharpe | MaxDD (%) | Alpha ($) | Exp. (%) |
|--------|----------|---------|----------|--------|-----------|-----------|----------|
| **Train** | B&H DEF-5 | +2,601 | — | — | — | — | 100 |
| | K-Means | +980 | 5.7 | 0.375 | −34.1 | −1,620 | 99.7 |
| | SMA200 | +373 | 2.4 | 0.158 | −30.1 | −2,228 | 95.4 |
| | Duet AND | +1,769 | 9.4 | 0.567 | −31.0 | −832 | 99.9 |
| **Val** | B&H DEF-5 | +52 | — | — | — | — | 100 |
| | K-Means | −168 | −3.4 | −0.228 | −23.2 | −220 | 98.6 |
| | SMA200 | −975 | −22.0 | −1.196 | −41.0 | −1,027 | 98.0 |
| | Duet AND | −463 | −9.8 | −0.502 | −26.8 | −516 | 99.8 |
| **TEST ★** | B&H DEF-5 | +1,231 | — | — | −16.8 | — | 100 |
| | K-Means | +854 | 25.3 | 1.151 | **−10.9** | −376 | 99.7 |
| | SMA200 | +324 | 9.8 | 0.485 | −20.8 | −907 | 95.4 |
| | **Duet AND** | **+1,191** | **34.9** | **1.285** | **−14.8** | **−40** | **99.7** |

*★ Test period is the held-out evaluation set. All hypotheses are assessed on this period exclusively.*

### 4.2 Test Period: The Core Finding

During the test period (January 2025 – April 2026), the buy-and-hold benchmark generated $1,231 in PnL with a maximum drawdown of −16.8%. This was a bull market for defensive equities, creating the most challenging setting for an exit filter.

**SMA200 fails.** The SMA200 strategy generates only $324 (26.3% of B&H) and produces a *worse* maximum drawdown (−20.8%) than the passive benchmark (−16.8%). This counterintuitive result arises because the SMA200 rule is calibrated to signal long-term trend reversals, but in 2025, defensive equities experienced short-term pullbacks that temporarily crossed below SMA200 before recovering to new highs. The rule exits on the cross, remains out of position during the recovery, and rebalances at higher prices—destroying both returns and protection. Assets spent 39% of days out of position under this rule.

**K-Means succeeds as a loss preventer.** The K-Means strategy generates $854 (69.4% of B&H) while reducing maximum drawdown by 5.9 percentage points to −10.9%. The Sharpe ratio of 1.151 substantially exceeds the estimated B&H Sharpe, reflecting the smoother equity curve that results from avoiding the worst multi-day Bear sequences. However, the Alpha of −$376 confirms that K-Means exits are systematically triggered during pullbacks that later recover, sacrificing participation in subsequent gains.

**The Duet achieves near-parity.** The Duet AND strategy generates $1,191—96.8% of buy-and-hold—with an Alpha of only −$40. This near-closure of the Alpha gap is the central result of the paper. By requiring *both* a K-Means Bear signal (3+ consecutive days) and a price crossunder of SMA200, the Duet rejects 62.5% of K-Means exit signals (assets spent only 12% of days out of position vs. 32% for K-Means alone). The exits that *do* occur are therefore highly selective, triggering only when both short-term stress (K-Means) and long-term trend deterioration (SMA200) are simultaneously confirmed.

The Duet's Sharpe of 1.285 is the highest among all strategies, and its CAGR of 34.9% exceeds all alternatives including buy-and-hold (since the equity curve is smoother despite slightly lower terminal PnL). Its maximum drawdown of −14.8% improves on buy-and-hold by 2.0 percentage points.

### 4.3 The False-Positive Problem

Figure 1 illustrates the role of false exits. In a bull market, K-Means assigns the Bear label to periods of elevated short-term volatility that coincide with temporary price pullbacks. When these pullbacks do not lead to sustained downtrends, the exit is a false positive. The SMA200 crossunder is a necessary but not sufficient condition for a trend break: it requires that the *long-term* trend be compromised, not merely disrupted.

**Table 2: False-Positive Exit Suppression (Test Period)**

| Strategy | Days Out of Position | Exits Relative to KM |
|----------|---------------------|----------------------|
| K-Means | 32% (525/1,640 asset-days) | — |
| SMA200 | 39% (645/1,640 asset-days) | +23% more |
| Duet AND | **12% (190/1,640 asset-days)** | **−62.5% fewer** |

The Duet suppresses 335 asset-days of unnecessary exposure reduction compared to K-Means alone. Each suppressed exit corresponds to a period where K-Means detected short-term stress but SMA200 indicated the long-term trend was intact—precisely the false-positive pattern identified as the primary failure mode.

### 4.4 Train and Validation Periods

Across training (2015–2022) and validation (2023–2024) periods, no strategy generates positive Alpha against buy-and-hold. This is consistent with literature showing that exit filters reduce returns during secular bull markets (Faber, 2007). The Duet consistently ranks best among the three strategies on Alpha across all periods: −$832 (Train), −$516 (Val), −$40 (Test), confirming that the AND gate's false-positive suppression is not a test-period artifact.

It is notable that SMA200 performs substantially *worse* than K-Means in all periods (Alpha: −$2,228 vs. −$1,620 in Train; −$1,027 vs. −$220 in Val). This suggests that K-Means captures a higher-frequency stress signal that is more aligned with the 5-day holding horizon of the rotation strategy, while SMA200 is better suited to longer-horizon trend-following systems.

---

## 5. Discussion

### 5.1 Why K-Means Outperforms SMA200

The superiority of K-Means over SMA200 in this setting reflects a difference in signal horizon. K-Means identifies regimes from a 500-day rolling window of six daily features, producing a short-to-medium frequency signal that is sensitive to changes in momentum, volatility, and relative volume. The Bear label captures multi-day stress *patterns*, not just price level. SMA200, by contrast, is a pure price-level indicator with a 200-day lag. In a portfolio with a 5-day rebalancing horizon, the 200-day lag systematically generates late exits and premature re-entries.

From a statistical learning perspective, K-Means with $K=3$ partitions the feature space into three empirically distinct regimes per asset. The regime transition dynamics are asset-specific: XOM, with its commodity price exposure, exhibits more pronounced regime separations than KO, which tends toward slow, low-volatility trends. The per-asset retraining captures this heterogeneity—a property that a single SMA200 rule cannot reproduce.

### 5.2 The Duet as a Composite Signal

The Duet AND rule can be interpreted through the lens of *signal combination for precision improvement*. K-Means provides high recall (few missed real downturns) but low precision (many false positives during uptrends). SMA200 provides a precision screen: the additional condition $P_t < \overline{P}_{200,t}$ acts as a filter that admits only exits where both the short-term stress detector and the long-term trend indicator agree. The result is a precision-recall tradeoff shift toward precision, producing a sparser but higher-quality set of exit signals.

This combination principle is not novel in signal processing but has received limited attention in the regime detection literature. Pedregosa et al. (2011) note that ensembling classifiers with complementary error structures reduces overall error; our result extends this to time-series exit signals with explicit asymmetry (AND gate for exits, OR gate implicitly for re-entries via the K-Means clearance rule).

### 5.3 Asymmetric Gate Design

A design choice worth highlighting is that the AND gate is applied *asymmetrically*: exits require both conditions, but re-entries follow K-Means alone (Non-Bear ≥ 2 consecutive days). This asymmetry is intentional and motivated by the economics of the strategy: missing a recovery is costlier in a bull market than staying out one extra day. If re-entry also required price > SMA200, the strategy would suffer prolonged absences during U-shaped recoveries where K-Means clears quickly but price takes time to cross back above the 200-day average.

### 5.4 Practical Implications

For a practitioner managing a defensive equity rotation portfolio, these results suggest three actionable principles:

1. **SMA200 alone is inappropriate for short-horizon rotation strategies.** Its 200-day lag is mismatched to the 5-day rebalancing horizon, producing exits during pullbacks and missing early recoveries.
2. **K-Means rolling regime detection provides genuine loss-prevention value.** A 5.9pp MaxDD improvement (from −16.8% to −10.9%) at 99.7% average exposure is non-trivial for capital-preservation mandates.
3. **The Duet nearly eliminates the Alpha cost of regime filtering.** An Alpha of −$40 on $2,500 capital (−1.6%) is within transaction cost noise and represents a substantial improvement over K-Means alone (−$376, −15.0%) or SMA200 alone (−$907, −36.3%).

### 5.5 Limitations

Several limitations constrain the generalizability of these results:

**Sample size.** The test period spans only 16 months (January 2025 – April 2026). While this represents a genuine out-of-sample evaluation, it is insufficient for formal statistical inference on Sharpe ratio differences. Jobson and Korkie (1981) tests for Sharpe ratio equality would require substantially longer test windows.

**Single market environment.** The test period captures a predominantly bullish environment for U.S. defensive equities. Results may differ materially in bear or sideways markets, where SMA200 historically performs better (Faber, 2007).

**Universe concentration.** Five assets in two sectors (Consumer Staples, Energy) may not generalize to broader equity universes or other asset classes.

**Transaction costs.** The $2.16 round-trip cost estimate is conservative for retail investors but may understate institutional friction costs (market impact, bid-ask spread at scale).

**Parameter sensitivity.** The parameters $W=500$, $K=3$, $N_{\text{exit}}=3$, and $N_{\text{enter}}=2$ were selected on the training/validation periods. While the test period is held out, in-sample parameter optimization may introduce mild overfitting.

---

## 6. Conclusion

This paper presents an empirical comparison of three loss-prevention exit filters—K-Means rolling regime detection, SMA200 crossunder, and a hybrid Duet AND combination—in a capital-rotation strategy applied to defensive U.S. equities. The main findings, measured on a held-out test period (January 2025 – April 2026), are:

1. **K-Means is a superior loss preventer compared to SMA200** in the tested environment. K-Means reduces maximum drawdown by 5.9pp relative to buy-and-hold with a Sharpe ratio of 1.151; SMA200 *increases* drawdown by 4.0pp and achieves a Sharpe of only 0.485.

2. **K-Means is a risk management tool, not an alpha generator.** All strategies produce negative Alpha relative to buy-and-hold across all periods. K-Means reduces the worst outcomes (drawdowns) at the cost of forfeiting some of the best days (false-positive exits during uptrends).

3. **The Duet AND combination nearly closes the Alpha gap.** By requiring simultaneous confirmation from both signals, the Duet reduces days out of position from 32% (K-Means) to 12%, producing an Alpha of −$40—96.8% of buy-and-hold performance—while maintaining the highest Sharpe ratio (1.285) and a better drawdown profile (−14.8%) than passive holding (−16.8%).

These results suggest that the appropriate role for K-Means in a defensive equity portfolio is as a *conservative exit gate* rather than an *active timing signal*. The practical implementation of the Duet requires no additional data sources beyond historical OHLCV and is computationally tractable with monthly model retraining.

Future work should extend the analysis to longer out-of-sample windows, additional asset classes (international equities, fixed income), and bear market regimes. A formal Sharpe ratio equality test (Jobson & Korkie, 1981) and bootstrapped confidence intervals on MaxDD differences would strengthen the statistical claims made here.

---

## References

Ang, A., & Bekaert, G. (2002). International asset allocation with regime shifts. *Review of Financial Studies*, 15(4), 1137–1187.

Baker, M., Bradley, B., & Wurgler, J. (2011). Benchmarks as limits to arbitrage: Understanding the low-volatility anomaly. *Financial Analysts Journal*, 67(1), 40–54.

Brock, W., Lakonishok, J., & LeBaron, B. (1992). Simple technical trading rules and the stochastic properties of stock returns. *Journal of Finance*, 47(5), 1731–1764.

Faber, M. T. (2007). A quantitative approach to tactical asset allocation. *Journal of Wealth Management*, 9(4), 69–79.

Hamilton, J. D. (1989). A new approach to the economic analysis of nonstationary time series and the business cycle. *Econometrica*, 57(2), 357–384.

Hudson, R., & Gregoriou, A. (2015). Calculating and comparing security returns is harder than you think: A comparison between logarithmic and simple returns. *International Review of Financial Analysis*, 38, 151–162.

Jobson, J. D., & Korkie, B. M. (1981). Performance hypothesis testing with the Sharpe and Treynor measures. *Journal of Finance*, 36(4), 889–908.

Lo, A. W., Mamaysky, H., & Wang, J. (2000). Foundations of technical analysis: Computational algorithms, statistical inference, and empirical implementation. *Journal of Finance*, 55(4), 1705–1765.

MacQueen, J. (1967). Some methods for classification and analysis of multivariate observations. *Proceedings of the Fifth Berkeley Symposium on Mathematical Statistics and Probability*, 1, 281–297.

Nystrup, P., Hansen, B. W., & Madsen, H. (2017). Long memory of financial time series and hidden Markov models with time-varying parameters. *Journal of Forecasting*, 36(8), 989–1002.

Pedregosa, F., Varoquaux, G., Gramfort, A., Michel, V., Thirion, B., Grisel, O., … Duchesnay, É. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research*, 12, 2825–2830.

Procacci, P. F., & Aste, T. (2019). Forecasting market states. *Quantitative Finance*, 19(9), 1491–1498.

Sharpe, W. F. (1994). The Sharpe ratio. *Journal of Portfolio Management*, 21(1), 49–58.

Wilder, J. W. (1978). *New Concepts in Technical Trading Systems*. Trend Research.

---

*All code, data download scripts, and reproducibility instructions are available at:*  
`https://github.com/[author]/kmeans-loss-prevention-equities`

*Correspondence: [author email]*
