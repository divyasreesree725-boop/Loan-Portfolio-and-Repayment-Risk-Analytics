# Loan Portfolio & Repayment Risk Analytics

## 📌 Project Overview

An end-to-end **Banking Data Engineering and Analytics project** built using **Databricks, PySpark, Delta Lake, Lakeflow Spark Declarative Pipelines, and Databricks Workflows**.

The project processes customer, loan, repayment, and collection data through a **Medallion Architecture** consisting of Bronze, Silver, and Gold layers.

The final Gold-layer data is used to analyze **loan portfolio performance, repayment behavior, overdue risk, and collection effectiveness** through dashboards.

---

## 🎯 Business Problem

Banks maintain customer, loan, repayment, and collection information across different data sources.

This project creates a structured data pipeline to answer important business questions such as:

- Which loans have overdue EMIs?
- How much money is currently overdue?
- Which branches have the highest overdue amounts?
- Which loan types have the highest repayment risk?
- How is repayment performance changing?
- How effective are collection activities?
- Which collection agents have better outcomes?

---

## 🛠️ Technologies Used

- **Databricks**
- **Python**
- **PySpark**
- **SQL**
- **Delta Lake**
- **Lakeflow Spark Declarative Pipelines**
- **Databricks Workflows**
- **Medallion Architecture**
- **AI/BI Dashboard**

---

## 🏗️ Project Architecture

```text
                    SOURCE DATA
                        │
                        ▼
              ┌───────────────────┐
              │     CSV Files     │
              │                   │
              │ customers.csv     │
              │ loans.csv         │
              │ repayments.csv    │
              │ collections.csv   │
              └─────────┬─────────┘
                        │
                        ▼
              ┌───────────────────┐
              │   BRONZE LAYER    │
              │   Raw Ingestion   │
              │   Auto Loader     │
              └─────────┬─────────┘
                        │
                        ▼
              ┌───────────────────┐
              │   SILVER LAYER    │
              │ Cleaning &        │
              │ Validation        │
              └─────────┬─────────┘
                        │
                        ▼
              ┌───────────────────┐
              │    GOLD LAYER     │
              │ Business Analytics│
              └─────────┬─────────┘
                        │
                        ▼
              ┌───────────────────┐
              │   AI/BI DASHBOARD │
              └───────────────────┘
```

The project follows the **Medallion Architecture**, where data becomes progressively cleaner and more business-ready from Bronze → Silver → Gold.

---

## 📂 Source Data

The project uses four source datasets:

| Dataset | Description |
|---|---|
| `customers.csv` | Customer master information |
| `loans.csv` | Loan accounts and loan terms |
| `repayments.csv` | Monthly EMI and payment records |
| `collections.csv` | Collection follow-up records |

The source data is synthetic and was created for learning and analytics purposes.

### Dataset Relationships

```text
customers
    │
    │ customer_id
    ▼
  loans
    │
    ├───────────────┐
    │               │
    │ loan_id       │ loan_id
    ▼               ▼
repayments      collections
```

A customer can have multiple loans, while each loan can have multiple repayment records and collection contacts.

---

# 🥉 Bronze Layer — Raw Ingestion

The Bronze layer preserves the original source data before applying transformations.

### Bronze Tables

```text
bronze_customers
bronze_loans
bronze_repayments
bronze_collections
```

The pipeline uses **Auto Loader / cloudFiles** to ingest the CSV files.

The Bronze layer also adds:

- `ingestion_timestamp`
- `source_file_name`

Source values are initially preserved as strings.

---

# 🥈 Silver Layer — Cleaning & Validation

The Silver layer transforms raw records into reliable and standardized data.

### Data Cleaning

The pipeline performs operations such as:

- Trimming text fields
- Standardizing uppercase/lowercase values
- Converting dates
- Converting numeric fields
- Handling invalid values
- Detecting duplicate records
- Applying business validation rules

### Validation

Invalid records are separated into rejected records with validation reasons.

Examples of validation include:

- Missing customer IDs
- Invalid credit scores
- Invalid loan amounts
- Invalid interest rates
- Invalid EMI amounts
- Invalid repayment status
- Duplicate IDs
- Invalid collection information

This allows valid records to continue into analytics while problematic records remain traceable.

---

# 🥇 Gold Layer — Business Analytics

The Gold layer contains business-ready analytics tables.

The project focuses on:

### 📊 Loan Portfolio Analysis

Analyze:

- Total loans
- Loan amount
- Loan types
- Branch-level portfolio
- Loan status

