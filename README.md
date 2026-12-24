# Transportation-Project
Transportation_Project

# Transportation Data Engineering Project

## Project Overview

This project demonstrates the development of an end-to-end data engineering pipeline using **Databricks, PySpark, SQL, and AWS S3**.

The pipeline processes transportation and ride-hailing data through a Medallion Architecture (Bronze, Silver, and Gold), transforming raw datasets into structured and analytics-ready data.

The project focuses on data ingestion, transformation, data quality validation, incremental data processing, and analytical data modelling.

<img width="14204" height="4628" alt="architecture" src="https://github.com/user-attachments/assets/2d588b79-d1d0-4d4d-9720-8fe348f07d14" />


## Technologies Used

- **Cloud Storage:** AWS S3
- **Data Platform:** Databricks
- **Programming:** Python, PySpark, SQL
- **Data Processing:** Databricks Lakeflow Declarative Pipelines
- **Streaming Ingestion:** Databricks Auto Loader
- **Storage Format:** Delta Lake
- **Data Architecture:** Medallion Architecture
- **Data Integration:** Change Data Capture (CDC), SCD Type 1

## Project Architecture

The project follows the Medallion Architecture, organizing data into three processing layers:

### 1. Bronze Layer – Raw Data Ingestion

The Bronze layer ingests raw CSV datasets from AWS S3 into Delta tables in Databricks.

**Datasets:**
- City
- Trips

**Implementation:**
- Used PySpark to ingest CSV datasets from AWS S3.
- Implemented batch ingestion for city data using Spark DataFrames.
- Implemented streaming ingestion for trips data using Databricks Auto Loader.
- Configured schema inference and schema evolution in Auto Loader.
- Captured source file paths and ingestion timestamps for data traceability.
- Enabled Delta Lake Change Data Feed and optimized write properties.

### 2. Silver Layer – Data Transformation and Quality

The Silver layer processes Bronze datasets and prepares standardized, structured data for analytical consumption.

**Datasets:**
- City
- Trips
- Calendar

**Implementation:**
- Applied PySpark transformations to select, rename, and standardize columns.
- Converted business dates into appropriate date formats.
- Implemented data quality expectations to validate business dates, driver ratings, and passenger ratings.
- Developed a Calendar dimension with date attributes, including year, month, quarter, weekdays, weekends, and Indian national holidays.
- Implemented Change Data Capture (CDC) using Databricks Auto CDC with Slowly Changing Dimension (SCD) Type 1 to manage trip record updates.
- Added processing timestamps to support data lineage and traceability.

### 3. Gold Layer – Analytical Data Modelling

The Gold layer combines the processed Silver datasets into an analytics-ready fact view.

**Dataset:**
- Fact Trips

**Implementation:**
- Developed a SQL-based fact view by joining Trips, City, and Calendar datasets.
- Integrated city information and calendar attributes with individual trip records.
- Created a structured analytical dataset containing trip details, passenger categories, distance travelled, fare amounts, and driver and passenger ratings.
- Included time-based attributes and national holiday indicators to support business reporting and analytical queries.

## Data Pipeline Flow

1. Raw CSV datasets are stored in AWS S3.
2. Databricks ingests the datasets into the Bronze layer.
3. PySpark transformations and data quality validations process the data in the Silver layer.
4. CDC with SCD Type 1 manages updates to trip records.
5. SQL transformations integrate the Silver datasets into the Gold analytical fact view.

## Repository Structure

```text
Transportation/
│
├── 1. data/
│   ├── city/
│   └── trips/
│       ├── Full Load/
│       └── Incremental Load/
│
├── 2. codes/
│   ├── bronze/
│   │   ├── city.py
│   │   └── trips.py
│   │
│   ├── silver/
│   │   ├── city.py
│   │   ├── trips.py
│   │   └── calendar.py
│   │
│   ├── gold/
│   │   ├── trips_gold.sql
│   │   └── city-specific SQL queries
│   │
│   └── project_setup.ipynb
│
└── 3. other_files/
    └── architecture.png
```

## Key Data Engineering Concepts Demonstrated

- Medallion Architecture (Bronze, Silver, Gold)
- Batch and streaming data ingestion
- Incremental data processing
- Databricks Auto Loader
- PySpark data transformations
- Delta Lake tables
- Change Data Capture (CDC)
- Slowly Changing Dimensions (SCD Type 1)
- Data quality expectations
- SQL-based data modelling
- Fact and dimension integration
- Data lineage and ingestion metadata

## Project Objective

The objective of this project is to demonstrate practical Data Engineering skills by building a structured data pipeline that ingests, processes, validates, and integrates transportation datasets using modern cloud-based data engineering technologies.


