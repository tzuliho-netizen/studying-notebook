# Chen & Roth (2024), "Logs with Zeros? Some Problems and Solutions"

**Citation 引用:** Chen, Jiafeng, and Jonathan Roth. 2024. "Logs with Zeros? Some Problems and Solutions." *The Quarterly Journal of Economics* 139(2): 891–936. DOI: [10.1093/qje/qjad054](https://doi.org/10.1093/qje/qjad054)
Free version 免費版本: [arXiv 2212.06080](https://arxiv.org/abs/2212.06080) · [RePEc page](https://ideas.repec.org/a/oup/qjecon/v139y2024i2p891-936..html)
Verified 已查證: 2026-12-16

## Question 研究問題
When an outcome can be **zero** (earnings, patents, hospital visits, loans), researchers often use **log(1 + y)** or **arcsinh(y)** and read the treatment effect as a **% effect**. **Is that valid?**
當結果變數可能為 0，大家常用 log(1+y) 或 arcsinh(y)，並把係數解讀為百分比效果。這樣對嗎？

## Main argument 主要論點
1. **Units problem 單位問題:** If the treatment changes **whether y is zero** (the extensive margin, 外延邊際), the average treatment effect on log(1+y) or arcsinh(y) **depends on the units of y**. By rescaling y (e.g., dollars → cents), you can get **a treatment effect of any size**.
   如果處理會改變 y 是否為 0，log(1+y) 的效果會隨單位改變；只要換單位，就可以得到任何大小的效果。
   - Intuition 直覺: a move from 0 to positive is worth log(1+y) − 0. If y is measured in bigger numbers (cents), this jump becomes huge. So the estimate mostly reflects your choice of units.
2. **So these are not % effects 所以不是百分比效果.** They should not be interpreted as percentage changes.
3. **A "trilemma" 三難困境:** When outcomes can be zero, **no** treatment-effect parameter can have all three properties:
   (a) an **average of individual-level effects** 個體效果的平均,
   (b) **invariant to the units** of y 不受單位影響,
   (c) **point identified** from the data (the marginal distributions of potential outcomes) 可以從資料點識別.
   You must give up one. 必須放棄其中一個。

## Suggested solutions 建議解法 (each gives up one property)
| Option 選項 | Idea 想法 | Gives up 放棄 |
|---|---|---|
| **1. % effect on the mean (Poisson)** | Target E[Y(1)]/E[Y(0)] − 1. Estimate with **Poisson / PPML**. | (a) not an average of individual % effects |
| **2. Choose the value of the extensive margin** | Use m(y) = log(y) if y > 0 and m(0) = −x, where **you decide** how much a move from 0 to 1 is worth (e.g., x = 0.1 means 0 → 1 counts like a 10% increase). Report results for several x. | (b) depends on your choice, but now explicit |
| **3. Separate the margins** | Estimate the extensive margin (effect on P(y > 0)) and the intensive margin (effect on log y for people who would be positive anyway), using **bounds** (e.g., Lee bounds) for the intensive margin. | (c) only bounds, not a point estimate |

The authors show these options in **three applications** (re-analyses of published studies). 作者用三個實證應用示範。

## Why it matters 為什麼重要
- log(1+y) and arcsinh(y) were (and are) very common in top journals. This paper shows many such estimates are **hard to interpret**.
  很多頂尖期刊的論文都用 log(1+y)，這篇指出它們的解釋有問題。
- It gives a clear **checklist**: if zeros exist and the treatment can move people from zero, don't call log(1+y) effects "percent".
- Referees now often ask about it. 審稿人現在常常會問這個問題。

## How to apply it 如何應用到我的研究
1. **Check zeros 檢查 0:** what share of y is zero? Does treatment change that share?
2. If yes 若是:
   - Main spec 主要設定: **Poisson / PPML** → % change in the average outcome. (`fepois` / `ppmlhdfe`)
   - Also report the **extensive margin**: regress 1(y > 0) on treatment (linear probability model).
   - Optionally report results with an explicit value for 0 → 1 (option 2).
3. **Quick diagnostic 快速檢查:** re-estimate log(1 + y) with y × 100. If β changes a lot, your log(1+y) result is driven by units.
4. If there are **no zeros**, log(y) is fine (this problem does not arise).

## Example connection 例子
- In the Agarwal et al. (2025) banking paper, enrollment per school is rarely zero, so log(enrollment) is less of a concern. But for outcomes like "number of new firms in a village" (often zero), PPML would be the safer choice.
  （這是我的判斷，不是論文內容。）

## Connection to other notes 與其他筆記的關聯
- [Santos Silva & Tenreyro (2006)](santos_silva_tenreyro_2006_log_of_gravity.md): Poisson for a different reason (heteroskedasticity).
- [Why log and log(y+1)](../methods/02_log_and_log1p.md) · [PPML](../methods/03_ppml.md)

## My questions / thoughts 我的疑問與想法
- (write here 寫在這裡)
