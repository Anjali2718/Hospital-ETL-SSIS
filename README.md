# 🏥 Hospital Management Data Warehouse using SSIS

## 📌 Project Overview

This project demonstrates an end-to-end ETL (Extract, Transform, Load) pipeline using SQL Server Integration Services (SSIS) to build a Hospital Management Data Warehouse.

The project processes messy hospital data from multiple CSV source files, applies data cleaning and transformations, and loads the cleaned data into a SQL Server Star Schema Data Warehouse.

This project simulates a real-world healthcare analytics environment where data arrives from different departments in inconsistent formats.

---

# 🚀 Technologies Used

| Technology    | Purpose                     |
| ------------- | --------------------------- |
| SQL Server    | Database Management         |
| SSMS          | SQL Query Execution         |
| SSIS          | ETL Development             |
| Visual Studio | SSIS Project Development    |
| CSV Files     | Source Data                 |
| GitHub        | Version Control & Portfolio |

---

# 📂 Source Files

The project uses three source CSV files:

| File Name               | Description                            |
| ----------------------- | -------------------------------------- |
| doctors.csv             | Doctor master data                     |
| patients.csv            | Patient registration data              |
| hospital_admissions.csv | Admission and billing transaction data |

---

# 🧠 Project Objectives

The ETL pipeline performs the following tasks:

* Read hospital data from multiple CSV files
* Clean inconsistent and invalid data
* Transform data into business-ready format
* Build a Star Schema Data Warehouse
* Load dimension and fact tables
* Implement SSIS transformations and lookups
* Generate analytical reporting structure

---

# ⭐ Star Schema Design

```text
          DimDoctor
               |
DimPatient — FactAdmissions — DimHospital
               |
            DimDate
```

---

# 🗄️ Data Warehouse Tables

## Dimension Tables

* DimDoctor
* DimPatient
* DimHospital
* DimDate

## Fact Table

* FactAdmissions

---

# 🧹 Data Cleaning & Transformations

## patients.csv

| Column           | Transformation                                    |
| ---------------- | ------------------------------------------------- |
| Email            | Invalid/blank emails replaced with 'Not Provided' |
| InsuranceHolder  | Standardized to Yes/No                            |
| Age              | Converted to integer                              |
| RegistrationDate | Converted to DATE                                 |
| Gender           | Trimmed whitespace                                |

---

## doctors.csv

| Column          | Transformation                                    |
| --------------- | ------------------------------------------------- |
| Qualification   | Converted from space-separated to comma-separated |
| ExperienceYears | Converted to integer                              |
| ConsultationFee | Converted to integer                              |
| DoctorName      | Trimmed whitespace                                |

---

## hospital_admissions.csv

| Column          | Transformation                    |
| --------------- | --------------------------------- |
| AdmissionType   | Converted to uppercase            |
| BillAmount      | Invalid values replaced with NULL |
| AdmissionDate   | Converted to DATE                 |
| DischargeDate   | Converted to DATE                 |
| LengthOfStay    | Converted to integer              |
| ConsultationFee | Converted to integer              |

---

# 🔄 ETL Workflow

## Step 1: Extract

* Read data from CSV files using Flat File Connection Managers

## Step 2: Transform

* Clean invalid data
* Standardize inconsistent values
* Convert data types
* Apply lookups for surrogate keys
* Generate DateKey

## Step 3: Load

* Load cleaned data into SQL Server Data Warehouse

---

# 🔗 SSIS Concepts Used

* Control Flow
* Data Flow Tasks
* Sequence Containers
* Flat File Connections
* OLE DB Connections
* Derived Column Transform
* Data Conversion Transform
* Lookup Transform
* Conditional Split
* Row Count Transform
* SSIS Parameters
* Error Output Handling

---

# 📊 Validation Queries

The following validations were performed:

* Dimension and Fact row count verification
* InsuranceHolder standardization validation
* AdmissionType uppercase validation
* Invalid BillAmount validation
* Star Schema join verification
* Monthly revenue summary generation

---

# 📁 Project Structure

```text
Hospital-ETL-SSIS
│
├── SSIS_Project
├── SQL_Scripts
├── Source_Files
├── Screenshots
├── Project_Report
└── README.md
```

---

# 📸 Recommended Screenshots

Add screenshots for:

* Star Schema Design
* SSIS Control Flow
* Data Flow for Dimensions
* Data Flow for Fact Table
* Lookup Transform Configuration
* Derived Column Expressions
* Final SQL Output
* Validation Query Results

---

# 🎯 Learning Outcomes

This project helped in understanding:

* ETL Development using SSIS
* Data Warehouse Design
* Star Schema Modeling
* Data Cleaning Techniques
* SQL Server Integration Services
* Surrogate Key Management
* Fact and Dimension Relationships
* Real-world Healthcare Analytics Workflow

---

# 📌 Key Highlights

✅ End-to-End ETL Pipeline
✅ Real-world Healthcare Dataset
✅ Data Cleaning and Transformation
✅ Star Schema Data Warehouse
✅ SQL Server + SSIS Integration
✅ Beginner-Friendly ETL Project

