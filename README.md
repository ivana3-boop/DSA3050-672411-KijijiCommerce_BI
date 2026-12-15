# Kijiji Commerce Business Intelligence (`DSA3050-672411-KijijiCommerce_BI`)

## Project Overview
End-to-end Power BI business intelligence solution for **Kijiji Commerce**, covering data profiling and cleaning in Power Query, star-like dimensional modeling with a `Calendar` table, 14 DAX measures in `_Measures`, manual spot-check validation, a 4-page interactive dashboard, and an executive summary report.

## Repository Structure
- `data/raw/` — Untouched raw CSV source files and data dictionary/rules.
- `powerbi/Kijiji_Commerce_Management_Report.pbix` — Power BI Desktop model and 4-page report.
- `docs/data_quality_log.md` — Part A profiling, transformations, and validation log.
- `docs/model_design.md` — Part B schema, relationships, `Calendar`, and grain protection documentation.
- `docs/dax_measures.md` — Part C DAX measure definitions and filter-context notes.
- `docs/validation_tests.md` — Part C manual spot checks comparing source math against Power BI visuals.
- `docs/executive_summary.pdf` — Part E 2–4 page executive summary with 5 insights and 4 prioritized actions.
- `screenshots/` — Evidence captures for Power Query, Model View, and all four dashboard pages.

## Key Business & Modeling Rules
- Commercial sales, profit, and order-count KPIs evaluate `orders[OrderStatus] = "Completed"` along `Calendar[Date] -> orders[OrderDate]` (excluding shipping and cancelled orders).
- Blank discounts (`null`) are treated as `0%`, `returns` are grouped by `LineID` to avoid line-level fan-out, and `monthly_targets` is isolated at the `Store x Month` grain.

### AI Assistance Disclosure

AI-based tools were used in a limited capacity to assist with documentation organisation, report structuring, and general review of selected calculations. These tools served as supplementary resources throughout the project.

The core project activities, including data cleaning, data transformation, dimensional modelling, DAX measure development, dashboard creation, and verification of results in Power BI Desktop, were carried out by the author. All final analyses, interpretations, and conclusions were reviewed and approved by the author.
