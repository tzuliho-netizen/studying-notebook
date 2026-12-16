# Santos Silva & Tenreyro (2006), "The Log of Gravity"

**Citation 引用:** Santos Silva, J. M. C., and Silvana Tenreyro. 2006. "The Log of Gravity." *The Review of Economics and Statistics* 88(4): 641–658. DOI: [10.1162/rest.88.4.641](https://doi.org/10.1162/rest.88.4.641)
Free version 免費版本: [LSE Research Online](https://eprints.lse.ac.uk/2510/) · [RePEc page](https://ideas.repec.org/a/tpr/restat/v88y2006i4p641-658.html)
Verified 已查證: 2026-12-16

## Question 研究問題
Many models in economics are multiplicative, like the **gravity equation of trade**:
Trade_ij = exp(β0) · GDP_i^β1 · GDP_j^β2 · Distance_ij^β3 · η_ij
Researchers usually take logs and run OLS. **Is that correct?**
經濟學很多模型是乘法形式（例如貿易重力模型）。大家習慣取對數再跑 OLS，這樣做對嗎？

## Main argument 主要論點
1. **Jensen's inequality 詹森不等式:** E[log y] ≠ log E[y]. The mean of a log is not the log of the mean.
   對數的平均 ≠ 平均的對數。
2. When the error is **heteroskedastic** (its variance depends on X, which is very common), the log error is **correlated with X**. Then OLS on log(y) gives **biased elasticities** — not just wrong standard errors, wrong coefficients.
   當誤差有異質變異（很常見），取對數後誤差會和 X 相關，OLS 估出的彈性會有偏誤。
3. **Zeros 零值:** Many country pairs have zero trade. log(0) is undefined, so OLS drops them or uses log(y+1) — both can add more bias.
   很多國家之間貿易量為 0，取對數會刪掉或要加 1，都會造成偏誤。
4. **Solution 解法:** Estimate the model **in levels** with **PPML** (Poisson pseudo-maximum likelihood). It only needs the conditional mean E[y|X] = exp(Xβ) to be correct, it is consistent under heteroskedasticity, and it keeps the zeros.
   用 PPML 直接在水準值上估計：只要條件平均設定正確就一致，能處理異質變異，也保留 0。

## Method & evidence 方法與證據
- **Simulations 模擬:** under different kinds of heteroskedasticity, log-linear OLS is badly biased; PPML stays close to the true value.
- **Application 應用:** a cross-section of bilateral trade among many countries. PPML results differ a lot from log-OLS. In particular, log-OLS **overstates the role of geographic distance (proximity) and colonial ties** in trade.
  實證：log-OLS 高估了地理距離與殖民關係對貿易的影響。

## Why it matters 為什麼重要
- It is one of the most cited papers in applied economics. PPML is now the **standard estimator for gravity models** in trade.
- The lesson is **general**, not only for trade: any time you run OLS on log(y) and interpret β as an elasticity or % effect, heteroskedasticity can bias it.
  不只是貿易：任何用 log(y) 跑 OLS 並解讀成彈性的研究都可能有這個問題。
- It gives a simple answer to "what do I do with zeros?" → Poisson.

## How to apply it 如何應用到我的研究
- If my outcome is **skewed, has zeros, or is multiplicative** (trade, income, sales, enrollment, loans), try **PPML** as the main or robustness estimate.
- Report both log-OLS and PPML. If they differ a lot, heteroskedasticity or zeros may matter.
- Interpret β as % change in the **mean**: (e^β − 1)·100 %.
- Use robust / clustered SEs.
- Code: R `fixest::fepois()`, Stata `ppmlhdfe` → see [methods/03_ppml.md](../methods/03_ppml.md).

## Connection to other notes 與其他筆記的關聯
- [Chen & Roth (2024)](chen_roth_2024_logs_with_zeros.md): also recommends Poisson, but from a different angle (units and zeros in treatment effects).
- [Why log and log(y+1)](../methods/02_log_and_log1p.md)

## My questions / thoughts 我的疑問與想法
- (write here 寫在這裡)
