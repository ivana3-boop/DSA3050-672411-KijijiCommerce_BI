# DAX Measure Catalog & Filter Context Guide — Kijiji Commerce

## 1. Core Commercial & Target Measures (`_Measures`)

| Measure Name | DAX Formula | Unit / Format | Business Purpose & Filter Behavior |
| :--- | :--- | :--- | :--- |
| **Gross Sales** | `CALCULATE(SUMX(order_lines, order_lines[Quantity] * order_lines[UnitPriceKES]), orders[OrderStatus] = "Completed")` | Currency (`KES`) | Total pre-discount merchandise value on completed orders (`OrderDate` timeline; excludes shipping and cancelled orders). |
| **Net Sales Before Returns** | `CALCULATE(SUMX(order_lines, order_lines[Quantity] * order_lines[UnitPriceKES] * (1 - DIVIDE(order_lines[DiscountPct], 100))), orders[OrderStatus] = "Completed")` | Currency (`KES`) | Completed order merchandise value after line-level discounts, before return deductions. |
| **Discount Amount** | `[Gross Sales] - [Net Sales Before Returns]` | Currency (`KES`) | Total promotional/line discount value granted on completed orders. |
| **Returns Value** | `CALCULATE(SUMX(returns, returns[ReturnQty] * RELATED(order_lines[UnitPriceKES]) * (1 - DIVIDE(RELATED(order_lines[DiscountPct]), 100))), orders[OrderStatus] = "Completed")` | Currency (`KES`) | Net discounted value of returned units linked to completed orders (evaluated on `OrderDate` commercial timeline). |
| **Net Revenue** | `[Net Sales Before Returns] - [Returns Value]` | Currency (`KES`) | Final realized merchandise revenue after discounts and returns (excludes shipping). |
| **COGS** | `CALCULATE(SUMX(order_lines, (order_lines[Quantity] - COALESCE(CALCULATE(SUM(returns[ReturnQty])), 0)) * RELATED(products[UnitCostKES])), orders[OrderStatus] = "Completed")` | Currency (`KES`) | Cost of goods sold for retained (non-returned) units on completed orders. |
| **Gross Profit** | `[Net Revenue] - [COGS]` | Currency (`KES`) | Net realized merchandise margin in KES after discounts, returns, and retained-unit product costs. |
| **Gross Margin %** | `DIVIDE([Gross Profit], [Net Revenue], 0)` | Percentage (`%`) | Gross profit efficiency as a share of Net Revenue. |
| **Completed Orders** | `CALCULATE(DISTINCTCOUNT(orders[OrderID]), orders[OrderStatus] = "Completed")` | Whole Number | Distinct count of completed orders without line-item row multiplication. |
| **Average Order Value** | `DIVIDE([Net Revenue], [Completed Orders], 0)` | Currency (`KES`) | Average realized Net Revenue per completed order. |
| **Return Rate %** | `DIVIDE(CALCULATE(SUM(returns[ReturnQty]), orders[OrderStatus] = "Completed"), CALCULATE(SUM(order_lines[Quantity]), orders[OrderStatus] = "Completed"), 0)` | Percentage (`%`) | Unit return rate: returned units divided by gross ordered units on completed orders. |
| **Revenue Target** | `SUM(monthly_targets[RevenueTargetKES])` | Currency (`KES`) | Store-month revenue target aggregated at the `Store x Month` grain. |
| **Target Attainment %** | `DIVIDE([Net Revenue], [Revenue Target], 0)` | Percentage (`%`) | Ratio of realized Net Revenue to Revenue Target (`>= 100%` meets/exceeds target). |
| **Target Variance** | `[Net Revenue] - [Revenue Target]` | Currency (`KES`) | Absolute KES surplus (`+`) or shortfall (`-`) against Revenue Target. |

---

## 2. Filter Context & Grain Notes
1. **Completed-Order Enforcement (`CALCULATE`):** Every commercial sales, return, cost, and order-count measure explicitly injects `orders[OrderStatus] = "Completed"`, overriding any visual selection that would otherwise include `Cancelled` orders (`436` orders).
2. **Timeline Alignment (`OrderDate` vs. `ReturnDate`):** Because `Calendar[Date]` links to `orders[OrderDate]`, filtering by `Year` or `Year-Month` attributes returns to the month the underlying order was placed, keeping `Net Sales Before Returns` and `Returns Value` aligned on the same commercial period.
3. **Target Grain Boundary (`Store x Month`):** `monthly_targets` is connected only to `stores` and `Calendar`. Slicing `Target Attainment %` or `Target Variance` by `Store`, `Region`, `Year`, or `Month` works cleanly, whereas slicing by `Category` or `SalesChannel` does not filter `Revenue Target` because targets are not allocated below the store-month level.