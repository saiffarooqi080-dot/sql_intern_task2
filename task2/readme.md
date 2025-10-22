# SQL Developer Internship - Task 2: Data Insertion and Handling Nulls

This repository contains the solution for Task 2 of the SQL Developer Internship. [cite_start]The objective of this task is to practice Data Manipulation Language (DML) commands, specifically `INSERT`, `UPDATE`, and `DELETE`, and to handle missing data using `NULL`. [cite: 3, 4]

## Project Overview

The task uses a simple `e_commerce` database with four tables:
* `Customers`
* `Products`
* `Orders`
* `Order_Items`

The SQL script (`task_2_solution.sql`) first builds this schema, populates it with initial data, and then executes a series of practice exercises to demonstrate the key concepts.

## Key Concepts Covered

This task provides practical examples of the following SQL concepts:

* **Data Manipulation Language (DML):**
    * [cite_start]`INSERT INTO`: Adding new rows of data. [cite: 8]
    * `UPDATE`: Modifying existing data in one or more rows/columns.
    * `DELETE`:Removing rows from a table.
* **Data Integrity and Constraints:**
    * [cite_start]`NOT NULL`: Enforcing that a column must have a value. 
    * `UNIQUE`:Ensuring all values in a column are distinct.
    * `CHECK`:Validating that data meets a specific condition (e.g., `price >= 0`).
    * `FOREIGN KEY`: Establishing relationships between tables.
* [cite_start]**Null Handling:** [cite: 9]
    * Inserting `NULL` values explicitly.
    * [cite_start]Inserting partial data, allowing `NULL` to be set automatically. [cite: 17, 20]
    * [cite_start]Using `IS NULL` in a `WHERE` clause to find and update missing data. 
* **Referential Actions:**
    * `ON DELETE RESTRICT`: (Used in `Order_Items`) Prevents a parent row from being deleted if child rows exist.
    * [cite_start]`ON DELETE CASCADE`: (Used in `Orders`) Automatically deletes child rows when a parent row is deleted. 
* **Advanced DML:**
    * [cite_start]`INSERT INTO ... SELECT`: Populating a table with data from another query. 
    * [cite_start]Updating multiple rows at once using a `WHERE` condition. 

## Steps Executed in the SQL File

1.  **Schema Creation:** The `e_commerce` database and its four tables (`Customers`, `Products`, `Orders`, `Order_Items`) were created.
2.  **Initial Population:** Sample data was inserted into all tables to create a realistic dataset to work with.
3.  **`INSERT` Practice:**
    * Added a new customer with all fields specified.
    * Added another customer with partial data, letting `phone_number` default to `NULL`.
    * Added a new product using an `INSERT ... SELECT` statement, calculating its price based on another product.
4.  **`UPDATE` Practice:**
    * Updated a single row to add a phone number where it `IS NULL`.
    * Updated multiple columns in a single row (changed a product's name and price).
    * Updated multiple rows at once (applied a 10% price increase to all products under $50).
5.  **`DELETE` Practice:**
    * Deleted a simple row (a customer with no orders).
    * Demonstrated how `ON DELETE RESTRICT` works by showing the *correct* way to delete a product (deleting its `Order_Items` first).
    * Demonstrated `ON DELETE CASCADE` by deleting a customer, which automatically deleted their associated orders.

## Outcome

[cite_start]The exercise was completed successfully, resulting in a populated database where DML commands were used to modify data, manage dependencies, and ensure data consistency. [cite: 11]
