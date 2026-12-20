# Qiu, Liu, Zhang & Lien (2026), "The Pure Beta Network: An Economic-Driven Neural Latent Factor Model for Chinese Stock Returns"
*International Review of Financial Analysis*, article 105562 (journal pre-proof, accepted 2 Dec 2026). DOI: [10.1016/j.irfa.2026.105562](https://doi.org/10.1016/j.irfa.2026.105562)
Page tags below are PDF page numbers (the pre-proof has no printed pages). 頁碼為 PDF 頁數。

Guides 導讀: easy version 白話版 [pure_beta_network_easy_guide.md](../summaries/pure_beta_network_easy_guide.md) · detailed version 詳細版 [pure_beta_network_bilingual.docx](../summaries/pure_beta_network_bilingual.docx)

## Question 研究問題
Can a machine learning model for stock returns follow asset pricing theory, stay interpretable, work in China (where we do not know which signals matter), and give efficient portfolios directly? (pp. 4–5)
能否建立一個符合資產定價理論、可解釋、適用於中國市場，並能直接產生有效率投資組合的機器學習模型？

## Main argument 主要論點
- A neural network should do **one job only**: turn 214 raw signals into a few **betas** (factor loadings). 神經網路只負責把 214 個訊號變成少數**貝塔**。
- Factors are then the slopes of a daily cross-sectional OLS regression of returns on those betas: f = (X′X)⁻¹X′r. 因子＝報酬對貝塔的每日橫斷面 OLS 斜率。
- Theory (Kozak & Nagel 2024): if expected returns are linear in characteristics, these OLS factors span the SDF, which equals the max-Sharpe portfolio. 理論：若預期報酬是特徵的線性函數，OLS 因子可張成 SDF（＝最大夏普投資組合）。(pp. 7–10)

## Method & data 方法與資料
- Chinese A-shares, daily, 2007–2023, 5,241 stocks, 11 million stock-days (CSMAR + JoinQuant 1-minute data). (p. 16)
- 214 signals: fundamental 60, market 56, intraday 48, technical 50; rank-normalized daily to [−0.5, 0.5]. (pp. 16–17)
- Encoder: 3 hidden layers × 32 neurons + linear residual link; K = 10 factors; L1, dropout, early stopping. Expanding window; out-of-sample 2016–2023. (pp. 17–19)
- Rivals = PBN with one part removed: NN (no factor structure), FF5/CH4 (static betas), IPCA (linear betas), CA (separate factor network). (Table 1, p. 14)

## Key results 主要結果
| | PBN | CA | IPCA | NN | FF5 | CH4 |
|---|---|---|---|---|---|---|
| Total R² (%) | **35.83** | 33.51 | 34.56 | / | 27.25 | 26.88 |
| Predictive R² (%) | **1.92** | 1.69 | 0.44 | 0.30 | −0.19 | −0.08 |
(Table 2, p. 21)
- Linear PBN (0 hidden layers) already works (predictive R² 0.38%); layers only refine it → the linear beta structure is the source of power. (pp. 22–23)
- Only PBN prices the Liu et al. (2019, 2024) Chinese anomalies (GRS p = 0.14 and 0.25; all rivals rejected at 1%). (Table 7, p. 32)
- 9 of 10 PBN factors keep significant alphas over Chinese factors → new information. (Table 6, p. 29)
- Technical and intraday signals matter most (SSD importance). (pp. 30–31)
- Tradable long-only strategy after costs (5 bps buy / 20 bps sell, price limits, no shorting): about 21–24% a year, Sharpe ≈ 1; positive alpha in both bull and bear markets. (Tables 9–10, pp. 34–37)

## Why it matters 為什麼重要
- Shows how to combine ML with finance theory instead of using a "black box". 示範如何結合機器學習與財務理論，而非黑盒子。
- Shows short-horizon (daily) returns are predictable in China, mostly from trading-based signals. 顯示中國股票日報酬具可預測性，主要來自交易類訊號。

## How to apply it 如何應用
- Useful as a template: "flexible model for the inputs, theory-based structure for the outputs". 可作為範本：輸入端用彈性模型，輸出端用理論結構。
- The "degradation" design (remove one component at a time) is a clean way to compare models, similar to an ablation study. 「逐一移除元件」的比較設計，類似消融實驗，是乾淨的模型比較方式。

## My questions / thoughts 我的疑問與想法
- Was K = 10 chosen on validation data or after seeing test results (Table 3, p. 24)? K = 10 是依驗證集選的，還是看過測試結果才選？
- The tangency Sharpe 2.57 is **daily** (≈ 40 annualized) and not tradable (fn. 8, p. 23). 切線夏普 2.57 是日值，無法交易。
- 16–25% daily turnover: are 5/20 bps costs enough for small A-shares? 每日周轉 16–25%，成本假設是否足夠？
- CA is close to PBN; no formal test of the gap (e.g., Diebold–Mariano). CA 與 PBN 接近，未檢定差距是否顯著。
- Bull/bear dates are set with hindsight (ex post). 多空期間為事後劃分。
