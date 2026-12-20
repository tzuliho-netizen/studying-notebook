# The Pure Beta Network, made easy  純貝塔網路：白話入門版

**Paper 論文:** Qiu, Liu, Zhang & Lien (2026), "The Pure Beta Network: An Economic-Driven Neural Latent Factor Model for Chinese Stock Returns," *International Review of Financial Analysis*, 105562 (journal pre-proof).

**Who this is for 適合誰:** Someone new to asset pricing and machine learning. Read this first, then the detailed guide (`pure_beta_network_bilingual.docx`).
給第一次接觸資產定價與機器學習的讀者。先讀這份，再讀詳細版導讀。

**Page tags 頁碼:** "(p. 21)" means page 21 of the PDF file. 「(p. 21)」指 PDF 檔第 21 頁。

---

## Part 1. Five ideas you need first  先懂五個基本概念

### 1. Factor 因子 = a common force that moves many stocks
**Example:** When the whole market falls, almost every stock falls. "The market" is a factor. Other common factors: "small companies vs. big companies" (size), "cheap vs. expensive stocks" (value).
**例子：** 大盤下跌時，幾乎所有股票都跌。「市場」就是一個因子。其他常見因子：大公司與小公司的差別（規模）、便宜股與昂貴股的差別（價值）。

### 2. Beta 貝塔 = how strongly one stock reacts to a factor
**Example:** Think of a boat on the sea. The wave is the factor. A small boat (beta = 2) moves a lot with each wave; a big ship (beta = 0.5) moves only a little.
**例子：** 想像海上的船。浪是因子。小船（貝塔 = 2）隨浪大幅晃動；大船（貝塔 = 0.5）只輕微晃動。

**Key rule of finance:** Stocks that move more with risky factors (higher beta) should pay a higher average return, as a reward for that risk.
**財務的重要規則：** 對風險因子越敏感（貝塔越高）的股票，平均報酬應越高，作為承擔風險的補償。

### 3. SDF (stochastic discount factor) 隨機折現因子 = one "price tag rule" for all stocks
**Simple meaning:** If you knew the SDF, you could explain the fair expected return of every stock with one formula. Finding the SDF is the same as finding the **best possible portfolio** (the one with the highest return per unit of risk, i.e., the highest Sharpe ratio).
**白話：** 如果知道 SDF，就能用同一條公式說明每檔股票合理的預期報酬。找到 SDF 等於找到**最好的投資組合**（每單位風險報酬最高，也就是夏普比率最高）。

**Why you care:** In this paper, "better SDF" = "better portfolio". So a good pricing model is also a good investment tool.
**為什麼重要：** 在這篇論文裡，「更好的 SDF」＝「更好的投資組合」。所以好的定價模型同時也是好的投資工具。

### 4. Neural network 神經網路 = a flexible "recipe learner"
**Example:** You give a cook 214 ingredients and ask for 10 sauces. The cook tries many mixes and learns which combinations taste best. A neural network does the same with data: it learns how to combine many inputs into a few useful outputs. Because it can learn curved (nonlinear) patterns, it is more flexible than a straight-line regression.
**例子：** 給廚師 214 種食材，請他做出 10 種醬料。廚師不斷嘗試，學會哪些組合最好吃。神經網路對資料做同樣的事：學習如何把大量輸入組合成少數有用的輸出。它能學到彎曲（非線性）的關係，所以比直線迴歸更有彈性。

**The danger:** Too much flexibility = it may "memorize noise". Daily stock returns are very noisy, so this danger is big.
**風險：** 太有彈性就可能「把雜訊背起來」。股票日報酬雜訊很多，所以這個風險很大。

### 5. Cross-sectional regression 橫斷面迴歸 = compare all stocks on the same day
**Example:** On one day, put all 3,000 stocks in a table: their return today and their characteristics yesterday. Run a regression across the stocks. The slope tells you "how much return came from each characteristic today". That slope is a **factor return** for that day.
**例子：** 某一天，把 3,000 檔股票列成表：今天的報酬與昨天的特徵。對所有股票做一次迴歸，斜率代表「今天每個特徵帶來多少報酬」。這個斜率就是當天的**因子報酬**。

---

## Part 2. The paper in one picture  一張圖看懂論文

