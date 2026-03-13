# Power BI – Advanced HR Data Modeling, KPIs & Interactive Dashboards

## Project Overview

This project consists of building a **professional interactive HR dashboard using Power BI**.
The goal is to analyze workforce data to help management understand **employee distribution, retention, turnover, and workforce trends**.

The dashboard uses **HR datasets** including employee information, employment history, salary data, and demographic attributes.

The final result is a **multi-page interactive dashboard** designed with a professional layout and advanced analytical features.

---

## Objectives

The main objectives of this project are:

* Import and clean HR datasets
* Transform and prepare data using Power Query
* Design a **Star Schema data model**
* Create advanced **DAX measures**
* Build **interactive Power BI dashboards**
* Apply professional **data visualization and UX design**

---

## Dataset

The project uses the following datasets:

* `people_data.csv` → Employee personal and demographic information
* `people_employment_history.csv` → Employment history, department, job level, termination data

The data includes:

* Employee identifiers
* Department and hierarchy
* Job levels
* Salaries and bonuses
* Demographic information (age, gender, race)
* Education level
* Marital status
* Location
* Termination information

---

## Data Model

The project follows a **Star Schema** architecture.

### Fact Table

* **People Fact**

### Dimension Tables

* Department Dim
* Job Level Dim
* Termination Dim
* Demographic Dim
* Education Dim
* Location Dim
* Marital Dim
* Manager Dim

This structure improves **performance, scalability, and analytical flexibility**.

---

## Key HR KPIs

The dashboard includes several important HR metrics:

### Headcount

* Total Headcount
* Headcount by Department
* Headcount by Job Level
* Headcount by City
* On-site vs Remote employees

### Retention

* Global Retention Rate
* Retention by Department
* Retention by Job Level

### Turnover

* Turnover Rate
* Turnover by Department
* Turnover by Job Level
* Termination Type and Reason

---

## Dashboard Structure

### Landing Page

* Project introduction
* Navigation buttons to main dashboards
* Clean professional design

### Headcount Page

Displays workforce distribution using:

* KPI: Total Headcount
* Department drill-down charts
* Job Level distribution
* On-site vs Remote employees
* Geographic employee map
* Demographic analysis

### Retention Page

Focuses on employee retention:

* Global retention KPI
* Slope chart (Min–Max retention)
* Retention by Department and Job Level
* Starting and Ending headcount

### Turnover Page

Analyzes employee departures:

* Global turnover KPI
* Turnover trend over time
* Termination type and reason
* Employee termination table

---

## Interactive Features

The dashboard includes several interactive components:

* **Slicers**

  * Age
  * Gender
  * Race
  * Department
  * Job Level
  * Education
  * Marital Status
  * Location

* **Bookmarks**

  * Dynamic slicer panel

* **Tooltips**

  * Employee details
  * Salary insights
  * Top and Bottom salary analysis

---

## Tools & Technologies

* Power BI
* Power Query
* DAX (Data Analysis Expressions)
* Star Schema Data Modeling

---

## Project Duration

5 working days

---

## Author

Mina El Aacharate
Data Analyst Student
