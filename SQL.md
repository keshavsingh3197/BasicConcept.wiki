# SQL

- SQL stands for Structured Query Language , and it is used to communicate with the Database. 
- This is a standard language used to perform tasks such as retrieval, updation, insertion and deletion of data from a database

difference between SQL and MySQL?

## SQL vs MySQL

| SQL | MySQL|
| --- | --- |
| SQL is a standard language which stands for Structured Query Language based on the English language | MySQL is a database management system. |
| SQL is the core of the relational database which is used for accessing and managing database. | MySQL is an RDMS (Relational Database Management System) such as SQL Server, Informix etc. |

## What do you mean by DBMS? What are its different types

- Database Management System (DBMS) is a  software application that interacts with the user, applications, and the database itself to capture and analyze data.
- A database is a structured collection of data.

- A DBMS allows a user to interact with the database. The data stored in the database can be modified, retrieved and deleted and can be of any type like strings, numbers, images, etc.

- There are two types of DBMS:

```text
Relational Database Management System: The data is stored in relations (tables). Example – MySQL.
Non-Relational Database Management System: There is no concept of relations, tuples and attributes.  Example – MongoDB
```

## Database

Database is nothing but an organized form of data for easy access, storing, retrieval and managing of data. This is also known as structured form of data which can be accessed in many ways.

Example: School Management Database, Bank Management Database.

## What are tables and Fields?

A table is a set of data that are organized in a model with Columns and Rows. Columns can be categorized as vertical, and Rows are horizontal. A table has specified number of column called fields but can have any number of rows which is called record.

## Primary key

- A primary key is a combination of fields which uniquely specify a row.
- This is a special kind of unique key, and it has implicit `NOT NULL` constraint. It means, Primary key values cannot be NULL.
- A Primary key constraint has automatic unique constraint defined on it.

## Unique key?

- A Unique key constraint uniquely identified each record in the database. This provides uniqueness for the column or set of columns.
- A Primary key constraint has automatic unique constraint defined on it. But not, in the case of Unique Key.
- There can be many unique constraint defined per table, but only one Primary key constraint defined per table.

## Foreign key?

- A foreign key is one table which can be related to the primary key of another table.
- Relationship needs to be created between two tables by referencing foreign key with the primary key of another table.

## What are some common clauses used with SELECT query in SQL?

- `WHERE clause`: In SQL, the WHERE clause is used to filter records that are required depending on certain criteria.
- `ORDER BY clause`: The ORDER BY clause in SQL is used to sort data in ascending (ASC) or descending (DESC) order depending on specified field(s) (DESC).
- `GROUP BY clause`: GROUP BY clause in SQL is used to group entries with identical data and may be used with aggregation methods to obtain summarised database results.
- `HAVING clause` in SQL is used to filter records in combination with the GROUP BY clause. It is different from WHERE, since the WHERE clause cannot filter aggregated records.

## What is Cursor? How to use a Cursor?

`A cursor in the context of databases is a database object used to retrieve, manipulate, and navigate through a result set row-by-row. When you execute a query that returns multiple rows, you can use a cursor to move through the results one at a time, which can be useful for performing operations on each row individually.`

- After any variable declaration, DECLARE a cursor. A SELECT Statement must always be coupled with the cursor definition.
- To start the result set, move the cursor over it. Before obtaining rows from the result set, the OPEN statement must be executed.
- To retrieve and go to the next row in the result set, use the FETCH command.
- To disable the cursor, use the CLOSE command.
- Finally, use the DEALLOCATE command to remove the cursor definition and free up the resources connected with it.

<details>
<summary></summary>

```sql
-- Example table 'Employees' with columns 'ID', 'FirstName', 'LastName', and 'Salary'

-- Step 1: Declare the cursor
DECLARE employee_cursor CURSOR FOR
SELECT FirstName, LastName, Salary FROM Employees WHERE Salary < 50000;

-- Step 2: Open the cursor
OPEN employee_cursor;

-- Step 3: Fetch the next row from the cursor
DECLARE @FirstName NVARCHAR(50), @LastName NVARCHAR(50), @Salary DECIMAL(10,2);

FETCH NEXT FROM employee_cursor INTO @FirstName, @LastName, @Salary;

-- Process each row (loop through the result set)
WHILE @@FETCH_STATUS = 0
BEGIN
    -- Example of processing: Print a message for each employee
    PRINT 'Employee ' + @FirstName + ' ' + @LastName + ' earns less than 50000.';

    -- Fetch the next row
    FETCH NEXT FROM employee_cursor INTO @FirstName, @LastName, @Salary;
END

-- Step 4: Close the cursor
CLOSE employee_cursor;

-- Step 5: Deallocate the cursor
DEALLOCATE employee_cursor;
```

</details>

## What is an SQL statement? Give some examples

- Also known as an SQL command.
- It's a string of characters interpreted by the SQL engine as a legal command and executed accordingly.
- Some examples of SQL statements are SELECT, CREATE, DELETE, DROP, REVOKE, and so on.

## What types of SQL commands (or SQL subsets) do you know?

1. `Data Definition Language (DDL)` – to define and modify the structure of a database.
    - CREATE, ALTER TABLE, DROP, TRUNCATE, and ADD COLUMN
2. `Data Manipulation Language (DML)` – to access, manipulate, and modify data in a database.
    - UPDATE, DELETE, and INSERT
3. `Data Control Language (DCL)` – to control user access to the data in the database and give or revoke privileges to a specific user or a group of users.
    - GRANT and REVOKE
4. `Transaction Control Language (TCL)` – to control transactions in a database.
    - COMMIT, SET TRANSACTION, ROLLBACK, and SAVEPOINT
5. `Data Query Language (DQL)` – to perform queries on the data in a database to retrieve the necessary information from it.
    - SELECT

## What is an index?

`A special data structure related to a database table and used for storing its important parts and enabling faster data search and retrieval. Indexes are especially efficient for large databases, where they significantly enhance query performance.`

## What types of indexes do you know?

- Unique index – doesn't allow duplicates in a table column and hence helps maintain data integrity.
- Clustered index – defines the physical order of records of a database table and performs data searching based on the key values. A table can have only one clustered index.
- Non-clustered index – keeps the order of the table records that doesn't match the physical order of the actual data on the disk. It means that the data is stored in one place and a non-clustered index – in another one. A table can have multiple non-clustered indexes.
