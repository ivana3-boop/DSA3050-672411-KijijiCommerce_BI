# Dimensional Data Model Design — Kijiji Commerce

## 1. Schema Overview & Star-Like Architecture
The Power BI semantic model uses a **star-like schema** built around conformed master dimensions and distinct transactional/target tables rather than a single flattened table[cite: 2, 3]. Keeping dimensions separate from transactional facts avoids repeating descriptive attributes across rows, preserves clear filter paths, and prevents accidental row multiplication during aggregation[cite: 2, 3].

- **Conformed Dimensions (Filter / Context Tables):**
  - `Calendar` — Date dimension spanning the full reporting window (`2024-01-01` through `2026-12-31` to cover orders, monthly targets, and returns extending into January 2026)[cite: 2].
  - `products` — Product master (`ProductID` key; `Category`, `Subcategory`, `Brand`, `UnitCostKES`, `ListPriceKES`).
  - `customers` — Customer master (`CustomerID` key; `Segment`, `County`, `AcquisitionChannel`, `JoinDate`).
  - `stores` — Store master (`StoreID` key; `Region`, `StoreType`, store attributes).
- **Fact & Event Tables:**
  - `orders` — Order header table (`OrderID` key; `OrderDate`, `CustomerID`, `StoreID`, `SalesChannel`, `PaymentMethod`, `OrderStatus`).
  - `order_lines` — Order-line transactional fact (`LineID` key; `OrderID`, `ProductID`, `Quantity`, `UnitPriceKES`, `DiscountPct`, `ShippingKES`).
  - `returns` — Return event table (`ReturnID` / `LineID`; `ReturnDate`, `ReturnQty`, `ReturnReason`, aggregated to `LineID` grain in Power Query to prevent line multiplication)[cite: 2, 3].
  - `monthly_targets` — Store-month target table (`TargetID`; `StoreID`, `MonthStart`, `RevenueTargetKES` at the `Store x Month` grain)[cite: 2, 3].

---

## 2. Relationships, Cardinality & Filter Direction
All relationships use **One-to-Many (`1:*`)** cardinality with **Single** cross-filter direction (from dimension/parent toward detail/fact) to prevent circular dependencies, ambiguous paths, and unintended bidirectional filtering[cite: 2, 3].

| From Table (One / Lookup) | From Column | To Table (Many / Detail) | To Column | Cardinality | Status | Cross-Filter Direction | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `Calendar` | `Date` | `orders` | `OrderDate` | `1:*` | Active | Single | Drives primary commercial timeline (`OrderDate`) across sales, profit, and order metrics[cite: 2, 3]. |
| `orders` | `OrderID` | `order_lines` | `OrderID` | `1:*` | Active | Single | Links order attributes (`OrderStatus`, `SalesChannel`, `PaymentMethod`, `OrderDate`) to line items[cite: 2, 3]. |
| `products` | `ProductID` | `order_lines` | `ProductID` | `1:*` | Active | Single | Filters and groups line items by `Category`, `Subcategory`, `Brand`, and `UnitCostKES`[cite: 2, 3]. |
| `customers` | `CustomerID` | `orders` | `CustomerID` | `1:*` | Active | Single | Slices orders and downstream line KPIs by customer segment, county, and acquisition channel[cite: 2, 3]. |
| `stores` | `StoreID` | `orders` | `StoreID` | `1:*` | Active | Single | Filters orders and line KPIs by store, region, and store type[cite: 2, 3]. |
| `order_lines` | `LineID` | `returns` | `LineID` | `1:1` / `1:*` | Active | Single | Connects return quantities/details to the underlying order line without duplicating line revenue[cite: 2, 3]. |
| `stores` | `StoreID` | `monthly_targets` | `StoreID` | `1:*` | Active | Single | Filters store-month revenue targets by store while keeping target grain isolated from order lines[cite: 2, 3]. |
| `Calendar` | `Date` | `monthly_targets` | `MonthStart` | `1:*` | Active | Single | Aligns monthly targets with calendar months/years without multiplying across daily order lines[cite: 2, 3]. |

---

## 3. Date Dimension & Commercial Timeline Handling
- **Calendar Setup:** Created via DAX `CALENDAR` spanning `2024-01-01` to `2026-12-31` with `Year`, `Quarter`, `Month Number`, `Month Name`, and `Year-Month`[cite: 2, 3].
- **Sorting & Date Table Mark:** `Month Name` is sorted by `Month Number` so months display chronologically (`January`–`December`) rather than alphabetically, and `Calendar` is marked as the model's **Date table** on `Calendar[Date]`[cite: 2, 3].
- **Primary Revenue Timeline:** The active relationship `Calendar[Date] -> orders[OrderDate]` drives all commercial performance measures (Gross Sales, Net Sales Before Returns, Net Revenue, COGS, Gross Profit, Completed Orders, and Target Attainment). Any separate review of `ReturnDate` is explicitly labeled as **return-event timing** rather than mixed into commercial order-date trends[cite: 2, 3].

---

## 4. Granularity Protection & Duplication Safeguards
1. **Preventing Multiple Returns per `LineID` from Multiplying Revenue:** `returns` is grouped by `LineID` in Power Query (summing `ReturnQty` to the line grain) before joining to `order_lines`, ensuring each order line's revenue, discount, and cost are evaluated cleanly without fan-out inflation[cite: 2, 3].
2. **Preventing Order-Line Fan-Out in Order Counts:** Because `orders` has a `1:*` relationship with `order_lines`, counting rows or `LineID`s would overstate orders. `Completed Orders` uses `DISTINCTCOUNT(orders[OrderID])` filtered to `orders[OrderStatus] = "Completed"`[cite: 2, 3].
3. **Preserving Store-Month Grain on `monthly_targets`:** `monthly_targets` connects directly to `stores[StoreID]` and `Calendar[Date]` (`MonthStart`), not to `orders` or `order_lines`. When a user filters by `Store` and/or `Month`/`Year`, `Revenue Target` sums the matching store-month rows once rather than repeating the target across every order or line item[cite: 2, 3]. Slicing by non-target dimensions (such as product category or payment method) is noted as outside the `Store x Month` target grain[cite: 2, 3].

---

## 5. Model Evidence & Grain Verification Check
![Data Model View](../screenshots/model_view.png)[cite: 5]

| Grain / Safeguard Check | Expected Behavior | How Verified in Model / Summary Visual |
| :--- | :--- | :--- |
| **Order-line vs. order grain** | Multiple lines per `OrderID` do not inflate `Completed Orders`[cite: 3]. | Summary table with `OrderID` / `Store` shows `DISTINCTCOUNT(orders[OrderID])` equal to distinct completed orders, not line count[cite: 3]. |
| **Return line grain** | Returned quantities align per `LineID` without multiplying order-line sales[cite: 3]. | Returned line test (`O000011-L2`) matches hand-calculated `Returns Value`, `Net Revenue`, and `COGS`[cite: 3]. |
| **Store-month target grain** | `Revenue Target` equals the store-month target (`TargetID` grain), not multiplied per order[cite: 3]. | Matrix of `Store` by `Year-Month` displays exact monthly target per store-month cell (e.g., `T202401S01` = `KES 8,145,028`)[cite: 3]. |