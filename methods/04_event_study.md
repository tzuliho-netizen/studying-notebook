# Event Study 事件研究法

## One-sentence idea 一句話說明
Show the treatment effect **period by period** around an event, not just one average number.
把效果按「事件前後每一期」拆開來看，而不是只有一個平均數字。

Note: the name means two different things. In **applied micro** (DID setting) it is a dynamic DID. In **finance** it is a study of stock returns around an announcement. Both are below.
注意：「事件研究」在應用個體（DID）和財務領域意思不同，下面分開說明。

## When to use 適用情境
- **DID event study:** you have a DID with **several periods before and after** the event and want to (1) **check pre-trends** and (2) see **how the effect changes over time**. Report it with almost every DID. 幾乎每個 DID 都應附事件研究圖。
- Use **Sun & Abraham / Callaway & Sant'Anna** when treatment timing is **staggered**. 分批處理時用新方法。
- **Finance event study:** you want the **market reaction** to a dated announcement (earnings, merger, policy news) using daily stock returns. 想看市場對公告的反應。
- Not a good fit 不適合: only one period before and after (use a 2x2 DID); event date is unclear or news leaked slowly.

---

## Part 1. Event study in a DID setting 在 DID 中的事件研究

### The idea 概念
- Normal DID gives **one number**: the average effect after treatment. 一般 DID 只給一個平均效果。
- An event study gives **one coefficient per period**, relative to the event: t = −3, −2, −1, 0, +1, +2 …
  事件研究對「相對事件時間」的每一期各估一個係數。
- **rel_time** (relative time 相對時間) = year − treatment year.
- Period **−1** (the year just before the event) is the **base period 基期**, set to 0. All other coefficients are differences from that year.
  t = −1 當作基期（係數設為 0），其他係數都是和基期比較。

### Regression form 迴歸寫法
y_it = α_i + λ_t + Σ_{k ≠ −1} β_k · 1[rel_time_it = k] + ε_it

- α_i, λ_t = unit and time fixed effects 個體與時間固定效果
- β_k = effect k periods from the event 事件後（或前）第 k 期的效果
- Never-treated units have no rel_time; they are the controls. 從未處理的單位當控制組。

### How to read the plot 如何解讀事件研究圖
x-axis = rel_time, y-axis = β_k with 95% confidence intervals.

- **Before the event (k < 0) 事件前**: coefficients should be **close to 0**. This is the **pre-trends** check for **parallel trends**.
  事件前係數應接近 0，用來檢查平行趨勢（沒有事前趨勢）。
- **After the event (k ≥ 0) 事件後**: shows how the effect **starts, grows, or fades** over time.
  事件後係數顯示效果如何出現、變大或消退。
- Pre-trends close to 0 are **supporting evidence**, not proof. Parallel trends after the event can never be tested directly.
  事前沒有趨勢是「支持證據」，不是證明。

### Example from my reading 例子：印度村莊開設銀行
Agarwal, Chang, Ghosh & Sarkar (2025): the event-study plot shows secondary school enrollment is **flat before** the bank opens and **falls after** it opens.
銀行開設前，中學入學率沒有趨勢；開設後下降。
→ [Full summary](../summaries/banking_access_education_summary.md)

### Staggered timing 分批處理
When units are treated in different years, the simple TWFE event study can be **biased** (already-treated units act as controls, and coefficients can mix effects from other periods).
如果不同單位在不同年份接受處理，簡單 TWFE 事件研究可能有偏誤。

Safer estimators 較安全的方法:
- **Sun & Abraham (2021)**: interaction-weighted estimator; `sunab()` in R fixest. 交互作用加權估計
- **Callaway & Sant'Anna (2021)**: group-time ATT, then aggregate to event time; `did` (R), `csdid` (Stata). 群組-時間平均效果
- Also: de Chaisemartin & D'Haultfœuille; Borusyak, Jaravel & Spiess (imputation 插補法).

### R code (fixest)
```r
library(fixest)

# rel_time = year - treatment year; never-treated: set rel_time = -1000, treat = 0
m_es <- feols(y ~ i(rel_time, treat, ref = c(-1, -1000)) | school + year,
              data = df, cluster = ~village)
iplot(m_es)   # event-study plot 事件研究圖

# Staggered timing: Sun & Abraham (2021)
# cohort = first treatment year (never-treated: a large number like 10000)
m_sa <- feols(y ~ sunab(cohort, year) | school + year,
              data = df, cluster = ~village)
iplot(m_sa)
```

### Stata code
```stata
* Simple event study (TWFE with leads and lags)
ssc install eventdd, replace
* timevar = rel_time (missing for never-treated)
eventdd y, timevar(rel_time) method(hdfe, absorb(school year)) cluster(village) graph_op(ytitle("Effect"))

* Staggered timing: Callaway & Sant'Anna
ssc install csdid, replace
ssc install drdid, replace
csdid y, ivar(school) time(year) gvar(gvar) notyet   // gvar = first treatment year, 0 = never
estat event       // event-study estimates 事件研究結果
csdid_plot        // plot 畫圖
```

---

## Part 2. Event study in finance 財務領域的事件研究

### The idea 概念
Look at **stock returns** in a short window around an announcement (earnings, merger, policy news) to see how the market reacts.
觀察公告（盈餘、併購、政策消息）前後短期的股票報酬，看市場怎麼反應。

### Steps 步驟
1. **Event date 事件日** (day 0) and **event window 事件窗口**, e.g., days −1 to +1.
2. **Estimation window 估計窗口**: a period before the event (e.g., days −250 to −30) to estimate "normal" returns.
3. **Expected return 預期報酬**: often the **market model** R_it = α_i + β_i · R_mt.
4. **Abnormal return (AR) 異常報酬** = actual return − expected return.
5. **CAR (cumulative abnormal return) 累積異常報酬** = sum of ARs over the event window.
6. Test whether average CAR across firms is different from 0. 檢定平均 CAR 是否顯著不為 0。

---

## Common mistakes 常見錯誤
- Forgetting to drop a base period (t = −1), so the model is not identified. 忘記設定基期。
- Only reporting the average DID effect and not showing the event-study plot. 只報平均效果，不畫圖。
- Reading "no significant pre-trends" as proof of parallel trends. 把「事前不顯著」當成證明。
- Using a simple TWFE event study with staggered timing without checking new estimators.
- Too many far-out periods with few observations; consider binning the endpoints (e.g., ≤ −5, ≥ +5). 端點期數太少時，可合併尾端。

## Related 相關
- [01 DID](01_did.md): the basic 2x2 DID and parallel trends.
- Papers to read 待讀: Sun & Abraham (2021, J. Econometrics); Callaway & Sant'Anna (2021, J. Econometrics); Roth (2022, AER: Insights) on pre-trend testing.
