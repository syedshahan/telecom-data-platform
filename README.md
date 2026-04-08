# Telecom Data Platform

## Overview
This project is a cloud-native telecom data platform built using AWS. It demonstrates end-to-end data engineering skills including data ingestion, transformation, storage, orchestration, and analytics.

## Architecture
- Raw data stored in S3 (Parquet, partitioned by date)
- AWS Glue for ETL and cleaning
- Amazon Redshift as the data warehouse
- dbt for transformations (star schema, fact & dimension tables)
- Apache Airflow for orchestration
- BI tools (Metabase / PowerBI) for reporting
