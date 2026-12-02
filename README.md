# Java App Migration: Part 1 - JDBC APP

>Author: Mahdi Aouchiche (<https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP>)

## Overview

This Java App Migration Part 1:

Establishes the baseline Employee Management System built as a standalone **console application** using **Core Java, raw JDBC, MySQL, and Maven**.

The Java application allows an administrator to manage employees and departments in a company through an interactive command-line menu, executing direct SQL queries against a relational MySQL database.

>Note: Login info to run the app: `username = Admin`, `password = 123`

---

### Architectural Overview: Baseline Console & JDBC Design

This initial version demonstrates foundational Java database connectivity without any web server or ORM framework, managing connections, SQL execution, and result parsing manually.

| Feature | Implementation Details |
|:---|:---|
| **User Interface** | Interactive command-line interface (CLI) using `java.util.Scanner` for menu navigation and user input. |
| **Database Connectivity** | Direct MySQL connection via `DriverManager.getConnection()` using the MySQL Connector/J JDBC driver. |
| **Query Execution** | Raw SQL statements executed via `PreparedStatement` (preventing SQL injection) and parsed with `ResultSet`. |
| **Data Model** | Plain Old Java Objects (`Employee`, `Department`) with a many-to-many join table managed manually in SQL. |
| **Build & Dependencies** | Managed via Apache Maven (`pom.xml`). |

---

### Key Features & Implementation

#### A. Employee & Department CRUD Operations
* **Create & Read**: Add new employees and departments, list all employees sorted by name, and view employee counts per department.
* **Update & Delete**: Modify employee details (name, age, salary), assign existing employees to departments, and remove records cleanly from MySQL tables.

#### B. Analytical SQL Queries
* **Salary Analytics**: Calculates the average employee salary across the company, finds minimum and maximum salaries, and identifies employees earning the second-highest salary using nested SQL queries.
* **Department Filtering**: Queries departments with at least a specified minimum number of employees using `GROUP BY` and `HAVING` clauses.

#### C. Direct JDBC Resource Management
* **Safe SQL Execution**: Uses parameterized `PreparedStatement` objects for all user-supplied inputs.
* **Resource Cleanup**: Explicitly closes `ResultSet`, `PreparedStatement`, and `Connection` objects to prevent database connection leaks.

---

### Setup & Running Locally

1. **Clone the repository:**
   ```bash
   git clone https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP.git
   ```

2. **Configure MySQL Database:**
   Ensure MySQL is running locally on port `3306` and execute the SQL schema setup script (from `notes.txt` or `src/main/resources`) to create the database and tables. Update your MySQL username and password in the database connection utility class if needed.

3. **Build and Run the Application:**
   Open the project in Eclipse, IntelliJ, or VS Code as a Maven project and run the main application class, or run via Maven:
   ```bash
   mvn compile exec:java
   ```
   When prompted in the console, log in with `username = Admin` and `password = 123`.

---

### Migration Series Roadmap
* **Part 1:** [JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) (Console / JDBC)
* **Part 2:** [Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP) (Java Servlets)
* **Part 3:** [JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP) (JavaServer Pages)
* **Part 4:** [Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP) (Hibernate ORM)
* **Part 5:** [Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP) (Spring IoC XML)
* **Part 6:** [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) (Spring Annotations)
* **Part 7:** [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) (Spring MVC)
* **Part 8:** [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) (Spring Boot 3 / OAuth 2.0)

---

### Java App Migration Series (Complete Roadmap)

Follow the step-by-step evolution of this Employee Management System from a standalone console application to a modern, OAuth 2.0-secured Spring Boot application:

| Part | Repository | Core Architecture & Tech Stack |
|:---|:---|:---|
| **Part 1** | **[JDBC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-1_JDBC-APP) ** | **Console application using Core Java, raw JDBC, SQL, and MySQL.** |
| **Part 2** | [Servlet APP](https://github.com/mahdi-aouchiche/Java-App-Migration-2_Servlet-APP) | Web application introducing a browser UI with Java Servlets and JDBC. |
| **Part 3** | [JSP APP](https://github.com/mahdi-aouchiche/Java-App-Migration-3_JSP-APP) | Separating presentation views from Servlet controllers using JavaServer Pages (JSP). |
| **Part 4** | [Hibernate APP](https://github.com/mahdi-aouchiche/Java-App-Migration-4_HIBERNATE-APP) | Replacing raw SQL with Hibernate ORM, HQL, many-to-many mapping, and 2nd-level caching. |
| **Part 5** | [Spring XML Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-5_Spring-XML-Configuration-APP) | Introducing Spring IoC and Dependency Injection via XML configuration (`applicationContext.xml`). |
| **Part 6** | [Spring Annotation Configuration APP](https://github.com/mahdi-aouchiche/Java-App-Migration-6_Spring-Annotation-Configuration-APP) | Migrating Spring IoC from XML to Java annotations (`@Configuration`, `@Bean`, `@Service`, `@Repository`). |
| **Part 7** | [Spring MVC APP](https://github.com/mahdi-aouchiche/Java-App-Migration-7_Spring-MVC-APP) | Refactoring Servlets into `@Controller` classes with `DispatcherServlet`, JSTL, and Expression Language (EL). |
| **Part 8** | [Spring Boot Security with OAuth 2.0 APP](https://github.com/mahdi-aouchiche/Java-App-Migration-8_Spring-Boot-Security-with-OAuth-2.0) | Migrating to Spring Boot 3 with embedded Tomcat, JPA `EntityManager`, and Spring Security OAuth 2.0 (GitHub, Facebook, Google). |
