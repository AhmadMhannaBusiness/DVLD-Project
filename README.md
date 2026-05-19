# Driving and Vehicle Licensing Department (DVLD) System

A comprehensive desktop application designed to manage and automate the processes of driving licenses, vehicle registrations, tests, and applications within a Driving and Vehicle Licensing Department. 

## 🛠️ System Architecture & Technologies
This project is built using a strict **3-Tier Architecture** pattern to ensure clean separation of concerns, maintainability, and scalability:
* **Presentation Layer (DVLD):** Windows Forms (C#) providing a responsive and user-friendly desktop interface.
* **Business Logic Layer (DVLD_Business):** Handles all validation, business rules, and core workflow processing.
* **Data Access Layer (DVLD_DataAccess):** Manages direct communication with the database using ADO.NET and optimized SQL queries.
* **Database:** SQL Server.

## 🚀 Key Features
* **Application Management:** Track and process different types of license applications (New, Renew, Replace, International).
* **People & User Management:** Comprehensive system to manage system users, roles, permissions, and citizen profiles.
* **Tests & Technical Inspections:** Schedule and record outcomes for vision, theory, and practical driving tests.
* **License Issuance & Verification:** Automated checks for age, legal status, and test completions before issuing licenses.
