# decodelabs-project-3-sql-data-analysis-
 SQL Data Analysis project for Decode Labs Internship: querying, filtering, and aggregating relational data to uncover key business insights.
SELECT` — Retrieving Data
- **What it does:** Specifies which columns to retrieve from a database table (`*` selects all columns).
- **How it was used:** Used to inspect the full `sales_data` table and verify that all records were loaded properly.
<img width="713" height="481" alt="image" src="https://github.com/user-attachments/assets/dc2c9aae-625b-40a4-b2a1-b8bab23910ad" />
<img width="823" height="452" alt="image" src="https://github.com/user-attachments/assets/15aa0cf3-d76a-43d5-a93d-6d717b9848d2" />
## 2. `WHERE` — Filtering Records
- **What it does:** Filters rows based on a specific condition so only matching records are returned.
- **How it was used:** Used to filter orders with `total_sales` greater than `$150` to identify high-value transactions.
<img width="960" height="294" alt="image" src="https://github.com/user-attachments/assets/7174d05f-f580-48bf-83e2-d5d27afa1472" />
 3. `ORDER BY` — Sorting Results
- **What it does:** Sorts query results in ascending (`ASC`) or descending (`DESC`) order based on one or more columns.
- **How it was used:** Used with `DESC` to rank orders from the highest sales amount to the lowest.
<img width="960" height="310" alt="image" src="https://github.com/user-attachments/assets/25a570fa-b158-4ba1-a8ca-3981d6e8d15d" />
### 4. `COUNT()`, `SUM()`, and `AVG()` — Basic Aggregations
*What they do:**
  - **`COUNT()`:** Counts total rows/orders.
  - **`SUM()`:** Calculates total revenue and total units sold.
  - **`AVG()`:** Calculates the average order value across transactions.
  - * :** it means to c
  - <img width="773" height="339" alt="image" src="https://github.com/user-attachments/assets/2f8f3063-7897-451d-9473-b2f70a030010" />
### 5.`GROUP BY` — Grouping & Summarizing Data
<img width="798" height="319" alt="image" src="https://github.com/user-attachments/assets/e9ea4777-93a5-4bba-89c5-4fbbbc31fe3f" />
<img width="960" height="241" alt="image" src="https://github.com/user-attachments/assets/24dd4f50-7fbd-4290-b0e6-449cb3c115ad" />
## 🏁 Conclusion
Through **Project 3: SQL Data Analysis** for the **Decode Labs Data Analytics Internship**, core SQL querying techniques—including `SELECT`, `WHERE`, `ORDER BY`, `GROUP BY`, and aggregate functions (`COUNT`, `SUM`, `AVG`)—were successfully applied to the `sales_data` e-commerce dataset. 

By filtering high-value transactions, ranking top-performing products, and summarizing order volumes and total revenue (`TotalPrice`), raw transactional records were transformed into clear, actionable business insights. This project demonstrates how structured SQL queries serve as the foundation for data-driven decision-making in e-commerce operations.
