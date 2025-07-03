# Data Modeling

## Approach: Star Schema

- Fact Table: `Sales`
- Dimensions:
  - `Product`
  - `Customer`
  - `Date`
  - `Region`
  - `Channel`

## Relationships
- One-to-many (dim → fact)
- Bidirectional filters used selectively

## Measures (DAX)
```DAX
Total Sales = SUM(Sales[SalesAmount])
Total Profit = SUM(Sales[Profit])