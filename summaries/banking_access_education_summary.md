# Key Points: "Economic Opportunity Costs: Banking Access and Educational (Dis)Investment"
Agarwal, Chang, Ghosh, and Sarkar (November 2025, preliminary draft)

## 1. Research question
When a bank opens in a poor village that never had one, what happens to children's schooling?
- Banks bring loans, so families have more money. This could help kids stay in school (**income effect**).
- But loans also create more local jobs. Then a teenager's time becomes more valuable at work than at school (**substitution effect**).
- So which effect wins, and does it depend on the child's age?

Key term: **opportunity cost** = what you give up when you choose something. The opportunity cost of school is the money a teenager could earn by working instead.

## 2. Data and method
**Setting:** In 2013, the Reserve Bank of India told Regional Rural Banks (RRBs) to open at least 25% of their new branches in villages with no bank at all (small villages, under 10,000 people). Branches opened in different villages in different years (2014 to 2017).

**Data:**
- School data (DISE): about 305,000 schools in about 160,000 unbanked villages, 2011 to 2017. Enrollment by grade, gender, caste, and public/private school.
- Bank branch openings and branch-level credit (RBI).
- Census 2001 and 2011 (village population, literacy, workers).
- Firm entry and exit (Ministry of Corporate Affairs) and satellite nightlight data (a common measure of economic activity).
- 292 villages got a new bank branch. The rest are the comparison group.

**Method:** Staggered difference-in-differences (DiD).
- DiD = compare the change in treated villages (got a bank) with the change in control villages (no bank yet), before vs. after.
- "Staggered" = villages are treated at different times.
- Controls: school fixed effects, district-by-year fixed effects, and village-specific time trends.
- Checks: event study (no difference before the bank opened), newer staggered-DiD estimators, placebo tests, and different control groups.

## 3. Main findings
1. **Secondary enrollment (grades 9-12) falls by 13.4%** after a bank opens. That is about 21 fewer students per school. After 3 years, the total drop is about 31,700 students across the 292 villages.
2. **Primary enrollment (grades 1-8) rises by 3.1%** (about 3 more students per school). Young children cannot work much, and families now have more money. But the gain fades in grades 6-8.
3. **More credit means bigger effects.** In high-credit villages, secondary enrollment falls 16.1%. In low-credit villages, the effect is not significant.
4. **Farm credit matters most.** Where most loans go to agriculture, secondary enrollment falls 23.5%. Farm work is labor-intensive and seasonal, so teenagers are useful workers.
5. **The local economy grows.** Firm entry rises 8.3%, firm exit falls 8.4%, and minimum nightlight rises 1.2%.
6. **Who is hurt most?**
   - Low-literacy villages: secondary enrollment falls 22.8%. High-literacy villages: smaller, not significant drop. (Strong education culture protects kids.)
   - Villages with many marginal workers (people with unstable work, under 6 months a year): secondary enrollment falls 28.1%.
   - Lower-performing students drop out more.
   - Effects are similar for boys and girls, and for different castes. The secondary drop happens in public schools. The primary gain happens in private schools.

## 4. Contributions
- Most past studies find that banks **help** education. This paper shows a **negative** effect for teenagers.
- It shows an **age-specific trade-off**: good for young kids, bad for older kids.
- It supports the theory of an **inverse U-shape** between family income and child labor (Basu, Das and Dutta, 2010): for very poor families, a small rise in economic opportunity can increase child labor.
- It uses a clean setting: villages with **zero** banks before, and banks that open for policy reasons, not profit.
- Policy message: financial inclusion should come with support for older students, like conditional cash transfers or subsidies for secondary school.

## 5. Limitations (my own reading; the paper does not list them directly)
- **Small treated group:** only 292 treated villages out of about 160,000.
- **No direct child labor data:** the paper sees fewer students, but it does not directly see teenagers working. Some may have moved to schools in other villages.
- **Short pre-period for secondary data:** grade 9+ data starts only in 2013, so the "before" period for secondary school is short.
- **Short time window:** only up to 3 years after the bank opens. We do not know the long-run effect on adult income.
- **Credit data only to 2016** (259 villages), and firm data covers only registered firms. Many rural businesses are informal.
- **External validity:** results come from rural India and one type of bank (RRBs). They may differ in other places.
- **Preliminary draft:** numbers may change in the final version.
