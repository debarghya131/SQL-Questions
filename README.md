# SQL Interview Handbook
## Top 200 SQL Questions & Answers

### 1. SQL Fundamentals
1. What is SQL? Structured Query Language.
2. Why SQL? Manage relational databases.
3. Is SQL Case Sensitive? Generally no.
4. What is a Database? Collection of organized data.
5. What is a Table? Collection of rows and columns.
6. What is a Row? Single record.
7. What is a Column? Attribute of a table.
8. What is a Schema? Database structure.
9. What is NULL? Unknown or missing value.
10. What are Constraints? Rules applied to columns.

### 2. DDL Commands
11. What is DDL? Data Definition Language.
12. CREATE? Creates database objects.
13. ALTER? Modifies structure.
14. DROP? Deletes object permanently.
15. TRUNCATE? Removes all rows.
16. Difference between DROP and TRUNCATE? DROP removes table. TRUNCATE removes data only.
17. Can TRUNCATE be rolled back? Usually No.
18. What is RENAME? Changes object name.
19. What is COMMENT? Adds description.
20. Purpose of DDL? Define structure.

### 3. DML Commands
21. What is DML? Data Manipulation Language.
22. INSERT? Add records.
23. UPDATE? Modify records.
24. DELETE? Remove records.
25. Difference between DELETE and TRUNCATE? DELETE removes selected rows. TRUNCATE removes all rows.
26. Can DELETE use WHERE? Yes.
27. Can TRUNCATE use WHERE? No.
28. DELETE Complexity? Slower than TRUNCATE.
29. What is MERGE? Insert or update.
30. Purpose of DML? Manipulate data.

### 4. DQL Commands
31. What is DQL? Data Query Language.
32. SELECT? Retrieve data.
33. SELECT *? Retrieve all columns.
34. WHERE? Filter rows.
35. ORDER BY? Sort data.
36. ASC? Ascending order.
37. DESC? Descending order.
38. LIMIT? Restrict rows.
39. DISTINCT? Remove duplicates.
40. TOP? Retrieve top records.

### 5. SQL Constraints
41. What is PRIMARY KEY? Unique identifier.
42. PRIMARY KEY allows NULL? No.
43. What is FOREIGN KEY? References another table.
44. What is UNIQUE? Prevents duplicates.
45. UNIQUE allows NULL? Yes.
46. What is NOT NULL? Disallows NULL values.
47. What is CHECK? Validates condition.
48. What is DEFAULT? Provides default value.
49. What is AUTO_INCREMENT? Automatic number generation.
50. Why Constraints? Ensure integrity.

### 6. SQL Joins
51. What is JOIN? Combine tables.
52. INNER JOIN? Matching rows only.
53. LEFT JOIN? All left table rows.
54. RIGHT JOIN? All right table rows.
55. FULL OUTER JOIN? All rows from both tables.
56. SELF JOIN? Table joins itself.
57. CROSS JOIN? Cartesian product.
58. NATURAL JOIN? Automatic common column join.
59. JOIN vs UNION? Columns vs Rows.
60. Most Important JOIN? INNER JOIN.

### 7. Grouping Functions
61. COUNT()? Counts rows.
62. SUM()? Adds values.
63. AVG()? Average value.
64. MIN()? Minimum value.
65. MAX()? Maximum value.
66. GROUP BY? Groups records.
67. HAVING? Filters groups.
68. WHERE vs HAVING? Before grouping vs After grouping.
69. Aggregate Function? Works on multiple rows.
70. Examples? COUNT, SUM, AVG.

### 8. Subqueries
71. What is Subquery? Query inside query.
72. Types of Subqueries? Single-row, Multi-row.
73. Correlated Subquery? Depends on outer query.
74. Nested Query? Another name for subquery.
75. IN Operator? Matches values.
76. EXISTS Operator? Checks existence.
77. ANY Operator? At least one match.
78. ALL Operator? All matches.
79. Scalar Subquery? Returns single value.
80. Advantage of Subquery? Simplifies queries.

### 9. Views
81. What is View? Virtual table.
82. Why View? Security and abstraction.
83. Can View store data? No.
84. Create View? CREATE VIEW.
85. Drop View? DROP VIEW.
86. Materialized View? Stores actual data.
87. View Advantages? Simplifies complex queries.
88. Updatable View? Can modify base table.
89. View Security? Hide sensitive columns.
90. Purpose? Logical abstraction.

### 10. Indexing
91. What is Index? Speeds up queries.
92. Why Index? Fast searching.
93. Disadvantage? Extra storage.
94. Clustered Index? Physical ordering.
95. Non-Clustered Index? Logical ordering.
96. Composite Index? Multiple columns.
97. Unique Index? Unique values.
98. B+ Tree Index? Most common.
99. Index Scan? Uses index.
100. Full Table Scan? Scans entire table.

