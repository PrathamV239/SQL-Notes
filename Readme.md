# 📄 SQL Revision Cheatsheet

## **1. Types of SQL Statements**

* **DDL (Data Definition Language)** → Defines & modifies database structure
  Commands: `CREATE`, `ALTER`, `DROP`, `TRUNCATE`, `RENAME`
* **DML (Data Manipulation Language)** → Works with data
  Commands: `INSERT`, `UPDATE`, `DELETE`, `SELECT`
* **DTL / TCL (Transaction Control Language)** → Manages transactions
  Commands: `COMMIT`, `ROLLBACK`, `SAVEPOINT`
* **DCL (Data Control Language)** → Manages user permissions
  Commands: `GRANT`, `REVOKE`

---

## **2. CREATE TABLE**

```sql
CREATE TABLE table_name (
    column1 datatype(size),
    column2 datatype(size),
    ...
);
```

**Example:**

```sql
CREATE TABLE employee (
    employee_id NUMBER(3),
    first_name VARCHAR2(10),
    last_name VARCHAR2(10),
    hire_date DATE,
    salary NUMBER(10)
);
```

---

## **3. View Table Structure**

```sql
DESC table_name;
```

Example:

```sql
DESC employee;
```

---

## **4. ALTER TABLE**

### Add Column

```sql
ALTER TABLE table_name ADD column_name datatype(size);
```

### Modify Column

```sql
ALTER TABLE table_name MODIFY column_name new_datatype(size);
```

### Drop Column

```sql
ALTER TABLE table_name DROP COLUMN column_name;
```

### Rename Column

```sql
ALTER TABLE table_name RENAME COLUMN old_name TO new_name;
```

---

## **5. DROP / TRUNCATE / RENAME Table**

### Drop (Delete table structure & data)

```sql
DROP TABLE table_name;
```

### Truncate (Delete all rows, keep structure)

```sql
TRUNCATE TABLE table_name;
```

### Rename Table

```sql
RENAME old_table TO new_table;
```

---

## **6. INSERT**

### Insert All Columns

```sql
INSERT INTO table_name VALUES (val1, val2, ...);
```

### Insert Specific Columns

```sql
INSERT INTO table_name (col1, col2) VALUES (val1, val2);
```

**Tip:** Strings & dates in single quotes `' '`.

---

## **7. DELETE**

### Delete All Rows

```sql
DELETE FROM table_name;
```

### Delete with Condition

```sql
DELETE FROM table_name WHERE condition;
```

---

## **8. UPDATE**

### Single Column

```sql
UPDATE table_name SET col1 = value WHERE condition;
```

### Multiple Columns

```sql
UPDATE table_name SET col1 = value1, col2 = value2 WHERE condition;
```

---

## **9. SELECT**

### All Columns

```sql
SELECT * FROM table_name;
```

### Specific Columns

```sql
SELECT col1, col2 FROM table_name;
```

### With Alias

```sql
SELECT col1 AS alias1, col2 AS alias2 FROM table_name;
```

---

✅ **Quick Memory Hooks**:

* **CREATE →** Make structure
* **ALTER →** Change structure
* **DROP →** Delete structure
* **TRUNCATE →** Delete all data (fast)
* **RENAME →** Change name
* **INSERT →** Add rows
* **DELETE →** Remove rows
* **UPDATE →** Change data
* **SELECT →** Get data

---
