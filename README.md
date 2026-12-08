# Amazon Business Analysis — Advanced SQL on PostgreSQL

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Advanced-blue)
![PL/pgSQL](https://img.shields.io/badge/PL%2FpgSQL-Stored%20Procedures-336791)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)

End-to-end analysis of an Amazon-style e-commerce business: **20,000+ sales records across 9 related tables**, modelled in PostgreSQL and queried to answer 19 real business questions. The work covers revenue, customers, inventory, logistics and sellers, and finishes with a stored procedure that keeps inventory in sync when a sale is recorded.

![Entity Relationship Diagram](https://github.com/user-attachments/assets/ba280f47-c0c1-4fe0-9d4d-cbb22341206b)

---

## Highlights

- **Normalised relational schema**: 9 tables with primary/foreign-key constraints (`category → products → order_items ← orders → customers / sellers`, plus `payments`, `shipping`, `inventory`).
- **Data cleaning**: null handling, type corrections and a derived `total_sale` column, all in SQL.
- **Advanced SQL**: CTEs, window functions (`LAG`, `RANK`, `DENSE_RANK`), conditional aggregation, date arithmetic and multi-table joins.
- **Automation**: a PL/pgSQL **stored procedure** (`add_sales`) that records a sale and decrements inventory in a single call.

## Business questions answered

| # | Area | Question |
|---|------|----------|
| 1 | Revenue | Top 10 products by total sales value |
| 2 | Revenue | Revenue and % contribution by category |
| 3 | Customers | Average order value (AOV) for customers with 5+ orders |
| 4 | Revenue | Month-over-month sales trend over the last year (`LAG`) |
| 5 | Customers | Registered customers who never purchased |
| 6 | Revenue | Least-selling category in each state |
| 7 | Customers | Customer lifetime value (CLTV), ranked |
| 8 | Inventory | Low-stock alerts and restock dates |
| 9 | Logistics | Orders shipped more than 3 days after purchase |
| 10 | Payments | Payment success / failure rate |
| 11 | Sellers | Top 5 sellers and their order success ratio |
| 12 | Profit | Product profit margin with ranking |
| 13 | Returns | Most-returned products and return rate |
| 15 | Sellers | Inactive sellers in the last 6 months |
| 16 | Customers | Customer segmentation by return behaviour |
| 17 | Customers | Top 5 customers by orders in each state |
| 18 | Logistics | Revenue and order volume by shipping provider |
| 19 | Revenue | Products with the steepest year-over-year revenue decline (2022 → 2023) |
| — | Automation | `add_sales` stored procedure to keep inventory consistent |

## Repository structure

```
.
├── sql/
│   ├── 01_schema.sql        # CREATE TABLE statements and constraints
│   └── 02_analysis.sql      # EDA, 19 business problems, stored procedure
├── data/                    # Source CSVs, one per table
│   ├── category.csv  customers.csv  sellers.csv  products.csv
│   ├── orders.csv    order_items.csv  payments.csv
│   ├── shipping.csv  inventory.csv
│   └── dataset.csv          # denormalised sales extract used for EDA
├── LICENSE
└── README.md
```

## Reproduce locally

```bash
createdb amazon_db
psql -d amazon_db -f sql/01_schema.sql

# Load each CSV in dependency order:
# category → customers → sellers → products → orders → order_items → payments → shipping → inventory
psql -d amazon_db -c "\copy category FROM 'data/category.csv' WITH (FORMAT csv, HEADER true)"
psql -d amazon_db -c "\copy customers (customer_id, first_name, last_name, state) FROM 'data/customers.csv' WITH (FORMAT csv, HEADER true)"
# ...repeat for the remaining tables, or use pgAdmin → Import/Export Data with "Header" enabled.

psql -d amazon_db -f sql/02_analysis.sql
```

Requires PostgreSQL 13 or newer.

## Skills demonstrated

`Data modelling` · `Referential integrity` · `CTEs` · `Window functions` · `Cohort / segmentation analysis` · `KPI design` · `PL/pgSQL`

## License

[MIT](LICENSE) © Sohan Chandra