### 💳 Repayment Performance

Analyze:

- Paid EMIs
- Late payments
- Partial payments
- Overdue EMIs
- Repayment behavior

### ⚠️ Overdue Risk & Aging

Analyze:

- Overdue loan amounts
- Days Past Due
- Aging buckets
- Branch-level overdue risk
- Loan-type overdue risk

### 📞 Collection Performance

Analyze:

- Collection contacts
- Contact channels
- Collection outcomes
- Agent performance
- Payment/collection effectiveness

---

# 🔄 Lakeflow Spark Declarative Pipeline

The project uses **Lakeflow Spark Declarative Pipelines** to define and manage the data transformation flow.

The pipeline follows:

```text
Source CSV
     ↓
Bronze
     ↓
Silver
     ↓
Gold
```

Dependencies between the different layers are handled by the pipeline framework.

---

# ⚙️ Databricks Workflows

**Databricks Workflows** are used to orchestrate the project execution.

The workflow coordinates the required processing tasks so that the data pipeline can be executed in a defined sequence.

---

# 📊 Dashboard

The project includes dashboard views for:

- Portfolio Overview
- Repayment Performance
- Overdue Risk & Collections

Dashboard screenshots are included in the repository.

### Portfolio Overview

![portfolio overview](portfolio%20overview.png)

### Repayment Performance

![Repayment Performance](Repayment%20Performance.png)

### Overdue Risk & Collections

![Overdue Risk and Collections](Overdue%20Risk%20and%20Collections.png)

---

# 🖼️ Project Architecture

### Architecture

![Architecture](Architecture.png)

### Pipeline

![pipeline](pipeline.png)

### Workflow

![workflow](workflow_.jpeg)

---

# 📁 Repository Structure

```text
loan-portfolio-repayment-risk-analytics/
│
├── Transformations/
│   └── Project transformation files
│
├── customers.csv
├── loans.csv
├── repayments.csv
├── collections.csv
├── collections.csv.xls
│
├── Architecture.png
├── pipeline.png
├── workflow_.png
│
├── Portfolio Overview.png
├── Repayment Performance.png
├── Overdue Risk and Collections.png
│
└── README.md
```

---

# 📈 Key Business Questions

This project helps answer:

1. What is the overall loan portfolio size?
2. Which loan types have the highest loan amount?
3. Which branches have the highest overdue amount?
4. How many EMIs are paid, late, partial, or overdue?
5. Which loans have the highest repayment risk?
6. What is the overdue amount by aging bucket?
7. Which collection channels are most effective?
8. Which collection agents have better payment outcomes?
9. How does repayment performance vary across branches?
10. Which areas require greater collection attention?

---

# 🔍 Data Quality Management

A major part of this project is data-quality validation.

The pipeline identifies issues such as:

- Duplicate records
- Missing identifiers
- Invalid dates
- Invalid loan amounts
- Invalid interest rates
- Invalid EMI amounts
- Invalid repayment statuses
- Inconsistent payment amounts
- Invalid collection information

The project separates valid and rejected records so that data-quality problems do not silently affect business reporting.

---

# 🚀 Project Workflow

```text
1. Collect source CSV files
           ↓
2. Upload data to Databricks
           ↓
3. Bronze ingestion using Auto Loader
           ↓
4. Clean and validate data
           ↓
5. Separate valid/rejected records
           ↓
6. Create Gold analytics tables
           ↓
7. Execute through Databricks Workflows
           ↓
8. Build dashboard
           ↓
9. Analyze loan and repayment risk
```

---

# 📌 Project Outcomes

This project demonstrates practical experience with:

- Building an end-to-end data pipeline
- Working with PySpark
- Implementing Medallion Architecture
- Data cleaning and validation
- Delta Lake
- Lakeflow Spark Declarative Pipelines
- Databricks Workflows
- SQL-based analytics
- Banking/loan risk analytics
- Dashboard development
- Business-oriented data analysis

---

# 👨‍💻 Author

**kale.Divya sree**

Data Analyst / Data Science / Data Engineering Enthusiast

---

## ⭐ Project Highlights

**End-to-End Banking Analytics Pipeline**

**Databricks + PySpark + Delta Lake**

**Bronze → Silver → Gold Medallion Architecture**

**Lakeflow Spark Declarative Pipeline**

**Databricks Workflow Orchestration**

**Loan Repayment & Overdue Risk Analytics**

**Collection Performance Analytics**
