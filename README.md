# QueryLab — DBMS Course Project

An interactive web application that demonstrates core **Database Management Systems** concepts through a live, queryable interface. Built with Python and Streamlit, the app loads CSV data into an in-memory SQLite database and exposes a full suite of DBMS operations through a point-and-click UI.

---

## About the Project

This project was built as part of a **Database Management Systems course** to demonstrate practical understanding of the topics covered throughout the semester. Rather than a static report, we built a working dashboard where every core concept — from basic DML to normalization theory — can be executed and observed in real time.

---

## Features

| Feature | DBMS Concept Demonstrated |
|---|---|
| Display & Filter Records | Basic SQL `SELECT`, `WHERE` |
| Aggregate Functions | `SUM`, `AVG`, `COUNT`, `MAX`, `MIN` |
| Group By | `GROUP BY` clause |
| Insert / Update / Delete | Data Manipulation Language (DML) |
| Join Tables | `INNER JOIN` across relational tables |
| Set Operations | Union, Intersection, Difference (Relational Algebra) |
| Transactions | TCL — `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` |
| Normalization Calculator | 2NF & 3NF analysis, decomposition, dependency preservation |
| Data Visualization | Bar chart plotting from query results |

---

## Requirements

Install the following libraries before running the app:

```bash
pip install streamlit pandas matplotlib
```

`sqlite3`, `os`, and `itertools` are part of Python's standard library and require no installation.

---

## Running the App

```bash
streamlit run DBMSProject.py
```

Once running, expand the **Load Data** section, enter the path to a folder containing CSV files, and click **Load from Folder**. The app will load each CSV as a table into an in-memory SQLite database and all operations will be available from the sidebar.

---

## Module Breakdown

### Basic Operations
Select any loaded table to display, filter, insert, update, or delete records. All standard DML operations are supported with a form-based interface.

### Aggregation & Group By
Choose a table, a grouping column, an aggregate column, and a function (SUM, AVG, COUNT, MAX, MIN). Results are displayed as a DataFrame and can be piped into the Plot module.

### Join Tables
Select two tables and the columns to join on. Produces a joined result set limited to 20 rows for preview.

### Set Operations
Perform Union, Intersection, Difference (A-B), Difference (B-A), and Symmetric Difference on column sets selected from any two loaded tables.

### Transactions (TCL)
A step-by-step transaction control panel covering:
- `BEGIN` — start a transaction
- `SAVEPOINT` — create named checkpoints
- `ROLLBACK TO` — partial undo to a savepoint
- `ROLLBACK` — full undo of the transaction
- `COMMIT` — permanently save all changes

All DML operations performed while a transaction is active are held as pending until committed or rolled back.

### Normalization Calculator
Input a relation schema (attributes) and a set of functional dependencies. The tool will:
1. Compute all candidate keys and identify the primary key
2. Identify prime and non-prime attributes
3. Detect 2NF violations (partial dependencies) or 3NF violations (transitive dependencies)
4. Decompose the relation into compliant sub-relations
5. Verify dependency preservation across the decomposition

---

## Authors

- Krissh Khaneja
- Ruturaj Bannati
- Ritwik Goyal

---

## License

This project is submitted as academic coursework.