### 11. Transactions
101. What is Transaction? Logical unit of work.
102. COMMIT? Save changes.
103. ROLLBACK? Undo changes.
104. SAVEPOINT? Partial rollback.
105. ACID? Atomicity, Consistency, Isolation, Durability.
106. Atomicity? All or nothing.
107. Consistency? Valid state.
108. Isolation? Independent execution.
109. Durability? Permanent changes.
110. Why Transactions? Reliability.

### 12. SQL Interview Queries
111. Find Highest Salary. `SELECT MAX(salary) FROM Employee;`
112. Find Second Highest Salary.
`SELECT MAX(salary)
FROM Employee
WHERE salary <
(SELECT MAX(salary) FROM Employee);`
113. Find Nth Highest Salary. Use LIMIT/OFFSET.
114. Count Employees. `SELECT COUNT(*) FROM Employee;`
115. Department Wise Count. GROUP BY department.
116. Find Duplicate Records. `GROUP BY HAVING COUNT(*) > 1`
117. Delete Duplicate Records. ROW_NUMBER() approach.
118. Employees Without Department. LEFT JOIN + NULL check.
119. Top 5 Salaries. `ORDER BY salary DESC LIMIT 5`
120. Find Average Salary. `AVG(salary)`

### 13. Window Functions
121. What is Window Function? Performs calculations across rows.
122. ROW_NUMBER()? Unique row numbering.
123. RANK()? Ranking with gaps.
124. DENSE_RANK()? Ranking without gaps.
125. LEAD()? Next row value.
126. LAG()? Previous row value.
127. NTILE()? Divide rows into groups.
128. OVER()? Defines window.
129. Running Total? `SUM() OVER()`
130. Why Window Functions? Advanced analytics.

### 14. Advanced SQL
131. What is CTE? Common Table Expression.
132. Syntax? WITH clause.
133. Recursive CTE? Self-referencing CTE.
134. What is Pivot? Rows to columns.
135. What is Unpivot? Columns to rows.
136. What is Stored Procedure? Reusable SQL program.
137. What is Function? Returns value.
138. Trigger? Auto-executed action.
139. Event Scheduler? Scheduled execution.
140. Temporary Table? Temporary storage.

### 15. Most Asked SQL Questions
141. Difference between DELETE, DROP, TRUNCATE?
142. Primary Key vs Unique Key?
143. INNER JOIN vs LEFT JOIN?
144. WHERE vs HAVING?
145. Clustered vs Non-Clustered Index?
146. What is ACID?
147. What is Transaction?
148. What is View?
149. What is Stored Procedure?
150. What is Trigger?

### 17. SQL Optimization
176. Avoid SELECT *
177. Use Indexes
178. Avoid Unnecessary Joins
179. Use WHERE Filters
180. Use LIMIT
181. Optimize Subqueries
182. Use EXISTS
183. Analyze Query Plan
184. Avoid Wildcard Prefix Searches
185. Use Proper Data Types

### 18. SQL Master Checklist
- [ ] SELECT
- [ ] WHERE
- [ ] ORDER BY
- [ ] GROUP BY
- [ ] HAVING
- [ ] JOINS
- [ ] SUBQUERIES
- [ ] VIEWS
- [ ] INDEXES
- [ ] TRANSACTIONS
- [ ] ACID
- [ ] STORED PROCEDURES
- [ ] TRIGGERS
- [ ] CTE
- [ ] WINDOW FUNCTIONS
- [ ] ROW_NUMBER
- [ ] RANK
- [ ] DENSE_RANK
- [ ] QUERY OPTIMIZATION

---
END OF SQL HANDBOOK

# Advanced SQL Interview Handbook
## Top 100 Advanced Questions

### 1. Advanced Joins
1. What is Self Join? Joining a table with itself.
2. Example of Self Join? Employee and Manager table.
3. What is Cross Join? Cartesian product.
4. Rows Returned by Cross Join? m x n rows.
5. What is Natural Join? Automatically joins common columns.
6. What is Equi Join? Join using = operator.
7. What is Non-Equi Join? Join using >, <, >=, <=.
8. What is Anti Join? Returns unmatched records.
9. What is Semi Join? Returns matching existence only.
10. Which Join Most Used? INNER JOIN.

### 2. Advanced Subqueries
11. What is Correlated Subquery? Depends on outer query.
12. What is Non-Correlated Subquery? Independent query.
13. EXISTS vs IN? EXISTS is faster for large datasets.
14. NOT EXISTS? Returns non-existing records.
15. ANY Operator? At least one match.
16. ALL Operator? All conditions must match.
17. Scalar Subquery? Returns single value.
18. Multi-row Subquery? Returns multiple rows.
19. Nested Subquery? Subquery inside another.
20. Subquery vs Join? Join usually performs better.

### 3. Common Table Expressions (CTE)
21. What is CTE? Temporary named result set.
22. Syntax? WITH clause.
23. Why Use CTE? Improve readability.
24. Recursive CTE? Self-referencing CTE.
25. Recursive CTE Uses? Hierarchical data.
26. Advantage Over Subquery? Reusable.
27. Multiple CTEs? Yes.
28. Temporary Nature? Exists only during query.
29. Can CTE be recursive? Yes.
30. Most Common Use? Tree structures.

