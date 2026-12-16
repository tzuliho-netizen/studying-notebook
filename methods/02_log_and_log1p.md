# Why use log and log(y+1)? 為什麼要取對數？

## One-sentence idea 一句話說明
Taking logs turns **level changes** into **percentage changes**, which are easier to compare.
取對數可以把「絕對變化」變成「百分比變化」，比較容易比較。

## When to use 適用情境
- **log(y):** y is always > 0 and you want a **% effect** or an **elasticity**; y is skewed (income, trade, firm size). y 全為正，想要百分比效果或彈性。
- **log(y+1) / arcsinh(y):** only as a quick check when zeros are **few** and the treatment does not move units from 0 to positive. 只有少數 0 時作為簡單檢查。
- Not a good fit 不適合: many zeros and you care about a % effect → use **PPML** ([03](03_ppml.md)) instead.

## Four reasons to use log(y) 用 log(y) 的四個理由
1. **Percent interpretation 百分比解讀**
   In `log(y) = α + βX`, a one-unit increase in X changes y by about **100·β %**.
   (Exact 精確: **(e^β − 1)·100 %**. For small β they are almost the same.)
   - Example: β = 0.05 → about 5%. β = −0.144 → e^−0.144 − 1 = −13.4%.
2. **Compare across different scales 不同規模可比較**
   A +10 student change means a lot for a school of 50, little for a school of 2,000. A % change is fair to both.
   大學校與小學校用百分比比較才公平。
3. **Reduce skew 減少偏態**
   Income, trade, firm size have long right tails. Logs make the distribution closer to normal and reduce the power of outliers.
   所得、貿易量等右偏嚴重，取對數後比較對稱，極端值影響變小。
4. **Elasticity 彈性**
   `log(y) = β·log(x)` → β is an elasticity: 1% more x → β% more y.

## Why log(y + 1)? 為什麼要加 1？
- log(0) is **undefined** (−∞). 0 不能取對數。
- Many outcomes have zeros: trade between two countries, patents, number of loans, hours worked.
- Adding 1 keeps the zeros in the sample: log(0 + 1) = 0. 加 1 可以保留 0 的觀察值。
- Similar trick: **arcsinh(y)** = log(y + √(y²+1)) (inverse hyperbolic sine, 反雙曲正弦).

## ⚠️ Warning: log(y+1) depends on units 警告：結果會隨單位改變
If some y are zero, the estimate from log(y+1) **changes when you change the units** of y.
如果有 0，改變 y 的單位（元 vs 千元、人 vs 千人）會改變估計值。

- Why 原因: going from 0 → 1 dollar and 0 → 1,000 dollars look very different in log(y+1), but they are the same change in "thousands of dollars".
- So the β is **not a real percentage effect** when the treatment moves people from zero to positive (extensive margin, 外延邊際).
- Chen & Roth (2024) prove this formally → see [papers/chen_roth_2024](../papers/chen_roth_2024_logs_with_zeros.md).
- Simple check 簡單檢查: re-run with y×100 or y/1000. If β changes a lot, you have this problem.

## What to do instead 替代做法
| Situation 情況 | Suggested method 建議方法 |
|---|---|
| No zeros 沒有 0 | log(y) with OLS is fine |
| Zeros, want a % effect on the mean 有 0，想要百分比效果 | **PPML / Poisson** → [03_ppml.md](03_ppml.md) |
| Care about zero vs positive 關心「有沒有」| Estimate extensive margin (y>0) and intensive margin separately 分開估計外延與內延邊際 |
| Want a log-like measure with zeros | Choose an explicit value for 0 → 1 change (Chen & Roth) |

## R / Stata quick code
```r
df$log_y   <- log(df$y)        # drops zeros (becomes -Inf), careful!
df$log1p_y <- log1p(df$y)      # log(y + 1)
exp(coef(m)["x"]) - 1          # exact % effect
```
```stata
gen log_y   = ln(y)            // missing if y == 0
gen log1p_y = ln(y + 1)
display exp(_b[x]) - 1         // exact % effect
```
