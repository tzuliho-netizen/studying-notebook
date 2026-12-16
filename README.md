# My Learning Notebook 我的學習筆記

A personal notebook for econometrics, papers, and R/Stata.
個人學習筆記：計量方法、論文筆記、R/Stata 程式。

Last updated 最後更新: 2026-12-16

## How this notebook is organized 筆記結構

| Folder 資料夾 | What goes here 內容 |
|---|---|
| `methods/` | Econometric methods, one file per method 計量方法（一個方法一個檔案） |
| `papers/` | Notes on papers I read 論文筆記 |
| `coding/` | R and Stata learning notes and code 程式學習 |
| `glossary.md` | Short definitions of key terms 名詞小辭典 |
| `summaries/` | Full paper summaries, Word files, and slides 論文摘要、Word 檔與簡報 |

## Index 目錄

### Methods 方法
1. [Difference-in-differences (DID) 差異中的差異](methods/01_did.md)
2. [Why use log and log(y+1)? 為什麼要取對數](methods/02_log_and_log1p.md)
3. [PPML (Poisson pseudo-maximum likelihood) 泊松擬最大概似估計](methods/03_ppml.md)
4. [Event study 事件研究法](methods/04_event_study.md)
5. [Placebo tests 安慰劑檢驗](methods/05_placebo_tests.md)

### Papers 論文
1. [Santos Silva & Tenreyro (2006), "The Log of Gravity"](papers/santos_silva_tenreyro_2006_log_of_gravity.md)
2. [Chen & Roth (2024), "Logs with Zeros? Some Problems and Solutions"](papers/chen_roth_2024_logs_with_zeros.md)
3. Agarwal et al. (2025), banking access and education: [summary](summaries/banking_access_education_summary.md) (also [Word](summaries/banking_access_education_bilingual.docx) and [slides](summaries/banking_access_education_slides_white.pptx))

### Coding 程式
1. [Next steps to learn R / Stata 學習 R/Stata 的下一步](coding/r_stata_next_steps.md)

### Glossary 名詞
- [glossary.md](glossary.md)

## How to add a new entry 如何新增筆記

1. Pick the folder (methods, papers, or coding). 選資料夾。
2. Name the file with a number or author_year, e.g. `methods/04_event_study.md`, `papers/callaway_santanna_2021.md`.
3. Copy the template below. 複製下面的範本。
4. Add one line to the Index above. 在上面目錄加一行。

### Template for a method 方法範本
```
# Method name 中文名稱
## One-sentence idea 一句話說明
## When to use it 什麼時候用
## Key assumption(s) 關鍵假設
## How to read the result 如何解讀結果
## Example 例子
## R code / Stata code
## Common mistakes 常見錯誤
## Related papers 相關論文
```

### Template for a paper 論文範本
```
# Author (Year), "Title"
Journal, volume(issue), pages. Link:
## Question 研究問題
## Main argument 主要論點
## Method & data 方法與資料
## Key results 主要結果
## Why it matters 為什麼重要
## How to apply it 如何應用
## My questions / thoughts 我的疑問與想法
```
