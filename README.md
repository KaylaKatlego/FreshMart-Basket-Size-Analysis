# FreshMart Supermarkets | Basket Size Analysis

**Author:** Katlego Leroala  
**Programme:** BrightLearn Data & AI Academy  
**Analysis period:** January-December 2025  
**Tools:** Python, pandas, NumPy, Matplotlib, Seaborn and Databricks

## Project overview

FreshMart is a fictional national grocery chain operating 42 stores across Gauteng, Western Cape and KwaZulu-Natal. Management reported an increase in footfall without corresponding sales growth. The purpose of this project is to investigate whether average basket value (ABV) declined, identify which stores and customer segments were most affected, test possible explanations and recommend practical interventions.

This is a descriptive and diagnostic business analysis project using a representative 2025 transaction extract. The data does not represent full company turnover or measured footfall.

## Repository structure

| Folder | Contents |
|---|---|
| [1. Project Description & Raw Data](1.%20Project%20Description%20%26%20Raw%20Data/) | Business problem, objectives, source workbook and data dictionary |
| [2. Project Planning](2.%20Project%20Planning/) | Proposed workflow, hypotheses and deliverables |
| [3. Data Processing](3.%20Data%20Processing/) | Reproducible Python notebook, dependencies and run instructions |
| [4. Project Presentation](4.%20Project%20Presentation/) | Written report (PDF) and executive presentation (PPTX) |

## Dataset

- **64,330 transactions** (January–December 2025).
- **42 stores** (three provinces and three store formats).
- **119 recorded stockout events** (September–December 2025).
- The tables are joined using the unique store identifier, `store_id`.
- The source workbook includes the original Transactions, Stores, Stockouts and Data_Dictionary sheets.

## Analytical approach

1. Define the business problem, stakeholders and five testable hypotheses.
2. Profile the data, validate identifiers and relationships, and treat legitimate missing values.
3. Create month, half-year, shopping-day and basket-size fields.
4. Compare H1 with H2 and examine monthly performance, regions, formats, loyalty groups and stores.
5. Investigate the basket-size mix, competitor opening dates and stockout events using matched comparisons.
6. Consolidate findings and propose prioritised actions with measurable targets.

## Key findings

| Metric | H1 (Jan–Jun) | H2 (Jul–Dec) | Change |
|---|---:|---:|---:|
| Sampled transactions | 31,109 | 33,221 | +6.79% |
| Sample revenue (ZAR) | R9,022,059.33 | R8,674,054.67 | −3.86% |
| Average basket value | R290.01 | R261.10 | −9.97% |
| Average items per basket | 14.22 | 12.72 | −10.56% |
| Realised revenue per item | R20.39 | R20.52 | +0.66% |

- 41 of 42 stores experienced a decline in average basket value.
- A shift towards smaller baskets accounts arithmetically for 91.3% of the R28.91 decline under the selected basket-band decomposition.
- After recorded competitor openings, exposed stores experienced an additional R46.10 decline relative to matched controls.
- Recorded Household Cleaning stockout weekends had mean daily ABV R23.89 lower than matched same-date controls.

The comparison evidence is observational; it does not establish a causal effect. Product pricing, margins, full sales, actual footfall and prior-year data are unavailable.

## Recommendations

- Test basket-building offers and complementary-product displays in affected stores.
- Pilot targeted pricing and value changes in competitor-exposed stores.
- Improve weekend Household Cleaning replenishment at the six stores with recorded events.

Monitor pilot results through weekly ABV, items per basket, transaction volume, basket-band shares, stockout events, gross margin and promotion cost, using matched controls where possible.

## Deliverables

- [Python analysis notebook](3.%20Data%20Processing/Leroala_K_FreshMart_Analysis.ipynb)
- [Written report](4.%20Project%20Presentation/Leroala_K_FreshMart_Written_Report.pdf)
- [Executive presentation](4.%20Project%20Presentation/Leroala_K_FreshMart_Executive_Presentation.pptx)

For instructions to run the notebook locally or in Databricks, see the [Data Processing guide](3.%20Data%20Processing/README.md).

**Data acknowledgement:** BrightLearn Data & AI Academy provided the FreshMart case study, representative dataset and data dictionary for educational use.
