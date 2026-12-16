# Next Steps to Learn R / Stata 學習 R 或 Stata 的下一步

## Which one first? 先學哪一個？
| | R | Stata |
|---|---|---|
| Cost 費用 | Free 免費 | Paid license (check if your school has one 學校可能有授權) |
| Strength 優點 | Flexible, great graphs, free packages | Simple commands, very common in applied economics |
| Key packages 重要套件 | `fixest`, `tidyverse`, `did`, `modelsummary` | `reghdfe`, `ppmlhdfe`, `csdid`, `esttab` |

Tip 建議: If your department or advisor uses one, start with that one. If not, **R is free** and `fixest` does DID, PPML, and event studies in one package.
如果指導教授或系上常用哪一個就先學那個；不然 R 免費，而且 fixest 一個套件就能做 DID、PPML、事件研究。

## A 4-week plan 四週計畫
**Week 1 — Basics 基礎**
- Install: R + RStudio (or Stata). 安裝軟體。
- Load data, look at it, summary statistics. 讀資料、看資料、敘述統計。
- R: `read.csv()`, `head()`, `summary()`; Stata: `import delimited`, `describe`, `summarize`.

**Week 2 — Data cleaning 資料整理**
- Create variables, filter, merge, reshape. 新增變數、篩選、合併、轉換長寬格式。
- R: `dplyr::mutate()`, `filter()`, `left_join()`; Stata: `gen`, `keep if`, `merge`, `reshape`.

**Week 3 — Regressions 迴歸**
- OLS with fixed effects and clustered SEs.
- R: `feols(y ~ x | fe1 + fe2, cluster = ~id)`; Stata: `reghdfe y x, absorb(fe1 fe2) vce(cluster id)`.
- Make a regression table: R `etable()` or `modelsummary()`; Stata `esttab`.

**Week 4 — Methods from this notebook 本筆記的方法**
- DID + event study plot → [methods/01_did.md](../methods/01_did.md)
- PPML → [methods/03_ppml.md](../methods/03_ppml.md)
- Compare log(y), log(y+1), and PPML on the same data → [methods/02_log_and_log1p.md](../methods/02_log_and_log1p.md)

## Free resources 免費資源
- *R for Data Science* (Wickham et al.), free online book. https://r4ds.hadley.nz
- `fixest` introduction vignette (by Laurent Bergé), on CRAN.
- *Causal Inference: The Mixtape* (Scott Cunningham), free online, with R and Stata code for DID. https://mixtape.scunning.com
- Stata: built-in `help` command (e.g., `help reghdfe`) and UCLA OARC Stata pages.

## Practice idea 練習點子
Replicate a simple DID using public data (e.g., a replication package from AEA journals: openICPSR). 用公開的複製檔練習重現論文結果。

## My progress log 我的進度紀錄
| Date 日期 | What I learned 學到什麼 | Problems 問題 |
|---|---|---|
| | | |
