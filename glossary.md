# Glossary 名詞小辭典
Add new terms in alphabetical order. 依字母順序新增。

- **Abnormal return (AR)** 異常報酬: actual stock return − expected return (finance event study). → methods/04_event_study.md
- **arcsinh(y)** 反雙曲正弦: log(y + √(y²+1)); like log but defined at 0. Same units problem as log(1+y).
- **ATE (average treatment effect)** 平均處理效果: average effect of a treatment across units.
- **Base period** 基期: the omitted period (usually t = −1) that other event-study coefficients are compared to.
- **CAR (cumulative abnormal return)** 累積異常報酬: sum of abnormal returns over the event window.
- **Clustered standard errors** 群聚標準誤: SEs that allow errors to be correlated within a group (e.g., village).
- **DID (difference-in-differences)** 差異中的差異: compare the change in treated vs control units. → methods/01_did.md
- **Elasticity** 彈性: % change in y from a 1% change in x.
- **Event study** 事件研究法: estimates effects for each period before/after treatment; checks pre-trends. → methods/04_event_study.md
- **Extensive margin** 外延邊際: change in whether y > 0 (from zero to positive).
- **Fixed effects (FE)** 固定效果: dummies that absorb constant differences across units or years.
- **Heteroskedasticity** 異質變異: error variance changes with X.
- **Intensive margin** 內延邊際: change in the size of y among those with y > 0.
- **Jensen's inequality** 詹森不等式: for concave log, E[log y] ≤ log E[y].
- **Parallel trends** 平行趨勢: without treatment, treated and control would move the same way.
- **Placebo test** 安慰劑檢驗: rerun the model with a fake treatment (time, group, or outcome); expect no effect. → methods/05_placebo_tests.md
- **PPML** 泊松擬最大概似估計: Poisson regression for E[y|X] = exp(Xβ); handles zeros. → methods/03_ppml.md
- **Pre-trends** 事前趨勢: differences between groups before treatment; should be close to 0.
- **Randomization inference** 隨機化推論: p-value from re-assigning treatment at random many times.
- **Relative time (rel_time)** 相對事件時間: year − treatment year.
- **Robustness check** 穩健性檢查: extra test showing the main result holds under other choices.
- **Staggered DID** 交錯／分批 DID: units treated at different times.
- **TWFE (two-way fixed effects)** 雙向固定效果: regression with unit and time FE.
