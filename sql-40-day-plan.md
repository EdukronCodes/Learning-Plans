## 40-Day SQL Plan

Each day is an expandable section with 10 subtopics.

---

<details>
<summary><strong>Day 1 – Relational Database Fundamentals</strong></summary>

- What is a relational database
- Tables, rows, and columns concepts
- Primary keys and uniqueness
- Foreign keys and relationships
- Overview of common RDBMS (MySQL, PostgreSQL, SQL Server)
- Installing or accessing a practice DB environment
- Database, schema, table terminology
- Basic data types (INT, VARCHAR, DATE)
- Using a SQL client tool or UI
- Creating a small practice database

</details>

<details>
<summary><strong>Day 2 – SELECT & FROM</strong></summary>

- Basic `SELECT` statement syntax
- Selecting specific columns vs `SELECT *`
- Using `FROM` to choose a table
- Aliasing columns with `AS`
- Simple computed columns (e.g. `price * quantity`)
- Renaming columns for readability
- Ordering of clauses in a query
- Running multiple simple queries
- Understanding result sets
- Practicing with a sample table

</details>

<details>
<summary><strong>Day 3 – Filtering with WHERE</strong></summary>

- `WHERE` clause basics
- Comparison operators (`=`, `!=`, `<`, `>`, `<=`, `>=`)
- Logical operators (`AND`, `OR`)
- Operator precedence
- Using `IN` and `NOT IN`
- Using `BETWEEN` for ranges
- Using `LIKE` and wildcards (`%`, `_`)
- Filtering on numeric vs text columns
- Combining multiple conditions
- Practicing realistic filter queries

</details>

<details>
<summary><strong>Day 4 – Sorting & Limiting Data</strong></summary>

- `ORDER BY` basics
- Ascending vs descending order
- Sorting by multiple columns
- Handling NULLs when sorting (high-level)
- Limiting results (`LIMIT` or `TOP`)
- Pagination concept with `OFFSET` (Postgres/MySQL)
- Sorting on computed columns
- Combining `WHERE` and `ORDER BY`
- Performance thoughts for heavy sorts
- Practice queries for sorted reports

</details>

<details>
<summary><strong>Day 5 – Aggregate Functions</strong></summary>

- Aggregate functions overview
- `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`
- Distinguishing `COUNT(*)` vs `COUNT(column)`
- Ignoring NULLs in aggregates
- Using aggregates without `GROUP BY`
- Combining aggregates with basic filters
- Simple summary reports (total sales, average price)
- Formatting results with aliases
- Understanding limitations without grouping
- Practice on sample datasets

</details>

<details>
<summary><strong>Day 6 – GROUP BY & HAVING</strong></summary>

- `GROUP BY` syntax and rules
- Grouping by one column
- Grouping by multiple columns
- Combining `GROUP BY` with aggregates
- `HAVING` vs `WHERE`
- Filtering group results with `HAVING`
- Typical reporting queries (sales per region)
- Handling NULLs in groups
- Ordering grouped results
- Practice building grouped summary reports

</details>

<details>
<summary><strong>Day 7 – INNER JOIN Basics</strong></summary>

- Why joins are needed
- Primary–foreign key relationships in joins
- `INNER JOIN` syntax
- Join conditions with `ON`
- Aliasing tables for readability
- Selecting columns from multiple tables
- Avoiding ambiguous column names
- Joining two tables with one-to-many relationship
- Spotting incorrect join conditions
- Practice queries with simple joins

</details>

<details>
<summary><strong>Day 8 – Outer Joins & More</strong></summary>

- `LEFT JOIN` and `RIGHT JOIN` concepts
- Difference between inner and outer joins
- Handling NULLs from outer joins
- Typical use cases for `LEFT JOIN`
- `FULL OUTER JOIN` concept (where supported)
- Joining more than two tables
- Visualizing join results conceptually
- Combining joins with filters
- Performance considerations with many joins
- Practice multi-table join queries

</details>

<details>
<summary><strong>Day 9 – Complex Join Scenarios</strong></summary>

- Self-joins concept
- Many-to-many relationships via junction tables
- Joining on multiple columns
- Using table aliases in complex queries
- Debugging joins by checking row counts
- Avoiding Cartesian products (missing `ON`)
- Filtering before vs after join
- Derived tables in joins (subqueries as tables)
- Refactoring long joins for clarity
- Practice scenario-style join questions

</details>

<details>
<summary><strong>Day 10 – Working with NULL</strong></summary>

