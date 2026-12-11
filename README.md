# India CPI Inflation Analysis (Advanced Excel)

An Excel case study on India's Consumer Price Index (CPI), Jan 2013 – May 2023, written for the National Statistical Office. The question behind it: **what drives India's retail inflation?** It covers which categories weigh most, how inflation moved year to year, what happened to food prices recently, and how COVID-19 and crude oil prices affected the index.

Done as a case study in the Coding Ninjas *Data Analytics with GenAI* program.

**File:** `CPI_case_study_final.xlsx`  
**Tools:** Microsoft Excel (AVERAGEIFS, INDEX-MATCH, CORREL, COUNT, ISNUMBER, AND, TRIM, line and column charts)  
**Data:** MoSPI CPI (Rural, Urban and Rural+Urban; 27 category columns). Brent crude monthly average (US$/bbl) was used as a proxy for the Indian crude basket in Q5.

---

## Key findings

| # | Question | Finding |
|---|---|---|
| Q1 | Which broad bucket contributes most to CPI (May 2023)? | **Food, at 49.6%** of the basket. It holds 12 of the 24 categories, and every other bucket is at 4–9%. |
| Q2 | Year-on-year inflation since 2017: which year was highest? | **2022, at 6.6%**, linked to the oil and food price shock after the Russia–Ukraine war. 2020 was close at 6.3%. |
| Q3 | Food inflation, 12 months ending May 2023 | The food bucket rose **3.0%**. The highest month was **Jun 2022 (+1.04%)** and the lowest was **Feb 2023 (−0.66%)**. **Spices** added the most (+33.1 points). Oils and fats (−32.4) and vegetables (−13.9) pulled it down. |
| Q4 | Inflation before vs after COVID (Mar 2020) | **Transport inflation more than doubled (5.2% → 11.4%)** and health rose (4.2% → 6.3%). Food eased (9.5% → 4.3%) and the overall index slowed (6.6% → 5.0%). |
| Q5 | Which category moves most with crude oil (2021–2023, MoM)? | **Oils and fats (r = 0.44)**, then meat and fish (r = 0.42). Fuel and transport were weakly linked (r ≈ 0.15), likely because fuel prices are government-controlled. |

---

## Data quality checks and fixes

The raw data was audited before any analysis. The **Data Checks** sheet counts the months per year and the numbers per column. The **Notes** sheet lists each issue and its fix.

| Issue | What was found | Fix |
|---|---|---|
| Missing month | April 2019 absent (124 of 125 months) | Inserted; filled with the average of March and May 2019 |
| COVID lockdown gaps | May 2020 "NA" in all columns; April 2020 "NA" in 13 | Filled with neighbouring-month averages or equal steps from March to June |
| Copied row | July 2020 identical to June 2020 in all 27 columns | Treated as missing; filled with the average of June and August |
| Text in number columns | "NA" and "-" stored as text | Found with ISNUMBER and handled during filling |
| Month spelling | "Marcrh", trailing spaces | Cleaned month column (TRIM + typo fix) and a real Date column |
| Near-identical months | Oct/Nov 2018, Aug/Sep 2021, Feb/Mar 2023 | Left unchanged (an error can't be proven) and noted |
| Rural Housing | Never reported | Analysis uses the Rural+Urban sector only |
| Subtotal columns | Food and beverages, Clothing and footwear, General index are combined indices | Never added together with their parts |

---

## Workbook structure

| Sheet | Contents |
|---|---|
| Objective | Business objective, plus each question's hypothesis, metric (y-variable) and result |
| Raw data | Original data, kept untouched apart from two helper columns |
| Data Checks | Counts of months and values per column, to show the gaps before cleaning |
| RU_Sheet | Cleaned Rural+Urban data that all analysis sheets read from |
| Q1 – Q5 | One sheet per question: objective, hypothesis, caveats, live formulas and one chart with a finding title |
| Hygiene | Checks run on the workbook: shares add to 100%, parts add to totals, results match real events |
| Notes | Every data issue, how it was found and how it was fixed |

---

## Assumptions and limitations

- **Equal weights** across categories (the case-study rule), so a bucket's share depends on how many categories it has. This differs from the official CPI weights.
- **2023 is a partial year**, so it is compared Jan–May 2023 vs Jan–May 2022.
- **Imputed months** (Apr 2019, Apr–Jul 2020) are estimates. Q4 uses only real months as its end points.
- **Correlation is not causation.** Q5 covers 28 months and ignores possible time lags.
- **Brent is a proxy** for the Indian crude basket, which wasn't in the dataset.
