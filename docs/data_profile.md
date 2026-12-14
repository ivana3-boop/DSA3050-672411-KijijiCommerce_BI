# Raw Data Profile — Kijiji Commerce (`DSA3050-672411-KijijiCommerce_BI`)

## 1. Source Tables & Grain
| Table | Grain | Key / Join Fields | Initial Profiling Notes |
| :--- | :--- | :--- | :--- |
| `orders` | 1 row per order | `OrderID` (PK), `CustomerID` (FK), `StoreID` (FK) | 12,000 rows; includes `Completed` and 436 `Cancelled` orders; mixed `OrderDate` formats |
| `order_lines` | 1 row per order line | `LineID` (PK), `OrderID` (FK), `ProductID` (FK) | 36,073 rows; 539 blank `DiscountPct` values (treated as `0%`) |
| `products` | 1 row per product | `ProductID` (PK) | `Category`, `UnitCostKES`; minor text/case variations in `Category` (3 rows) |
| `customers` | 1 row per customer | `CustomerID` (PK) | Customer attributes/segments; checked for key uniqueness and text hygiene |
| `stores` | 1 row per store | `StoreID` (PK) | Store metadata/region; checked against `orders` and `monthly_targets` |
| `returns` | Return record per line | `ReturnID` / `LineID` (FK) | 2,353 rows; dates run through `2026-01-29`; grouped by `LineID` to prevent fan-out |
| `monthly_targets` | 1 row per `Store x Month` | `TargetID` (PK), `StoreID` (FK), `MonthStart` | Store-month revenue targets (`RevenueTargetKES`); isolated at `Store x Month` grain |

## 2. Key Data Quality & Integrity Findings
- **Date Formats & Timeline:** `orders[OrderDate]` contained mixed formats (`YYYY-MM-DD` and `DD/MM/YYYY`) across 292 rows; `returns[ReturnDate]` reached `2026-01-29`, requiring `Calendar` coverage from `2024-01-01` through `2026-12-31`.
- **Text Casing & Whitespace:** `orders[SalesChannel]` (226 rows) and `products[Category]` (3 rows) had leading/trailing spaces or inconsistent casing.
- **Missing Discounts:** `order_lines[DiscountPct]` had 539 blank/null entries, mapped to `0%` (`0`).
- **Order Status & Returns:** 436 `Cancelled` orders remain in `orders` for auditability but are excluded from commercial KPIs; zero orphan foreign keys, zero `ReturnQty > Quantity` or `ReturnDate < OrderDate` anomalies, and zero returns on cancelled orders were found.

## 3. Downstream Handling
- Cleaning transformations are logged in `docs/data_quality_log.md` (with `screenshots/PowerQuery_before_after.png`).
- Relationships and grain rules are documented in `docs/model_design.md` (with `screenshots/model_view.png`).