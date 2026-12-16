# Placebo Tests 安慰劑檢驗

## One-sentence idea 一句話說明
Run your model on a **fake treatment** where there should be **no effect**. If you still find an "effect", your method may be picking up something else.
用「假的處理」重跑模型，結果應該是「沒有效果」；如果還是有效果，代表可能有其他因素在干擾。

The name comes from medicine: a placebo is a sugar pill with no medicine in it.
名稱來自醫學的「安慰劑」（沒有藥效的糖錠）。

## When to use 適用情境
- Any causal design (DID, event study, regression discontinuity, IV) where a reader may ask: "Is this really the treatment, or something else?"
  任何因果推論設計，當別人可能質疑「真的是政策造成的嗎？」時。
- It is a **robustness check 穩健性檢查**, not a main result. Put it in the robustness section or appendix.
- Choose the type that answers the **specific worry** you have (see the table at the end). 依你擔心的問題選擇類型。

## How to read it 怎麼判讀
- Placebo ≈ 0 (not significant) → **good**. Your main result is more believable. 結果更可信。
- Placebo is significant → **warning**. Something else may drive your result (pre-trends, other policies, bad control group). 可能有其他因素干擾。
- A null placebo does not **prove** your result is causal; it only removes one alternative story. 不顯著不等於證明因果，只是排除一種解釋。

---

## Type 1. Fake timing 假時間（placebo in time）
**What 做法:** Pretend the event happened earlier (e.g., 2 years before the real date). Use **only pre-treatment data**, so no real effect is in the sample. The fake effect should be about 0.
假裝事件提早發生（例如提早 2 年），只用真正處理前的資料，假效果應接近 0。

**When to use 適用情境:**
- DID or event study with a **known event date** 有明確事件日期的 DID 或事件研究.
- You worry about **pre-existing trends**: treated units were already changing before treatment. 擔心處理前就已有趨勢。
- You have **several pre-treatment periods** (at least 3–4 years before). 需要足夠的處理前期數。
- Note: an event-study plot already shows pre-trends; fake timing is a simple version for a 2x2 DID or for readers who want one number.

```r
library(fixest)
pre <- subset(df, year < treat_year | is.na(treat_year))   # only pre-treatment data
pre$fake_post <- as.integer(!is.na(pre$treat_year) & pre$year >= pre$treat_year - 2)
feols(y ~ fake_post | school + year, data = pre, cluster = ~village)
```
```stata
keep if year < treat_year | missing(treat_year)
gen fake_post = !missing(treat_year) & year >= treat_year - 2
reghdfe y fake_post, absorb(school year) vce(cluster village)
```

## Type 2. Fake treated group 假處理組（randomization / permutation inference 隨機化推論）
**What 做法:** Randomly assign "treatment" to units (keep the same number of treated units and the same timing pattern), re-estimate, and repeat 500–1,000 times. This gives a distribution of fake effects. Your real estimate should be in the **far tail** of this distribution.
隨機指定處理組，重複 500–1,000 次，得到假效果的分配；真實估計值應落在分配的極端。

**When to use 適用情境:**
- **Few treated units or few clusters** (e.g., 1 state, 10 villages), where normal clustered standard errors are not reliable. 處理單位或群聚數太少，一般標準誤不可靠時。
- You want a **p-value that does not depend on large-sample theory** 不依賴大樣本理論的 p 值.
- Synthetic control studies (placebo-in-space) 合成控制法常用.
- p-value = share of fake estimates with |fake| ≥ |real|. p 值 = 假效果絕對值大於等於真實效果的比例。

```r
set.seed(123)
real <- coef(feols(y ~ treat_post | school + year, data = df, cluster = ~village))["treat_post"]
villages <- unique(df$village); n_treat <- length(unique(df$village[df$treated == 1]))
fake <- replicate(500, {
  fv <- sample(villages, n_treat)
  df$fake_tp <- as.integer(df$village %in% fv & df$post == 1)
  coef(feols(y ~ fake_tp | school + year, data = df))["fake_tp"]
})
mean(abs(fake) >= abs(real))   # randomization p-value
hist(fake); abline(v = real, col = "red")
```
```stata
ssc install ritest, replace
* permute treatment at the village level (cluster) 在村層級重新抽樣
ritest treated _b[treat_post], reps(500) cluster(village) seed(123): ///
    reghdfe y treat_post, absorb(school year) vce(cluster village)
```

## Type 3. Fake outcome or unaffected group 假結果變數／不受影響的群體
**What 做法:** Run the same model on an **outcome the treatment should not affect**, or on a **group that should not be affected**. The effect should be about 0.
用理論上不受影響的結果變數，或不應受影響的群體，重跑同一個模型。

**When to use 適用情境:**
- **Theory tells you** what should *not* change. 理論清楚告訴你哪些東西不應改變。
- You worry about **other events at the same time** (e.g., another policy, a road built in the same year), which would affect many outcomes or groups. 擔心同期有其他政策或事件。
- Examples 例子 (banking paper): enrollment in villages **far from** the new bank; outcomes decided **before** the bank opened; outcomes unrelated to banking.
- Weakness 限制: you must convince readers the placebo outcome really should be unaffected.

```r
feols(placebo_y ~ treat_post | school + year, data = df, cluster = ~village)
# unaffected group: same model on far-away villages
feols(y ~ treat_post | school + year, data = subset(df, far_village == 1), cluster = ~village)
```
```stata
reghdfe placebo_y treat_post, absorb(school year) vce(cluster village)
reghdfe y treat_post if far_village == 1, absorb(school year) vce(cluster village)
```

---

## Which placebo for which worry? 什麼情況用哪一種
| My worry 我擔心的問題 | Use 使用 |
|---|---|
| Treated group was already trending differently 處理前已有不同趨勢 | Type 1 fake timing (or event-study pre-trends) |
| Few treated units / clusters; are my SEs right? 處理單位少、標準誤可疑 | Type 2 randomization inference |
| Result is just chance / data mining? 只是巧合？ | Type 2 randomization inference |
| Another event happened at the same time 同期有其他事件 | Type 3 fake outcome / unaffected group |
| The effect should only work through one channel 只透過某個機制 | Type 3 (groups without that channel) |

## Common mistakes 常見錯誤
- Fake timing that overlaps the real treatment period, so a real effect leaks in. 假時間與真實處理期重疊。
- Randomizing at the wrong level (school instead of village) when treatment is at the village level. 隨機化層級錯誤。
- Choosing a placebo outcome that could actually be affected. 選到其實會受影響的假結果變數。
- Running many placebos and reporting only the "good" ones. 只報告結果好的檢驗。

## Related 相關
- [01 DID](01_did.md) · [04 Event study](04_event_study.md)
- Papers 論文: Abadie, Diamond & Hainmueller (2010, JASA) placebo-in-space for synthetic control; Young (2019, QJE) on randomization inference.