- Understanding `NULL` vs empty string vs zero
- `IS NULL` and `IS NOT NULL`
- How aggregates treat NULL values
- `COALESCE` and default values
- Handling NULL in expressions
- Using `NVL` / `IFNULL` equivalents (vendor-specific)
- Designing schemas to minimize bad NULLs
- Filtering rows with missing data
- Replacing NULLs in reports
- Practice queries focusing on NULL logic

</details>

<details>
<summary><strong>Day 11 – String Functions</strong></summary>

- Concatenating strings in SQL
- `UPPER`, `LOWER`, `TRIM` basics
- Substring functions (`SUBSTR`, `SUBSTRING`)
- `REPLACE` and `LTRIM`/`RTRIM`
- String length (`LEN`, `LENGTH`)
- Searching inside strings
- Formatting strings for display
- Using string functions in `SELECT` and `WHERE`
- Cleaning text columns with functions
- Practice with real-world style name/email data

</details>

<details>
<summary><strong>Day 12 – Date & Time Functions</strong></summary>

- Date and time data types
- Getting current date/time
- Extracting parts (year, month, day)
- Calculating date differences
- Adding or subtracting intervals
- Formatting dates for display
- Filtering by date ranges
- Handling timezones at a high level
- Common pitfalls with date comparisons
- Practice queries with order dates or events

</details>

<details>
<summary><strong>Day 13 – Subqueries (Basic)</strong></summary>

- What is a subquery
- Subqueries in `WHERE` clause
- Using `IN` with subqueries
- Using `EXISTS` with subqueries
- Single-value subqueries
- Filtering based on aggregated subquery values
- Comparing main query to subquery metrics
- When subqueries simplify logic
- Performance considerations of subqueries
- Practice subquery problems

</details>

<details>
<summary><strong>Day 14 – Correlated Subqueries</strong></summary>

- Difference between simple and correlated subqueries
- Row-by-row evaluation concept
- Correlated subquery syntax
- Typical use cases (e.g. latest record per group)
- Translating correlated subqueries to joins (where possible)
- Performance considerations
- Avoiding unnecessary correlated subqueries
- Debugging correlated subqueries step-by-step
- Refactoring to more readable forms
- Practice complex filter conditions using correlation

</details>

<details>
<summary><strong>Day 15 – Set Operations</strong></summary>

- `UNION` vs `UNION ALL`
- Removing duplicates with `UNION`
- Using `INTERSECT` (where supported)
- Using `EXCEPT`/`MINUS` (vendor-specific)
- Matching column counts and types
- Combining results from multiple queries
- Typical use cases for set operations
- Refactoring complex `OR` logic using unions
- Performance considerations
- Practice with multi-query result sets

</details>

<details>
<summary><strong>Day 16 – Views</strong></summary>

- What is a view and why use it
- Creating simple views
- Selecting from views like tables
- Updating through views (when allowed)
- Advantages (abstraction, reuse, security)
- Materialized views overview (where supported)
- Versioning and managing views
- Using views to simplify complex joins
- Dropping or altering views
- Practice creating views for reports

</details>

<details>
<summary><strong>Day 17 – Constraints & Keys</strong></summary>

- Primary key constraints
- Foreign key constraints
- Unique constraints
- Check constraints
- Default values at schema level
- Enforcing data integrity with constraints
- Adding constraints to existing tables
- Handling constraint violations
- Designing keys thoughtfully
- Reviewing a schema’s constraint design

</details>

<details>
<summary><strong>Day 18 – DDL: Creating & Modifying Tables</strong></summary>

- `CREATE TABLE` syntax
- Choosing appropriate data types
- Adding primary keys on creation
- Adding foreign keys on creation
- `ALTER TABLE` to add/remove columns
- Changing column types carefully
- Renaming tables and columns
- Dropping tables safely
- Using `IF EXISTS` / `IF NOT EXISTS` (vendor-specific)
- Practicing DDL on a sample schema

</details>

<details>
<summary><strong>Day 19 – DML: Inserting, Updating, Deleting</strong></summary>

- `INSERT INTO` syntax
- Inserting multiple rows
- `UPDATE` statements with `WHERE`
- Avoiding accidental full-table updates
- `DELETE` statements with `WHERE`
- Soft delete vs hard delete concept
- Returning affected rows (where supported)
- Using transactions for bulk DML (intro)
- Auditing changes conceptually
- Practice CRUD operations on a test table

</details>

<details>
<summary><strong>Day 20 – Transactions & ACID</strong></summary>

- What is a transaction in SQL
- `BEGIN`, `COMMIT`, `ROLLBACK` basics
- ACID properties overview
- Autocommit behavior
- Grouping multiple DML statements
- Handling errors inside transactions
- Locking basics (high-level)
- Avoiding long-running transactions
- Testing failure and rollback behavior
- Practice with small transactional scenarios