```
214 stock signals  ──►  Neural network  ──►  10 betas per stock  ──►  Daily regression  ──►  10 factors
(prices, volume,        (the "cook")          (how each stock         (returns on betas)       (the SDF /
 accounting, ...)                              reacts)                                          best portfolio)
214 個訊號           ──►  神經網路         ──►  每檔股票 10 個貝塔  ──►  每日橫斷面迴歸     ──►  10 個因子
```
(Figure 1, p. 12)

**The big idea in one sentence:** Let the neural network do only one job, which is making the betas. Keep the rest (how betas turn into expected returns) simple and linear, as finance theory says.
**一句話核心：** 只讓神經網路做一件事：產生貝塔。其餘部分（貝塔如何變成預期報酬）依照財務理論，保持簡單、線性。

**Why the name "Pure Beta"?** The same betas are used twice: to describe each stock's risk, and to build the factors. Nothing else is learned. (pp. 10–11)
**為何叫「純貝塔」？** 同一組貝塔用了兩次：描述每檔股票的風險，也用來建構因子。除此之外沒有其他需要學習的部分。

---

## Part 3. Why did the authors do this?  作者為什麼要做這個研究？

1. **Machine learning can overfit.** Pure ML models predict returns directly, without finance rules, and may chase random noise. PBN adds finance theory as "guard rails". (p. 4)
   **機器學習容易過度配適。** 純機器學習模型不受財務規則約束，直接預測報酬，可能追逐隨機雜訊。PBN 加入財務理論當作「護欄」。
2. **China is different from the U.S.** Many retail investors, special rules (T+1: you cannot sell a stock on the day you buy it; daily price limits; short selling is hard). Signals that work in the U.S. often fail in China. So we need a model that **finds useful signals by itself**. (p. 4)
   **中國和美國不同。** 散戶多，制度特殊（T+1：當天買的股票當天不能賣；漲跌停；放空困難）。在美國有效的訊號在中國常常無效，所以需要能**自己找出有用訊號**的模型。

---

## Part 4. How did they test it?  如何檢驗？

- **Data 資料:** All Chinese A-shares, 2007–2023, daily; about 11 million stock-day records. (p. 16)
  中國全部 A 股，2007–2023 年日資料，約 1,100 萬筆股票日觀測值。
- **214 signals in 4 groups 四類訊號:** accounting (60), market data (56), intraday high-frequency (48), technical analysis (50). (pp. 16–17)
  會計基本面（60）、市場資料（56）、日內高頻（48）、技術分析（50）。
- **Fair test 公平檢驗:** Train on past years, test on 2016–2023, which the model has never seen ("out-of-sample"). (p. 19)
  用過去資料訓練，在模型沒看過的 2016–2023 年測試（樣本外）。
- **Rivals 對手模型:** Each rival = PBN with one part removed. (pp. 12–15)
  每個對手模型＝拿掉一個部分的 PBN。

| Rival 對手 | What it lacks 少了什麼 | Everyday comparison 生活比喻 |
|---|---|---|
| NN (plain neural network) | No factor structure 沒有因子結構 | A cook with no recipe rules 沒有食譜規則的廚師 |
| Fama–French / China 4-factor | Betas do not change over time 貝塔不隨時間改變 | Weather forecast that uses last year's average 用去年平均做天氣預報 |
| IPCA | Only straight-line (linear) betas 只能線性 | A cook who can only mix ingredients in fixed amounts 只能固定比例混合的廚師 |
| CA (conditional autoencoder) | Factors built by a separate machine 因子由另一個網路產生 | Two cooks who do not talk to each other 兩個不溝通的廚師 |

---

## Part 5. What did they find?  主要發現

**1. PBN predicts best. PBN 預測最準。** (Table 2, p. 21)

| | PBN | CA | IPCA | NN | Fama–French |
|---|---|---|---|---|---|
| Predictive R² 預測 R² (%) | **1.92** | 1.69 | 0.44 | 0.30 | −0.19 |

*1.92% looks small, but for one-day returns of single stocks it is large. Most models get near zero or below zero.*
*1.92% 看似很小，但對個股單日報酬而言已經很大，多數模型接近零甚至為負。*

**2. Theory matters more than depth. 理論比網路深度更重要。** (pp. 22–23)
Even with **no hidden layers** (a simple linear version), PBN already works well. Adding layers helps a bit (predictive R² 0.38% → 1.92%), but the base comes from the finance structure.
即使**沒有隱藏層**（簡單線性版本），PBN 已有不錯表現。增加層數有幫助（預測 R² 0.38% → 1.92%），但基礎來自財務結構。

