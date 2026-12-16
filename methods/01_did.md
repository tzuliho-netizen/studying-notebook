# Difference-in-Differences (DID) 差異中的差異

## One-sentence idea 一句話說明
Compare **how much the treated group changed** with **how much the control group changed** over the same time.
比較「處理組的變化」和「控制組的變化」，兩個變化的差就是政策效果。

## When to use 適用情境
- A policy or event hits **some units but not others** (treated vs control). 政策只影響部分單位。
- You have data **before and after** the event for both groups (panel or repeated cross-section). 兩組都有事前與事後資料。
- Treatment is **not random**, but you believe the two groups would have moved in parallel without it. 處理非隨機，但相信平行趨勢成立。
- Not a good fit 不適合: no clean control group, or groups were already trending apart before the event.
- If treatment starts in **different years** for different units → use the staggered DID estimators below.

## The basic 2x2 formula 基本 2x2 公式

|  | Before 之前 | After 之後 | Change 變化 |
|---|---|---|---|
| Treated 處理組 | A | B | B − A |
| Control 控制組 | C | D | D − C |

**DID effect = (B − A) − (D − C)**

- (B − A) mixes the policy effect + things that change over time for everyone.
  處理組的變化 = 政策效果 + 所有人都會有的時間趨勢。
- (D − C) shows only the common time change.
  控制組的變化只有時間趨勢。
- Subtracting removes the common trend. 相減後就把共同趨勢去掉。

## Key assumption: parallel trends 平行趨勢假設
Without the treatment, the treated group would have changed **the same way** as the control group.
如果沒有政策，處理組和控制組的變化趨勢會一樣。

- We **cannot test it directly** (we never see the treated group without treatment after treatment).
  無法直接檢驗（因為看不到「反事實」）。
- We check it **indirectly** with an **event study**: before treatment, the two groups should not differ in trend (pre-trends close to zero).
  用事件研究法間接檢查：處理前，兩組的差異應該接近零。

## Regression form 迴歸寫法
y_it = α_i + λ_t + β · (Treat_i × Post_t) + ε_it

- α_i = unit fixed effects 個體固定效果（例如每個學校）
- λ_t = time fixed effects 時間固定效果（每年）
- β = DID effect 政策效果
- This is called **TWFE** (two-way fixed effects) 雙向固定效果。

## Staggered timing 分批處理（交錯時間）
Units get treated in **different years**. 不同單位在不同年份接受處理。

- Example: banks open in some villages in 2014, others in 2015, 2016, 2017.
- Problem 問題: simple TWFE can be **biased** when effects change over time, because already-treated units are used as "controls" for later-treated units.
  如果效果隨時間改變，簡單 TWFE 會有偏誤，因為「早處理的」被拿來當「晚處理的」控制組。
- Solutions 解法 (newer estimators 新方法):
  - Callaway & Sant'Anna (2021)
  - Sun & Abraham (2021)
  - de Chaisemartin & D'Haultfœuille (2020)
  - Borusyak, Jaravel & Spiess (2024) imputation 插補法
- Good practice 好習慣: show TWFE **and** one new estimator; check they give similar answers.

## Example from my reading 例子：印度村莊開設銀行
Agarwal, Chang, Ghosh & Sarkar (2025), "Economic Opportunity Costs: Banking Access and Educational (Dis)Investment."
- Treatment 處理: a Regional Rural Bank branch opens in a village that had no bank (2014–2017, staggered).
- Control 控制組: unbanked villages that did not get a bank (yet).
- Outcome 結果: school enrollment (log).
- Result 結果: secondary enrollment falls about 13.4%; primary enrollment rises about 3.1%.
- Checks 檢查: event study (no pre-trends), new staggered-DID estimators, placebo tests.
- Full summary 完整摘要: `../summaries/banking_access_education_summary.md`

## R code (fixest)
```r
library(fixest)

# Basic TWFE DID
m1 <- feols(log_enroll ~ treat_post | school + year,
            data = df, cluster = ~village)
summary(m1)

# Event study: rel_time = year - treatment year; never-treated get a value like -1000
m2 <- feols(log_enroll ~ i(rel_time, ref = c(-1, -1000)) | school + year,
            data = df, cluster = ~village)
iplot(m2)   # plot the event-study coefficients 畫事件研究圖

# Staggered DID: Sun & Abraham (2021), built into fixest
# cohort = first treatment year (never-treated: a large number like 10000)
m3 <- feols(log_enroll ~ sunab(cohort, year) | school + year,
            data = df, cluster = ~village)
summary(m3, agg = "ATT")
```

## Stata code
```stata
* install once 先安裝一次
ssc install reghdfe, replace
ssc install ftools, replace

* Basic TWFE DID
reghdfe log_enroll treat_post, absorb(school year) vce(cluster village)

* Staggered DID: Callaway & Sant'Anna
ssc install csdid, replace
ssc install drdid, replace
* gvar = first treatment year (0 for never-treated)
csdid log_enroll, ivar(school) time(year) gvar(gvar) notyet
estat simple     // overall ATT 整體平均效果
estat event      // event-study 事件研究
```

## Common mistakes 常見錯誤
- Not clustering standard errors at the treatment level (e.g., village). 標準誤沒有在處理層級做群聚。
- Using simple TWFE with staggered timing without checking new estimators.
- Only showing a significant result, not the event-study plot. 沒有畫事件研究圖。

## Related 相關
- [02 log and log(y+1)](02_log_and_log1p.md): why outcomes are often in logs.