</details>

<details>
<summary><strong>Day 21 – Indexes</strong></summary>

- Purpose of indexes
- Clustered vs non-clustered (concept)
- Creating simple indexes
- Impact on read vs write performance
- Choosing which columns to index
- Composite indexes
- Using execution plans to see index usage
- Avoiding over-indexing
- Dropping and modifying indexes
- Reviewing indexes for a sample schema

</details>

<details>
<summary><strong>Day 22 – Query Optimization Basics</strong></summary>

- Reading execution plans (conceptual)
- Identifying full table scans
- Using indexes effectively
- Avoiding functions on indexed columns in `WHERE`
- Simplifying overly complex queries
- Breaking queries into steps with temp tables
- Using proper data types to match joins
- Avoiding unnecessary subqueries
- Measuring query time improvements
- Practice optimizing a few sample queries

</details>

<details>
<summary><strong>Day 23 – Window Functions I</strong></summary>

- Introduction to window functions
- `OVER()` clause basics
- `PARTITION BY` usage
- `ORDER BY` in window functions
- Row-level vs group-level difference
- Using `ROW_NUMBER()` for ranking
- `RANK()` and `DENSE_RANK()` differences
- Calculating simple running totals
- Practical analytical query examples
- Practice building ranking queries

</details>

<details>
<summary><strong>Day 24 – Window Functions II</strong></summary>

- `LAG()` and `LEAD()` functions
- Comparing current row to previous/next
- Moving averages with window frames
- `SUM()` over partitions with frames
- Using `FIRST_VALUE` and `LAST_VALUE`
- Combining multiple window functions
- Performance considerations
- Refactoring subqueries to window functions
- Real-world use cases (trend analysis)
- Practice with time-based analytical queries

</details>

<details>
<summary><strong>Day 25 – CASE Expressions & Conditional Logic</strong></summary>

- `CASE WHEN` syntax
- Simple vs searched `CASE`
- Using `CASE` in `SELECT`
- Using `CASE` in `ORDER BY`
- Creating categorized fields (buckets)
- Handling NULLs with `CASE`
- Nesting `CASE` expressions
- Replacing multiple `OR` logic with `CASE`
- Making reports more readable with labels
- Practice with conditional transformations

</details>

<details>
<summary><strong>Day 26 – Data Modeling & Normalization</strong></summary>

- Why data modeling matters
- Entities and relationships overview
- 1NF, 2NF, 3NF basics
- Denormalization trade-offs
- Designing tables for an example app
- Identifying candidate keys
- Handling one-to-many vs many-to-many
- Avoiding redundancy and anomalies
- Documenting a simple data model
- Reviewing and refining your design

</details>

<details>
<summary><strong>Day 27 – Star Schema & Analytics Modeling</strong></summary>

- OLTP vs OLAP concepts
- Fact and dimension tables
- Star vs snowflake schemas
- Surrogate keys in dimensions
- Grain of a fact table concept
- Common dimensions (date, customer, product)
- Handling slowly changing dimensions (high-level)
- Designing a simple star schema for sales
- Writing analytic queries on star schema
- Comparing to normalized transactional model

</details>

<details>
<summary><strong>Day 28 – Security Basics</strong></summary>

- Database users and roles
- Granting SELECT/INSERT/UPDATE/DELETE
- Revoking privileges
- Principle of least privilege
- Row-level security (high-level)
- Handling sensitive columns (PII)
- Auditing access conceptually
- Avoiding SQL injection (parameterized queries)
- Managing credentials securely
- Reviewing basic security settings in your DB

</details>

<details>
<summary><strong>Day 29 – Stored Procedures Basics</strong></summary>

- What are stored procedures
- When to use stored procedures
- Creating a simple stored procedure
- Input parameters and default values
- Returning result sets
- Control flow inside procedures
- Error handling (high-level)
- Versioning procedures
- Pros and cons of heavy procedure logic
- Practice writing a basic procedure

</details>

<details>
<summary><strong>Day 30 – User-Defined Functions (UDFs)</strong></summary>

- Scalar vs table-valued functions (where supported)
- Creating simple scalar UDFs
- Using UDFs in `SELECT` and `WHERE`
- Performance considerations with UDFs
- Avoiding overuse in large queries
- Refactoring repeated expressions into UDFs
- Testing UDF behavior with sample inputs
- Documenting function inputs/outputs
- Dropping and altering functions
- Practice with a few reusable UDFs

</details>

