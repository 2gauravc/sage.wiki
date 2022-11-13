## Step 1: 

Find primary and foreign keys. 

`SELECT`
`tc.table_schema,`
`tc.constraint_name,`
`tc.table_name,`
`kcu.column_name,`
`ccu.table_schema AS foreign_table_schema,`
`ccu.table_name AS foreign_table_name,`
`ccu.column_name AS foreign_column_name`
`FROM`
`information_schema.table_constraints AS tc`
`JOIN information_schema.key_column_usage AS kcu`
`ON tc.constraint_name = kcu.constraint_name`
`AND tc.table_schema = kcu.table_schema`
`JOIN information_schema.constraint_column_usage AS ccu`
`ON ccu.constraint_name = tc.constraint_name`
`AND ccu.table_schema = tc.table_schema`

## Step 2: Determine if the table is Dimension table or Fact table 
Key concepts from a [Power BI article](https://learn.microsoft.com/en-us/power-bi/guidance/star-schema)

* Dimension tables support filtering and grouping
* Fact tables support summarization

A common relationship cardinality is one-to-many or its inverse many-to-one. The "one" side is always a dimension-type table while the "many" side is always a fact-type table.

## Step 3: Generate SQLs for 1 table 

| # | Query part | Field                                                                                                                                                                  |
|---|------------|------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| 1 | SELECT     | Numerical high cardinality fields (except PK, FK) (avg, sum, min, max..,)  count(*) Showing high cardinality fields (> 0.95) (not PK; e.g. customer name) gives better context  |
| 2 | WHERE      | - Low cardinality, categorical fields (e.g. country = France) - High cardinality (not PK) (e.g. Customer %like% Reliance)                                              |
| 3 | GROUP BY   | - Low cardinality, categorical fields (e.g. country = France)                                                                                                          |

#### "Customer" Table 

https://www.borealisai.com/research-blogs/introduction-cross-domain-text-sql-semantic-parsing/

