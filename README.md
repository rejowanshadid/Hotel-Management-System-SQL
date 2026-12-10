# Hotel Management System – Relational Database Project (SQL)

Relational database design and SQL query implementation for a **Hotel Management System**, created for **CSC2108 – Introduction to Database** (Fall 24-25, Section [W]) at **American International University–Bangladesh (AIUB)**.

## Overview
A structured database system for managing hotel operations—including guest details, room inventory and bookings, cash/card payments and billing, guest service requests (Laundry, Food, Mini Bar, Room Service, Spa), room supplies (Internet, Satellite, Toiletries, Water), and employee management/room assignments.

## Tech Stack & Design
- **DBMS / Environments:** Oracle Database Express Edition (APEX), Oracle Live SQL
- **Modeling & Normalization:** ER Diagram, UNF → 1NF → 2NF → 3NF normalization across 14 normalized tables (`Guest`, `Guest_Info`, `Guest_Profile`, `Payment`, `Bill`, `Room`, `Room_Booked`, `Room_Request`, `Service_Request`, `Room_Supply`, `Employee_Profile`, `Employee`, `Employee_History`, `Employee_Assigned`)
- **SQL Coverage:** DDL, DML (`INSERT`, `SELECT`, `UPDATE`), string/numeric/date/conversion functions, `NVL` / `NVL2` / `NULLIF` / `DECODE`, filtering & sorting, joins (equijoin, non-equijoin, outer join, self join), and simple/complex views

## Files in This Repository
- **`Final IDB Project.docx`** — Complete project report with ER diagram, normalization steps, table creation/insertion, and SQL query screenshots.
- **`Untitled Diagram.drawio`** — Diagram file in the project workspace.
