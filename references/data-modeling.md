# Data Modeling Reference — Power BI

## Core Principles

1. **Always use Star Schema** — never snowflake unless forced by source system constraints
2. **One fact table per subject area** — avoid wide fact tables; split into multiple facts if grain differs
3. **Integer surrogate keys** on all relationships — never use natural keys (strings, composites) as FK/PK
4. **Mark Date table** — always mark a dedicated Date dimension as "Date Table" in Power BI
5. **Hide FK columns** in fact tables from report view — expose only in the model

---

## Star Schema Template

```mermaid
erDiagram
    FactSales {
        int SalesKey PK
        int DateKey FK
        int CustomerKey FK
        int ProductKey FK
        int TerritoryKey FK
        decimal SalesAmount
        decimal Quantity
        decimal Discount
    }
    DimDate {
        int DateKey PK
        date FullDate
        int Year
        int Quarter
        int Month
        string MonthName
        int WeekNumber
        string DayName
        bool IsWeekend
        bool IsHoliday
    }
    DimCustomer {
        int CustomerKey PK
        string CustomerName
        string Email
        string City
        string Country
        string Segment
    }
    DimProduct {
        int ProductKey PK
        string ProductName
        string Category
        string SubCategory
        decimal ListPrice
    }
    DimTerritory {
        int TerritoryKey PK
        string Region
        string Country
        string Continent
    }

    FactSales }o--|| DimDate : "DateKey"
    FactSales }o--|| DimCustomer : "CustomerKey"
    FactSales }o--|| DimProduct : "ProductKey"
    FactSales }o--|| DimTerritory : "TerritoryKey"
```

---

## Relationship Rules

| Rule | Correct | Avoid |
|------|---------|-------|
| Cardinality | Many-to-One (fact → dim) | Many-to-Many unless bridged |
| Cross filter | Single direction | Bidirectional (causes ambiguity) |
| Active/Inactive | One active per table pair | Multiple active relationships |
| Role-playing dims | Inactive relationships + USERELATIONSHIP() in DAX | Separate physical copies of dim |

### Role-Playing Dimension Pattern (Date)
When a fact table has multiple date FKs (OrderDate, ShipDate, DueDate):
```
FactOrders → DimDate (OrderDateKey) [ACTIVE]
FactOrders → DimDate (ShipDateKey)  [INACTIVE]
FactOrders → DimDate (DueDateKey)   [INACTIVE]
```
DAX measure using inactive:
```dax
Ship Amount =
CALCULATE(
    [Total Sales],
    USERELATIONSHIP(FactOrders[ShipDateKey], DimDate[DateKey])
)
```

---

## Table Design Checklist

### Fact Table
- [ ] Grain clearly defined (one row = one transaction / one day-product / etc.)
- [ ] All FKs present and integer type
- [ ] Additive measures only in fact (non-additive → measures in DAX)
- [ ] No descriptive text columns (move to dimension)
- [ ] Partition strategy defined for large tables (>10M rows)

### Dimension Table
- [ ] Surrogate key as integer PK
- [ ] Natural/business key retained as separate column (for lineage)
- [ ] SCD Type 2 columns if history needed (ValidFrom, ValidTo, IsCurrent)
- [ ] No nulls in key columns
- [ ] Sort columns defined for Month/Day name ordering

---

## Date Dimension — M Query Generator

