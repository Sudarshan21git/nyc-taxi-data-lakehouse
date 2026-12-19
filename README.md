# 🚕 NYC Taxi Lakehouse | Azure Databricks, PySpark & Delta Lake

An end-to-end Data Engineering project that builds an analytics-ready NYC Taxi Lakehouse using Azure Databricks, PySpark, Delta Lake, and Azure Data Lake Storage Gen2.

The project processes millions of NYC taxi trip records through a Medallion Architecture (Bronze, Silver, and Gold) and orchestrates the ETL workflow using Databricks Lakeflow Jobs.

## 📌 Project Overview

The objective of this project is to design and implement a scalable data pipeline that ingests raw NYC taxi datasets, transforms and standardizes the data, and builds a dimensional model for analytical workloads.

**Key highlights:**
- Processed approximately 23.9 million taxi trip records.
- Implemented a three-layer Medallion Architecture.
- Built a Star Schema with fact and dimension tables.
- Developed a 14-task ETL workflow using Databricks Lakeflow Jobs.
- Successfully executed the complete workflow in **16 minutes and 48 seconds**.

## 🏗️ Architecture

The project follows the Medallion Architecture:

### 1. Bronze Layer – Raw Data Ingestion

Ingested raw datasets into Delta tables while preserving source information.

Datasets:
- Yellow Taxi Trips
- Green Taxi Trips
- High-Volume For-Hire Vehicle (HVFHV) Trips
- NYC Taxi Zone Lookup

### 2. Silver Layer – Data Transformation

Performed data cleaning and standardization to prepare reliable datasets for downstream processing.

Key activities:
- Data type standardization
- Column name standardization
- Data quality checks
- Handling missing and invalid values
- Transformation of raw datasets into structured Delta tables

### 3. Gold Layer – Dimensional Modelling

Designed an analytics-ready Star Schema.

**Dimension Tables**

| Table | Description |
|---|---|
| dim_date | Calendar attributes for pickup and drop-off analysis |
| dim_location | NYC taxi zones and location details |
| dim_taxi_type | Yellow, Green and HVFHV service types |
| dim_payment_type | Taxi payment categories |
| dim_rate_code | Taxi rate code descriptions |

**Fact Table**

| Table | Description |
|---|---|
| fact_taxi_trips | Central fact table containing trip details, measures and dimension keys |

The fact table connects to the dimensions using surrogate keys, supporting analytical queries across taxi services, dates, locations, payment types and rate codes.

## ⚙️ Technology Stack

| Technology | Purpose |
|---|---|
| Azure Databricks | Data engineering and processing |
| PySpark | Distributed data transformation |
| Delta Lake | Reliable data storage |
| Azure Data Lake Storage Gen2 | Cloud data storage |
| Unity Catalog | Data governance and organization |
| Lakeflow Jobs | ETL workflow orchestration |
| Python | Data processing logic |

## 🔄 Workflow Orchestration

Created a 14-task workflow using Databricks Lakeflow Jobs.

The workflow manages:
- Yellow Taxi ingestion and transformation
- Green Taxi ingestion and transformation
- HVFHV ingestion and transformation
- Taxi Zone ingestion and transformation
- Gold dimension table creation
- Gold fact table creation

Task dependencies ensure that downstream transformations execute after their required upstream tasks complete.

**Execution result:**

- Total tasks: 14
- Pipeline execution time: 16 minutes and 48 seconds
- Workflow status: Successfully completed

## 📊 Project Results

- Processed approximately 23.9 million trip records.
- Integrated multiple taxi service datasets into a centralized fact table.
- Created reusable dimension tables.
- Implemented automated task dependencies.
- Built an analytics-ready Star Schema.

## 🚧 Future Improvements

The following enhancements are planned but not yet implemented:

- Incremental Data Processing using Delta Lake.
- Data Analytics and reporting.
- Further optimization of pipeline performance.
- Additional data quality and monitoring capabilities.

**Note:** Development of the remaining enhancements was paused after the Azure subscription credits expired. The core ETL pipeline and workflow orchestration were successfully implemented and tested.

## 📁 Repository Structure

```text
NYC-Taxi-Lakehouse/
│
├── notebooks/
│   ├── bronze/
│   │   ├── 01_ingestion_yellow_trips
│   │   ├── 02_ingestion_green_trips
│   │   ├── 03_ingestion_fhvhv_trips
│   │   └── 04_ingestion_taxi_zone
│   │
│   ├── silver/
│   │   ├── 01_transform_yellow_trips
│   │   ├── 02_transform_green_trips
│   │   ├── 03_transform_fhvhv_trips
│   │   └── 04_transform_taxi_zone
│   │
│   └── gold/
│       ├── 01_build_date_dimension
│       ├── 02_build_location_dimension
│       ├── 03_build_taxi_type_dimension
│       ├── 04_build_payment_type_dimension
│       ├── 05_build_rate_code_dimension
│       └── 06_build_taxi_trip_fact
│
├── screenshots/
│   └── workflow_execution.png
│
└── README.md
```

*Adjust the folder structure to match the actual files in your repository.*

## 📚 Data Source

NYC Taxi & Limousine Commission (TLC) Trip Record Data:

https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

The datasets contain trip-level information, including pickup and drop-off timestamps, locations, passenger counts, trip distances and fare information.

## 🎯 Key Learnings

Through this project, I gained practical experience in:

- Designing end-to-end ETL pipelines.
- Working with large datasets using PySpark.
- Implementing Medallion Architecture.
- Building Star Schema dimensional models.
- Managing Delta tables using Unity Catalog.
- Orchestrating dependent tasks using Databricks Lakeflow Jobs.
- Validating data quality and pipeline execution.

---

**Project Status:** Core ETL Pipeline Completed

**Built with:** Azure Databricks | PySpark | Delta Lake | Azure Data Lake Storage Gen2

**Author:** Sudarshan Sharma
