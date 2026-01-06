# NYC Yellow Taxi Trip Analysis with Spark SQL
📘 **For the full project description in Chinese, please click here:**  
👉 [中文 README（README_CN.md）](./README_CN.md)

## Overview
This project demonstrates how to analyze large-scale NYC Yellow Taxi trip data using **Spark SQL** on Parquet files.
The analysis scales familiar SQL analytics to **multi-million-row** datasets in a local Spark environment.

## Dataset
- Source: NYC Yellow Taxi Trip Records
- Time Period: January – March 2025
- Format: Parquet
- Volume: ~10+ million trip records
- Granularity: Trip-level data

## Data Source
Due to file size limitations, the raw Parquet data files are not included in this repository.

The NYC Yellow Taxi trip records can be downloaded from the official NYC Taxi & Limousine Commission website:

https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page

**Data used in this project:**
- yellow_tripdata_2025-01.parquet  
- yellow_tripdata_2025-02.parquet  
- yellow_tripdata_2025-03.parquet  

## Tech Stack
- Apache Spark 3.5.0
- PySpark / Spark SQL
- Python
- Parquet

## Analysis Highlights
- Daily and monthly trip & revenue aggregation
- Hourly demand distribution
- Revenue analysis by pickup location
- Window function ranking for daily top locations

## Workflow
```text
Parquet files (monthly)
→ Spark DataFrame
→ Temporary View
→ Spark SQL analytics
→ Aggregated metrics & insights
