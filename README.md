# Inventory-order-management-db
# Inventory & Order Management System

## Project Overview

The Inventory & Order Management System is a MySQL-based database project designed to manage inventory, warehouses, suppliers, customer orders, purchase orders, and inventory transactions. The system helps businesses keep track of product stock, process customer orders, manage supplier purchases, generate sales reports, and identify low-stock products.

This project demonstrates the use of relational database concepts, including normalization, primary keys, foreign keys, joins, aggregate functions, and transaction management.

---

## Objectives

* Manage inventory records efficiently.
* Store supplier and warehouse information.
* Process customer orders.
* Maintain purchase orders from suppliers.
* Track inventory transactions.
* Generate sales reports.
* Monitor low-stock products.
* Demonstrate transaction control using SQL.

---

## Features

* Inventory Management
* Warehouse Management
* Supplier Management
* Customer Management
* Order Processing
* Purchase Order Management
* Inventory Transaction Tracking
* Low-Stock Alerts
* Sales Reporting
* Transaction Support using COMMIT, ROLLBACK, and SAVEPOINT

---

## Technologies Used

* MySQL
* SQL
* MySQL Workbench
* Git
* GitHub

---

## Database Tables

The project consists of the following tables:

1. Suppliers
2. Warehouses
3. Products
4. Customers
5. Orders
6. Order_Details
7. Purchase_Orders
8. Purchase_Details
9. Inventory_Transactions

---

## Database Relationships

* One supplier can supply multiple products.
* One warehouse can store multiple products.
* One customer can place multiple orders.
* One order can contain multiple products.
* One supplier can receive multiple purchase orders.
* One purchase order can contain multiple purchased products.
* Each inventory transaction is associated with one product.

---

## SQL Concepts Used

* CREATE DATABASE
* CREATE TABLE
* INSERT
* SELECT
* UPDATE
* Aggregate Functions (SUM, COUNT)
* GROUP BY
* ORDER BY
* INNER JOIN
* Primary Keys
* Foreign Keys
* Transactions

  * START TRANSACTION
  * COMMIT
  * ROLLBACK
  * SAVEPOINT

---

## Project Structure

```text
Inventory-Order-Management-System/
│
├── database/
│   └── inventory_order_management.sql
│
├── screenshots/
│   ├── tables.png
│   ├── outputs.png
│   └── reports.png
│
└── README.md
```

---

## How to Run the Project

1. Install MySQL Server and MySQL Workbench.
2. Open MySQL Workbench.
3. Create a new database or execute the provided SQL script.
4. Run all CREATE TABLE statements.
5. Execute the INSERT statements to populate sample data.
6. Run the SQL queries to view reports and outputs.

---

## Sample Queries

The project includes SQL queries for:

* Displaying all products
* Viewing supplier information
* Viewing warehouse details
* Customer order reports
* Purchase order reports
* Inventory transaction reports
* Low-stock alerts
* Total sales calculation
* Total purchase calculation
* Daily sales reports
* Best-selling products
* Warehouse stock reports

---

## Transaction Support

The project demonstrates transaction management using:

* COMMIT
* ROLLBACK
* SAVEPOINT

These commands help maintain database consistency and data integrity during updates.

---

## Learning Outcomes

Through this project, the following database concepts were implemented:

* Database Design
* Relational Database Modeling
* Primary and Foreign Keys
* Data Normalization
* SQL Queries
* Joins
* Aggregate Functions
* Transaction Management
* Inventory and Order Management System Design

---

## Future Enhancements

The project can be extended by adding:

* User Authentication
* Barcode Integration
* Invoice Generation
* Dashboard Reports
* Role-Based Access Control
* Automatic Email Notifications
* Product Return Management
* Sales Analytics
* Web-Based Interface

---

## Author

**Name:** Priyanka Yadav

**Course:** B.Tech – Computer Science & Engineering (Data Science)

**Project:** Inventory & Order Management System

**Database:** MySQL

---

## License

This project is developed for educational and academic purposes.