```powerquery
let
    StartDate = #date(2020, 1, 1),
    EndDate = #date(2030, 12, 31),
    DayCount = Duration.Days(EndDate - StartDate) + 1,
    Source = List.Dates(StartDate, DayCount, #duration(1, 0, 0, 0)),
    TableFromList = Table.FromList(Source, Splitter.SplitByNothing()),
    #"Renamed Columns" = Table.RenameColumns(TableFromList, {{"Column1", "FullDate"}}),
    #"Changed Type" = Table.TransformColumnTypes(#"Renamed Columns", {{"FullDate", type date}}),
    #"Added DateKey" = Table.AddColumn(#"Changed Type", "DateKey", each
        Date.Year([FullDate]) * 10000 + Date.Month([FullDate]) * 100 + Date.Day([FullDate]),
        Int64.Type),
    #"Added Year" = Table.AddColumn(#"Added DateKey", "Year", each Date.Year([FullDate]), Int64.Type),
    #"Added Quarter" = Table.AddColumn(#"Added Year", "Quarter", each Date.QuarterOfYear([FullDate]), Int64.Type),
    #"Added QuarterLabel" = Table.AddColumn(#"Added Quarter", "QuarterLabel",
        each "Q" & Text.From(Date.QuarterOfYear([FullDate])) & " " & Text.From(Date.Year([FullDate])), type text),
    #"Added Month" = Table.AddColumn(#"Added QuarterLabel", "Month", each Date.Month([FullDate]), Int64.Type),
    #"Added MonthName" = Table.AddColumn(#"Added Month", "MonthName",
        each Date.ToText([FullDate], "MMMM"), type text),
    #"Added MonthShort" = Table.AddColumn(#"Added MonthName", "MonthShort",
        each Date.ToText([FullDate], "MMM"), type text),
    #"Added Week" = Table.AddColumn(#"Added MonthShort", "WeekNumber",
        each Date.WeekOfYear([FullDate]), Int64.Type),
    #"Added DayOfWeek" = Table.AddColumn(#"Added Week", "DayOfWeek",
        each Date.DayOfWeek([FullDate], Day.Monday) + 1, Int64.Type),
    #"Added DayName" = Table.AddColumn(#"Added DayOfWeek", "DayName",
        each Date.ToText([FullDate], "dddd"), type text),
    #"Added IsWeekend" = Table.AddColumn(#"Added DayName", "IsWeekend",
        each Date.DayOfWeek([FullDate], Day.Monday) >= 5, type logical),
    #"Added FiscalYear" = Table.AddColumn(#"Added IsWeekend", "FiscalYear",
        each if Date.Month([FullDate]) >= 4 then Date.Year([FullDate]) else Date.Year([FullDate]) - 1,
        Int64.Type)
in
    #"Added FiscalYear"
```

---

## SCD Type 2 Pattern (Slowly Changing Dimensions)

### Source → Power Query transformation
```powerquery
let
    Source = Sql.Database("server", "db", [Query="SELECT * FROM dbo.DimCustomer"]),
    #"Added IsCurrent" = Table.AddColumn(Source, "IsCurrent",
        each if [ValidTo] = #date(9999,12,31) then true else false, type logical)
in
    #"Added IsCurrent"
```

---

## Many-to-Many via Bridge Table

When a genuine M:M exists (e.g., Product → Promotion, Student → Course):

```
FactSales → BridgeProductPromotion (ProductKey) 
BridgeProductPromotion → DimPromotion (PromotionKey)
```

```mermaid
erDiagram
    FactSales }o--|| BridgeProductPromotion : "ProductKey"
    BridgeProductPromotion }o--|| DimPromotion : "PromotionKey"
```

DAX with bridge:
```dax
Promoted Sales =
CALCULATE(
    [Total Sales],
    TREATAS(VALUES(DimPromotion[PromotionKey]), BridgeProductPromotion[PromotionKey])
)
```

---

## Import vs DirectQuery vs DirectLake

| Feature | Import | DirectQuery | DirectLake (Fabric) |
|---------|--------|-------------|---------------------|
| Data freshness | Scheduled refresh | Real-time | Real-time (OneLake) |
| Performance | Fastest | Slower (source-dependent) | Near-Import speed |
| Data volume | Limited by capacity | Unlimited | Unlimited |
| DAX support | Full | Partial | Full |
| Requires | Power BI capacity | Source DB | Fabric F/P SKU |
| Relationships | Full flexibility | Limited M:M | Full flexibility |
