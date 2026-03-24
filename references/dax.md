# DAX Reference — Power BI

## DAX Measure Template

```dax
-- ============================================================
-- Measure: [Measure Name]
-- Purpose: [What this measure calculates]
-- Dependencies: [Tables/columns used]
-- ============================================================
Measure Name =
VAR _Context = [some intermediate value]
VAR _Result =
    CALCULATE(
        [Base Measure],
        FILTER(...)
    )
RETURN
    IF(ISBLANK(_Result), 0, _Result)
```

---

## Core Functions Quick Reference

### Aggregation
```dax
Total Sales = SUM(FactSales[SalesAmount])
Avg Order Value = AVERAGEX(FactSales, FactSales[SalesAmount])
Order Count = COUNTROWS(FactSales)
Distinct Customers = DISTINCTCOUNT(FactSales[CustomerKey])
```

### CALCULATE Pattern
```dax
-- Basic filter override
Sales USA =
CALCULATE(
    [Total Sales],
    DimTerritory[Country] = "USA"
)

-- Multiple filters (AND)
Sales USA Q1 =
CALCULATE(
    [Total Sales],
    DimTerritory[Country] = "USA",
    DimDate[Quarter] = 1
)

-- Remove filter (ALL)
Sales All Countries =
CALCULATE([Total Sales], ALL(DimTerritory[Country]))

-- Market Share
Market Share % =
DIVIDE(
    [Total Sales],
    CALCULATE([Total Sales], ALL(DimTerritory))
)
```

---

## Time Intelligence Measures

**Prerequisite**: DimDate must be marked as Date Table; DateKey relationship must be active.

```dax
-- Year-to-Date
Sales YTD =
TOTALYTD([Total Sales], DimDate[FullDate])

-- Same Period Last Year
Sales LY =
CALCULATE([Total Sales], SAMEPERIODLASTYEAR(DimDate[FullDate]))

-- Year-over-Year Growth %
YoY Growth % =
VAR _ThisYear = [Total Sales]
VAR _LastYear = [Sales LY]
RETURN
    IF(
        NOT ISBLANK(_LastYear) && _LastYear <> 0,
        DIVIDE(_ThisYear - _LastYear, _LastYear),
        BLANK()
    )

-- Rolling 12 months
Rolling 12M Sales =
CALCULATE(
    [Total Sales],
    DATESINPERIOD(DimDate[FullDate], LASTDATE(DimDate[FullDate]), -12, MONTH)
)

-- Month-to-Date
Sales MTD = TOTALMTD([Total Sales], DimDate[FullDate])

-- Quarter-to-Date
Sales QTD = TOTALQTD([Total Sales], DimDate[FullDate])

-- Previous Month
Sales PM =
CALCULATE([Total Sales], PREVIOUSMONTH(DimDate[FullDate]))

-- Month-over-Month %
MoM Growth % =
VAR _Current = [Total Sales]
VAR _Prev = [Sales PM]
RETURN DIVIDE(_Current - _Prev, _Prev)
```

---

## FILTER vs CALCULATETABLE

```dax
-- Prefer FILTER with a table, not ALL columns
-- BAD (slow on large tables):
Bad Measure =
CALCULATE([Total Sales], FILTER(ALL(FactSales), FactSales[SalesAmount] > 1000))

-- GOOD (filter the dimension, not the fact):
Good Measure =
CALCULATE(
    [Total Sales],
    FILTER(DimProduct, DimProduct[ListPrice] > 100)
)
```

---

## Iterator Functions (X-functions)

```dax
-- SUMX: row-by-row calculation
Revenue =
SUMX(
    FactSales,
    FactSales[Quantity] * FactSales[UnitPrice] * (1 - FactSales[Discount])
)

-- AVERAGEX: average over expression
Avg Margin % =
AVERAGEX(
    DimProduct,
    DIVIDE([Product Revenue] - [Product Cost], [Product Revenue])
)

-- RANKX: ranking
Sales Rank =
RANKX(
    ALL(DimCustomer[CustomerName]),
    [Total Sales],
    ,
    DESC,
    DENSE
)

-- TOPN: top N filter
Top 10 Customers Sales =
CALCULATE(
    [Total Sales],
    TOPN(10, ALL(DimCustomer), [Total Sales])
)
```

---

## Context Transition

```dax
-- Use CALCULATE inside SUMX to trigger context transition
Weighted Avg Price =
DIVIDE(
    SUMX(
        FactSales,
        FactSales[Quantity] * CALCULATE(MAX(DimProduct[ListPrice]))
    ),
    SUM(FactSales[Quantity])
)
```

---

## Variables Best Practices

```dax
-- Always use VAR to avoid recalculation and improve readability
Customer LTV =
VAR _TotalRevenue = [Total Sales]
VAR _CustomerCount = [Distinct Customers]
VAR _AvgRevenue = DIVIDE(_TotalRevenue, _CustomerCount)
VAR _RetentionRate = 0.85  -- from business input
VAR _LTV = _AvgRevenue / (1 - _RetentionRate)
RETURN
    IF(_CustomerCount = 0, BLANK(), _LTV)
```

---

## Row-Level Security (RLS) DAX

```dax
-- Dynamic RLS: user sees only their region
-- In Role filter on DimTerritory table:
[Region] = LOOKUPVALUE(
    DimEmployee[Region],
    DimEmployee[Email], USERPRINCIPALNAME()
)

-- Using PATH() for hierarchy-based RLS (manager sees subordinates)
[EmployeeKey] IN
    PATHCONTAINS(
        LOOKUPVALUE(
            DimEmployee[Path],
            DimEmployee[Email], USERPRINCIPALNAME()
        ),
        DimEmployee[EmployeeKey]
    )
```

---

## DAX Query (for DMV / external execution)

```dax
-- Run via XMLA / REST API
EVALUATE
SUMMARIZECOLUMNS(
    DimDate[Year],
    DimProduct[Category],
    "Total Sales", [Total Sales],
    "YoY Growth", [YoY Growth %]
)
ORDER BY DimDate[Year] DESC, [Total Sales] DESC
```

---

## Performance Optimization Checklist

- [ ] Avoid SUMX over large fact tables — pre-aggregate in Power Query
- [ ] Replace `FILTER(ALL(Table), ...)` with column-level filter where possible
- [ ] Use `DIVIDE()` instead of `/` — handles divide-by-zero gracefully
- [ ] Avoid `IF(ISBLANK(...))` inside iterators — use `COALESCE()` instead
- [ ] Move string/text logic to Power Query, not DAX
- [ ] Use `SELECTEDVALUE()` instead of `HASONEVALUE()` + `VALUES()`
- [ ] Avoid bidirectional relationships; use DAX `CROSSFILTER()` selectively
- [ ] Cache repeated VAR expressions — don't recalculate the same value twice