<details>
<summary><strong>Day 31 – Real-World Analytics Queries I</strong></summary>

- Building KPI queries (revenue, counts)
- Top-N queries per category
- Trend analysis over time
- Retention/cohort-style basics (high-level)
- Using window functions in dashboards
- Handling outliers and extreme values
- Partitioning data by region/product
- Combining filters, joins, windows
- Testing queries on realistic datasets
- Documenting metrics logic clearly

</details>

<details>
<summary><strong>Day 32 – Real-World Analytics Queries II</strong></summary>

- Building funnel-style queries (multi-step events)
- Comparing periods (this month vs last month)
- Rolling metrics (trailing 7/30 days)
- Segmenting by customer type
- Calculating conversion rates
- Using subqueries and windows together
- Avoiding double counting
- Checking numbers against sanity checks
- Preparing queries for BI tools
- Saving favorite queries for reuse

</details>

<details>
<summary><strong>Day 33 – ETL & Data Loading Basics</strong></summary>

- ETL vs ELT overview
- Staging tables concept
- Bulk loading data (CSV imports)
- Basic data quality checks
- Incremental vs full loads concept
- Logging ETL runs (high-level)
- Handling bad rows and rejects
- Simple transformations in SQL
- Archiving or partitioning old data
- Designing a basic ETL workflow on paper

</details>

<details>
<summary><strong>Day 34 – Practice Day: Problem Sets</strong></summary>

- Solving beginner–intermediate SQL challenges
- Focusing on joins and aggregates
- Practicing window functions problems
- Practicing subquery problems
- Reviewing error messages carefully
- Comparing your solutions to others’ (if available)
- Timing yourself for certain questions
- Tracking which patterns you still find hard
- Creating your own practice questions
- Summarizing techniques used today

</details>

<details>
<summary><strong>Day 35 – Practice Day: Case Study</strong></summary>

- Taking a small business scenario (e.g. e-commerce)
- Exploring schema and sample data
- Defining business questions to answer
- Writing queries for each question
- Iterating on queries based on results
- Presenting findings as if to a stakeholder
- Checking data quality issues you encounter
- Documenting assumptions and limitations
- Reflecting on analytical thinking process
- Saving queries and notes in a single script/file

</details>

<details>
<summary><strong>Day 36 – Mini Project: Schema Design</strong></summary>

- Choosing an application domain (e.g. ticketing)
- Identifying main entities and attributes
- Designing tables and keys
- Defining primary and foreign keys
- Choosing data types thoughtfully
- Adding indexes for main query paths
- Creating tables with DDL
- Inserting some sample data
- Writing basic queries to validate design
- Documenting schema in a diagram or text

</details>

<details>
<summary><strong>Day 37 – Mini Project: Query Layer</strong></summary>

- Listing common queries the app/analysts will need
- Implementing joins for core reports
- Implementing aggregates and groupings
- Adding filtering parameters (conceptually)
- Using views or stored procedures for reuse
- Ensuring performance is acceptable
- Handling NULLs and edge cases
- Creating a “report queries” library
- Writing a short README for the project
- Testing queries with sample data variations

</details>

<details>
<summary><strong>Day 38 – Review & Strengthening Weak Areas</strong></summary>

- Reviewing notes from all previous days
- Identifying recurring mistakes in queries
- Re-doing 5–10 representative challenge questions
- Re-explaining joins and windows in your own words
- Creating a personal SQL cheat sheet
- Saving frequently used query templates
- Documenting best practices you want to follow
- Planning additional practice resources
- Asking SQL questions in community (optional)
- Writing a brief reflection on SQL progress

</details>

<details>
<summary><strong>Day 39 – Portfolio & Documentation</strong></summary>

- Selecting your best SQL mini-project
- Cleaning up DDL and query scripts
- Commenting complex queries
- Creating a project README
- Including schema diagram or explanation
- Including example questions and outputs
- Pushing project to a Git repository
- Organizing practice queries in folders
- Preparing screenshots (if relevant)
- Linking this work in your overall portfolio

</details>

<details>
<summary><strong>Day 40 – Final Review & Next Steps</strong></summary>

- Summarizing all core SQL concepts
- Listing what you now feel confident with
- Listing topics that need more depth (e.g. tuning)
- Planning ongoing practice schedule
- Identifying advanced areas (partitioning, DW, etc.)
- Picking one or two advanced topics to explore next
- Updating your resume/LinkedIn with SQL skills
- Creating a personal roadmap for data engineering/analytics
- Sharing your 40-day journey with others (optional)
- Celebrating your SQL learning milestone

</details>

