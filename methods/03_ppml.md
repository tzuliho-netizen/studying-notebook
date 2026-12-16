# PPML: Poisson Pseudo-Maximum Likelihood 泊松擬最大概似估計

## One-sentence idea 一句話說明
Model the outcome **in levels** as `E[y | X] = exp(Xβ)`, and estimate β with a Poisson regression. It works with zeros and still gives a % interpretation.
直接對 y（不取對數）建立 `y = exp(Xβ)` 的模型，用 Poisson 迴歸估計。可以處理 0，又能解讀成百分比。

## When to use 適用情境
- y is **non-negative** with **many zeros** (trade flows, patents, loans, hours) and you want a **% effect on the mean**. y 非負且有很多 0，想要百分比效果。
- **Gravity models** of trade (standard method since Santos Silva & Tenreyro 2006). 貿易引力模型。
- You suspect **heteroskedasticity** would bias log-linear OLS. 擔心異質變異使對數 OLS 有偏誤。
- Works with fixed effects and DID (`fepois` / `ppmlhdfe`). 可搭配固定效果與 DID。
- Not a good fit 不適合: y can be negative; or you care about the median / distribution, not the mean.

## Why "pseudo" 為什麼叫「擬」？
- y does **not** need to be a count or follow a Poisson distribution. y can be trade dollars, income, enrollment.
  y 不需要是計數資料，也不需要服從 Poisson 分配。
- We only need the **mean** to be correct: E[y|X] = exp(Xβ). 只要「條件平均」設定正確就好。

## Main advantages 主要優點
1. **Handles zeros 可以處理 0**: no log of y is taken, so zeros stay in. 不需要對 y 取對數。
2. **Percent interpretation 百分比解讀**: a one-unit change in X changes E[y] by **(e^β − 1)·100 %**.
   - Example: β = 0.20 → e^0.20 − 1 = 22.1%.
   - For log(x) on the right side, β is an elasticity 彈性.
3. **Robust to heteroskedasticity 對異質變異穩健**: log-linear OLS can be biased under heteroskedasticity (Jensen's inequality). PPML is consistent. → see [Santos Silva & Tenreyro 2006](../papers/santos_silva_tenreyro_2006_log_of_gravity.md).
4. **Unit-free 不受單位影響**: multiplying y by 1,000 does not change β. (Unlike log(y+1).)
5. Measures the % change in the **mean** of y — what Chen & Roth (2024) call a normalized ATE in levels.

## Important details 重要細節
- **Use robust or clustered standard errors 用穩健／群聚標準誤.** The Poisson variance assumption (variance = mean) is usually wrong, so default SEs are wrong.
- **Always-zero fixed-effect groups are dropped 全為 0 的固定效果組會被刪掉.** If a school (or country pair) has y = 0 in every year, its fixed effect cannot be estimated, so it adds no information. Software drops it automatically. The sample size you see will be smaller — this is normal.
  如果某個群組 y 全部是 0，它不提供資訊，軟體會自動刪除；樣本數變少是正常的。
- **Separation 分離問題**: some regressors can perfectly predict zeros; `ppmlhdfe` detects and handles this.
- Coefficients are on the **mean**, not on the median or on log(y). Interpret as % change in average y.

## Use in DID 用在 DID
Replace `feols(log_y ~ ...)` with `fepois(y ~ ...)`. β is the % change in the average outcome due to treatment.

## R code (fixest)
```r
library(fixest)

# PPML with fixed effects, clustered SEs
m <- fepois(y ~ treat_post | school + year,
            data = df, cluster = ~village)
summary(m)
exp(coef(m)["treat_post"]) - 1   # % effect 百分比效果

# Gravity example 重力模型例子
g <- fepois(trade ~ log(dist) + rta | exporter^year + importer^year,
            data = trade_df, cluster = ~pair)
etable(g)
```

## Stata code
```stata
* install once
ssc install ftools, replace
ssc install reghdfe, replace
ssc install ppmlhdfe, replace

* PPML with fixed effects, clustered SEs
ppmlhdfe y treat_post, absorb(school year) vce(cluster village)
display exp(_b[treat_post]) - 1      // % effect

* Gravity example
ppmlhdfe trade ln_dist rta, absorb(exporter#year importer#year) vce(cluster pair)
```
- `ppmlhdfe`: Correia, Guimarães & Zylkin (2020), *Stata Journal*.
- Older command by Santos Silva & Tenreyro: `ppml` (no high-dimensional FE).

## Common mistakes 常見錯誤
- Reading β as "β·100 %" when β is large. Use e^β − 1.
- Using default (non-robust) SEs.
- Being surprised that observations were dropped (always-zero groups).
