# 🎓 UNIVERSITY COURSE MANAGEMENT SYSTEM
### A Relational Database Project Using PostgreSQL & SQL

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Database_Management-orange?style=for-the-badge)
![Database](https://img.shields.io/badge/Database-Relational-blue?style=for-the-badge)
![Project](https://img.shields.io/badge/Project-Completed-success?style=for-the-badge)

**Database Design | CRUD Operations | Joins | Subqueries | Aggregate Functions | Window Functions**

---

## 📌 Project Overview

The **University Course Management System** is a PostgreSQL-based relational database project designed to manage university academic information efficiently.

The project focuses on managing students, courses, instructors, departments, and course enrollments through a structured relational database.

It demonstrates practical SQL skills through database creation, table relationships, CRUD operations, data retrieval, filtering, aggregate functions, joins, subqueries, date functions, string functions, window functions, and conditional expressions.

This project provides hands-on experience in designing and querying a real-world university database system.

---

## 🎯 Project Objectives

The main objectives of this project are:

- Design a structured relational database for university management.
- Create and manage multiple interconnected tables.
- Establish Primary Key and Foreign Key relationships.
- Perform CRUD operations on all database tables.
- Retrieve student and course information using SQL queries.
- Analyze student enrollment across different courses.
- Calculate aggregate statistics using SQL functions.
- Implement INNER JOIN and LEFT JOIN operations.
- Apply nested subqueries and window functions.
- Use CASE expressions for conditional classification.

---

## 📑 Table of Contents

| No. | Section |
|---|---|
| 01 | 📌 Project Overview |
| 02 | 🎯 Project Objectives |
| 03 | 🗂️ Database Overview |
| 04 | 🔗 Database Architecture & Relationships |
| 05 | 🛠️ Technologies Used |
| 06 | 🚀 Database Setup |
| 07 | 📊 SQL Queries – 16 Practical Queries |
| 08 | 📚 SQL Concepts Demonstrated |
| 09 | 🎓 Learning Outcomes |
| 10 | 📁 Project Structure |
| 11 | 👨‍💻 Author |
| 12 | ⭐ Project Summary |

---

## 🗂️ Database Overview

The database contains **5 interconnected tables** designed to manage university academic operations.

### Database Statistics

| Database Component | Records |
|---|---:|
| Departments | 2 |
| Students | 12 |
| Courses | 8 |
| Instructors | 4 |
| Enrollments | 20 |
| **Total Records** | **46** |

### Database Tables

| Table Name | Description |
|---|---|
| `Departments` | Stores university department information |
| `Students` | Stores student personal and enrollment information |
| `Courses` | Stores course details and credit information |
| `Instructors` | Stores instructor details and salary information |
| `Enrollments` | Maintains student-to-course enrollment records |

### Table Structure

**1. Departments**

- DepartmentID – Primary Key
- DepartmentName

**2. Students**

- StudentID – Primary Key
- FirstName
- LastName
- Email – Unique
- BirthDate
- EnrollmentDate

**3. Courses**

- CourseID – Primary Key
- CourseName
- DepartmentID – Foreign Key
- Credits – CHECK Constraint

**4. Instructors**

- InstructorID – Primary Key
- FirstName
- LastName
- Email
- DepartmentID – Foreign Key
- Salary

**5. Enrollments**

- EnrollmentID – Primary Key
- StudentID – Foreign Key
- CourseID – Foreign Key
- EnrollmentDate

---

## 🔗 Database Architecture & Relationships

The database follows a relational structure using Primary Keys and Foreign Keys.

### Database Relationship Diagram

```text
                 DEPARTMENTS
                 DepartmentID
                      |
              +-------+-------+
              |               |
              ▼               ▼
           COURSES         INSTRUCTORS
           CourseID        InstructorID
              |
              |
              ▼
          ENROLLMENTS
          EnrollmentID
              |
              +----------------+
              |                |
              ▼                ▼
           STUDENTS          COURSES
           StudentID         CourseID
```

### Foreign Key Relationships

| Child Table | Foreign Key | Parent Table |
|---|---|---|
| Courses | DepartmentID | Departments |
| Instructors | DepartmentID | Departments |
| Enrollments | StudentID | Students |
| Enrollments | CourseID | Courses |

### Database Constraints

| Constraint | Implementation |
|---|---|
| PRIMARY KEY | Unique identification of records |
| FOREIGN KEY | Maintains relationships between tables |
| UNIQUE | Prevents duplicate student emails |
| NOT NULL | Ensures required fields contain values |
| CHECK | Ensures course credits are greater than zero |

---

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| PostgreSQL | Relational Database Management System |
| SQL | Database querying and manipulation |
| pgAdmin 4 | Database management and query execution |

### SQL Features Used

- Database and Table Creation
- INSERT, SELECT, UPDATE, DELETE
- Primary and Foreign Keys
- Aggregate Functions
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Subqueries
- Date Functions
- String Functions
- Window Functions
- CASE Expressions

---

## 🚀 Database Setup

Follow these steps to execute the project on your local machine.

### Step 1: Install PostgreSQL

Download and install PostgreSQL:

https://www.postgresql.org/download/

### Step 2: Open pgAdmin 4

- Launch pgAdmin 4.
- Connect to your PostgreSQL server.
- Open the Query Tool.

### Step 3: Create Database

Execute the following SQL command:

```sql
CREATE DATABASE university_course_management;
```

### Step 4: Select Database

Open the newly created database:

`Databases → university_course_management → Query Tool`

### Step 5: Execute SQL Script

- Open the provided SQL file.
- Copy the complete SQL script.
- Paste it into the Query Tool.
- Execute the script.

### Step 6: Verify Tables

```sql
SELECT * FROM Departments;
SELECT * FROM Students;
SELECT * FROM Courses;
SELECT * FROM Instructors;
SELECT * FROM Enrollments;
```

Your University Course Management database is now ready!

---

## 📊 SQL Queries – 16 Practical Queries

This project implements 16 practical SQL queries to demonstrate database operations and analytical capabilities.

### 1️⃣ Query 1 — CRUD Operations on All Tables

Implemented CRUD operations across all five tables.

**Operations performed:**

| Operation | Description |
|---|---|
| CREATE | Insert new records |
| READ | Retrieve existing records |
| UPDATE | Modify existing records |
| DELETE | Remove records |

**Tables covered:**
- Students
- Courses
- Instructors
- Enrollments
- Departments

**Concepts:** INSERT, SELECT, UPDATE, DELETE.

---

### 2️⃣ Query 2 — Students Who Enrolled After 2022

Retrieves students whose enrollment date is after December 31, 2022.

**Concepts:** WHERE, Date Filtering.

---

### 3️⃣ Query 3 — Mathematics Department Courses

Retrieves up to five courses offered by the Mathematics department.

**Concepts:** WHERE, LIMIT.

---

### 4️⃣ Query 4 — Courses Having More Than 5 Students

Counts the number of students enrolled in each course and displays courses with more than five enrollments.

**Concepts:** COUNT(), GROUP BY, HAVING.

---

### 5️⃣ Query 5 — Students Enrolled in Both SQL and Data Structures

Identifies students enrolled in both:
- Introduction to SQL
- Data Structures

**Concepts:** Multiple JOIN operations, AND condition.

---

### 6️⃣ Query 6 — Students Enrolled in SQL OR Data Structures

Retrieves students enrolled in either Introduction to SQL or Data Structures without duplicate student records.

**Concepts:** INNER JOIN, IN, DISTINCT.

---

### 7️⃣ Query 7 — Average Course Credits

Calculates the average credit value across all available courses.

**Concepts:** AVG().

---

### 8️⃣ Query 8 — Maximum Instructor Salary

Finds the highest instructor salary in the Computer Science department.

**Concepts:** MAX(), WHERE.

---

### 9️⃣ Query 9 — Students Enrolled in Each Department

Calculates the number of unique students enrolled in courses belonging to each department.

**Concepts:** LEFT JOIN, COUNT(DISTINCT), GROUP BY, ORDER BY.

---

### 🔟 Query 10 — INNER JOIN Students and Courses

Retrieves student details along with their corresponding course names.

**Concepts:** INNER JOIN, Multiple Table Relationships.

---

### 1️⃣1️⃣ Query 11 — LEFT JOIN Students and Courses

Retrieves all students and their corresponding courses, including students who do not have an enrollment record.

**Concepts:** LEFT JOIN.

---

### 1️⃣2️⃣ Query 12 — Subquery for Courses Having More Than 10 Students

Finds students enrolled in courses that have more than ten students.

**Concepts:** Nested Subqueries, IN, GROUP BY, HAVING.

---

### 1️⃣3️⃣ Query 13 — Extract Year from Enrollment Date

Extracts the year from each enrollment date.

**Concepts:** EXTRACT(), Date Functions.

---

### 1️⃣4️⃣ Query 14 — Concatenate Instructor Names

Combines the instructor's first name and last name into a single FullName column.

**Concepts:** CONCAT(), String Functions.

---

### 1️⃣5️⃣ Query 15 — Running Total of Student Enrollments

Calculates the running total of student enrollments for each course.

**Concepts:** SUM(), COUNT(), OVER(), Window Functions.

---

### 1️⃣6️⃣ Query 16 — Senior or Junior Student Classification

Classifies students into two categories based on their enrollment date:

- Senior – Enrollment date is at least four years before the current date.
- Junior – All other students.

**Concepts:** CASE, WHEN, THEN, ELSE, CURRENT_DATE, INTERVAL.

---

## 📚 SQL Concepts Demonstrated

| SQL Concept | Application |
|---|---|
| CREATE TABLE | Database Structure |
| INSERT | Data Insertion |
| SELECT | Data Retrieval |
| UPDATE | Data Modification |
| DELETE | Data Removal |
| PRIMARY KEY | Unique Record Identification |
| FOREIGN KEY | Table Relationships |
| UNIQUE | Email Validation |
| CHECK | Credit Validation |
| COUNT() | Record Counting |
| AVG() | Average Calculation |
| MAX() | Maximum Value |
| SUM() | Running Total |
| GROUP BY | Data Grouping |
| HAVING | Aggregate Filtering |
| WHERE | Conditional Filtering |
| INNER JOIN | Matching Records |
| LEFT JOIN | All Left Table Records |
| Subqueries | Nested SQL Queries |
| EXTRACT() | Date Analysis |
| CONCAT() | String Manipulation |
| Window Functions | Running Calculations |
| CASE | Conditional Classification |
| DISTINCT | Duplicate Removal |
| ORDER BY | Sorting |
| LIMIT | Restricting Results |

---

## 🎓 Learning Outcomes

Through this project, I gained practical experience in:

- Relational Database Design
- PostgreSQL Database Management
- Database Table Creation
- Primary Key and Foreign Key Implementation
- Database Constraints
- CRUD Operations
- Data Filtering and Sorting
- Aggregate Functions
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Multiple Table Joins
- Nested Subqueries
- Date and String Functions
- Window Functions
- CASE Expressions
- Real-World SQL Problem Solving

---

## 📁 Project Structure

```text
UNIVERSITY-COURSE-MANAGEMENT-SYSTEM/
│
├── University course management system.sql
│
└── README.md
```

---

## 🔮 Future Scope

The project can be enhanced with additional database capabilities:

- Add examination and student marks management.
- Implement attendance tracking.
- Add semester and academic year management.
- Introduce course instructor assignments.
- Create stored procedures and SQL views.
- Implement triggers for automated database operations.
- Build a frontend application connected to PostgreSQL.
- Develop analytical reports using Power BI.

---

## 👨‍💻 Author

### Manan Patel

**Aspiring Data Analyst | SQL | Python | Data Analytics**

- GitHub: https://github.com/pmanan2031-web

---

## ⭐ Project Summary

The University Course Management System demonstrates the practical implementation of relational database management using PostgreSQL and SQL.

It covers database design, table relationships, CRUD operations, aggregate functions, joins, subqueries, date functions, string manipulation, window functions, and conditional logic.

This project showcases practical SQL knowledge and the ability to solve real-world database management problems.

**Database Design → Table Relationships → CRUD Operations → SQL Queries → Joins → Subqueries → Window Functions → Database Analysis**

---

<p align="center">

**⭐ If you find this project useful, consider giving the repository a star!**

**Built with PostgreSQL & SQL | University Course Management System**

</p>