**3. It explains "anomalies". 它能解釋「異象」。** (Table 7, p. 32)
An anomaly is a trading rule that earns money that old models cannot explain. PBN is the **only** model that explains the known Chinese anomalies (the statistical test does not reject it).
異象是舊模型無法解釋、卻能賺錢的交易規則。PBN 是**唯一**能解釋中國已知異象的模型（統計檢定未拒絕）。

**4. Its factors are new. 它找到的因子是新的。** (pp. 25–29)
Some PBN factors look like size or momentum, but 9 of 10 still earn returns that the old Chinese factors cannot explain.
部分 PBN 因子類似規模或動能，但 10 個中有 9 個的報酬仍無法被舊的中國因子解釋。

**5. Short-term trading signals matter most. 短期交易訊號最重要。** (pp. 30–31)
Technical indicators and intraday data matter more than accounting data. This makes sense: daily prices react to trading, not to annual reports.
技術指標與日內資料比會計資料更重要。這很合理：每日價格反映的是交易，而非年報。

**6. It makes money after costs. 扣除成本後仍能獲利。** (Table 9, p. 34; Table 10, p. 37)
Buy only the top 10% stocks each day (no short selling), pay trading costs, follow Chinese rules: about **21–24% per year**, Sharpe ratio about 1. The stock index earned about 0% in the same period. In bear markets the strategy stayed about flat while the index fell about 24% a year.
每天只買預期報酬最高的 10% 股票（不放空）、扣除交易成本、遵守中國交易規則：年報酬約 **21–24%**，夏普比率約 1。同期大盤指數約 0%。空頭市場中策略大致持平，指數則每年下跌約 24%。

---

## Part 6. Three things to keep in mind  三個提醒

1. **Some numbers are "theory only".** The "best portfolio" Sharpe ratio of 2.57 is per day and uses extreme short positions. It cannot be traded in real life. The authors say so. (p. 23, footnote 8)
   **部分數字只是理論值。** 「最佳投資組合」的夏普比率 2.57 是日資料、且使用極端放空，現實中無法交易，作者也承認。
2. **The strategy trades a lot.** It changes 16–25% of the portfolio every day. Real costs could be higher than assumed. (p. 34)
   **策略交易頻繁。** 每天更換 16–25% 的持股，實際成本可能高於假設。
3. **CA is close.** The closest rival (CA) is not far behind PBN in several tests. (pp. 21, 33)
   **CA 很接近。** 最接近的對手 CA 在多項檢驗中與 PBN 差距不大。

---

## Part 7. Five-sentence summary to remember  五句話記住這篇

1. The paper combines finance theory (betas, factors, SDF) with a neural network. 本文結合財務理論（貝塔、因子、SDF）與神經網路。
2. The network only makes betas; factors come from a simple daily regression. 網路只負責產生貝塔，因子由簡單的每日迴歸得到。
3. On Chinese daily stock data, it predicts and explains returns better than all rivals. 在中國股票日資料上，其預測與解釋力優於所有對手模型。
4. Its power comes mostly from the theory-based structure, not from a deep network. 其效果主要來自理論結構，而非深層網路。
5. A realistic long-only strategy earns over 20% a year after costs, in good and bad markets. 實際可行的只做多策略扣除成本後年報酬超過 20%，在多頭與空頭市場皆有效。

---

## Mini glossary 小辭典

| Term | Meaning | 中文 |
|---|---|---|
| Factor | A common force moving many stocks | 因子：影響許多股票的共同力量 |
| Beta | How much a stock reacts to a factor | 貝塔：股票對因子的敏感度 |
| SDF | One rule that prices all assets; same as the best portfolio | 隨機折現因子：為所有資產定價的規則 |
| Sharpe ratio | Return per unit of risk | 夏普比率：每單位風險的報酬 |
| Out-of-sample | Tested on data the model never saw | 樣本外：在模型沒看過的資料上測試 |
| R² | Share of return movements the model explains | 判定係數：模型解釋的比例 |
| Overfitting | Learning noise instead of real patterns | 過度配適：學到雜訊而非真正規律 |
| Anomaly | A profitable pattern old models cannot explain | 異象：舊模型無法解釋的獲利模式 |
| Long-only | Only buying, no short selling | 只做多：只買不放空 |
| T+1 | Shares bought today can be sold tomorrow at the earliest | T+1：今天買、最快明天才能賣 |