### 4. Window Functions
31. What is Window Function? Performs calculation across rows.
32. ROW_NUMBER()? Unique numbering.
33. RANK()? Ranking with gaps.
34. DENSE_RANK()? Ranking without gaps.
35. LEAD()? Access next row.
36. LAG()? Access previous row.
37. FIRST_VALUE()? First row value.
38. LAST_VALUE()? Last row value.
39. NTILE()? Divide rows into groups.
40. OVER() Clause? Defines window.

### 5. Advanced Indexing
41. What is Clustered Index? Data physically sorted.
42. What is Non-Clustered Index? Separate structure.
43. Difference? Physical vs Logical ordering.
44. What is Composite Index? Multiple columns.
45. What is Covering Index? Contains all queried columns.
46. What is Unique Index? Enforces uniqueness.
47. What is Full Text Index? Text searching.
48. What is Bitmap Index? Efficient for low-cardinality columns.
49. Why Too Many Indexes Bad? Slower inserts and updates.
50. B+ Tree Complexity? O(log n)

### 6. Stored Procedures
51. What is Stored Procedure? Reusable SQL program.
52. Advantages? Performance and reusability.
53. Procedure vs Function? Function returns value.
54. Can Procedure Return Multiple Values? Yes.
55. Can Procedure Accept Parameters? Yes.
56. Why Use Procedures? Business logic in DB.
57. Procedure Execution? EXEC command.
58. Procedure Security? Controlled access.
59. Procedure Compilation? Precompiled.
60. Performance Benefit? Reduced network traffic.

### 7. Functions & Triggers
61. What is Function? Reusable SQL block.
62. Function Returns? Single value.
63. What is Trigger? Automatic action.
64. Trigger Events? INSERT, UPDATE, DELETE.
65. BEFORE Trigger? Runs before operation.
66. AFTER Trigger? Runs after operation.
67. INSTEAD OF Trigger? Replaces operation.
68. Trigger Uses? Auditing and validation.
69. Trigger Disadvantage? Harder debugging.
70. Trigger Example? Auto-update timestamp.

### 8. Query Optimization
71. What is Query Optimization? Improve query speed.
72. What is Execution Plan? How query executes.
73. What is Explain Plan? Shows execution details.
74. Full Table Scan? Scan all rows.
75. Index Scan? Use index.
76. Why Avoid SELECT *? Fetches unnecessary data.
77. Why Avoid Functions in WHERE? May prevent index usage.
78. What is Predicate Pushdown? Filter early.
79. What is Cost Based Optimization? Uses statistics.
80. Most Important Optimization? Proper indexing.

### 9. Advanced SQL Concepts
81. What is Materialized View? View storing actual data.
82. View vs Materialized View? Virtual vs Physical.
83. What is Partitioning? Splitting table.
84. Horizontal Partitioning? Split rows.
85. Vertical Partitioning? Split columns.
86. What is Sharding? Distributed partitioning.
87. What is Replication? Data duplication.
88. Master Slave Replication? One write, many reads.
89. Read Replica? Read-only copy.
90. Why Partition Tables? Improve performance.

### 10. Most Asked Product-Based Questions
91. Difference Between RANK and DENSE_RANK? RANK leaves gaps, DENSE_RANK doesn't.
92. Difference Between DELETE, DROP, TRUNCATE? Rows vs Structure vs Data.
93. Difference Between WHERE and HAVING? Before vs After grouping.
94. Difference Between UNION and UNION ALL? Removes duplicates vs Keeps duplicates.
95. Difference Between EXISTS and IN? EXISTS faster for large data.
96. Difference Between Clustered and Non-Clustered Index? Physical vs Logical.
97. What is CTE? Temporary query result.
98. What is Window Function? Calculations across rows.
99. How to Find Second Highest Salary? Using DENSE_RANK or Subquery.
100. How to Optimize Slow Query? Indexes, Execution Plan, Query Rewrite.

### SQL Interview Master Checklist
- [ ] Joins
- [ ] Self Join
- [ ] Subqueries
- [ ] Correlated Subqueries
- [ ] EXISTS
- [ ] IN
- [ ] CTE
- [ ] Recursive CTE
- [ ] Window Functions
- [ ] ROW_NUMBER
- [ ] RANK
- [ ] DENSE_RANK
- [ ] LEAD
- [ ] LAG
- [ ] Indexing
- [ ] Clustered Index
- [ ] Non-Clustered Index
- [ ] Stored Procedures
- [ ] Functions
- [ ] Triggers
- [ ] Execution Plans
- [ ] Query Optimization
- [ ] Partitioning
- [ ] Sharding
- [ ] Replication

---
END OF ADVANCED SQL HANDBOOK
