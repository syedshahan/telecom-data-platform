# Telecom Data Platform

## Overview
This project is an end-to-end telecom data platform that simulates real-world subscriber behavior data (recharges, usage, and user activity) and processes it through a modern ELT pipeline.

The system demonstrates how raw telecom data is ingested, transformed, modeled, and orchestrated using industry-standard tools like Snowflake, dbt, and Dagster.

The goal of this project is to replicate a production-grade analytics pipeline with proper layering (raw → staging → marts) and automated scheduling.

## Architecture
        ┌──────────────┐
        │  Raw Data     │
        └──────┬───────┘
               ↓
        ┌──────────────┐
        │  Snowflake    │
        │  (Raw Layer)  │
        └──────┬───────┘
               ↓
        ┌──────────────┐
        │ dbt Staging   │
        │ (Clean Data)  │
        └──────┬───────┘
               ↓
        ┌──────────────┐
        │ dbt Mart      │
        │ (Facts/Stats) │
        └──────┬───────┘
               ↓
        ┌──────────────┐
        │  Dagster      │
        │ Orchestration │
        └──────┬───────┘
               ↓
        ┌──────────────┐
        │ Scheduled Runs│
        └──────────────┘


## Tech Stack
- Data Warehouse: Snowflake
- Transformation: dbt
- Orchestration: Dagster
- Scheduling: Dagster Daemon
- Language: SQL + Python

## Pipeline Flow
1. Raw telecom data is loaded into Snowflake tables
2. dbt staging models clean and standardize data
3. dbt mart models build business-ready datasets:
   - fact_recharge
   - fact_usage
   - user_metrics
4. Dagster orchestrates dbt run + dbt test
5. Dagster schedule triggers pipeline automatically

## dbt Architecture

### Staging Layer
- stg_recharge
- stg_usage
- stg_user

Purpose:
- Clean raw data
- Fix data types
- Remove duplicates
- Standardize timestamps

### Mart Layer
- fact_recharge
- fact_usage
- user_metrics

Purpose:
- Business-ready analytics tables
- Aggregations & metrics
- Join-ready models for BI

## Dagster Orchestration
Dagster is used to:
- Run dbt models (dbt run)
- Validate data (dbt test)
- Schedule pipelines automatically
- Monitor execution logs

Schedule:
- Runs daily via Dagster daemon

## Key Skills Demonstrated
- End-to-end data pipeline design
- Data modeling (staging → marts)
- ELT architecture using Snowflake
- dbt transformations and testing
- Workflow orchestration with Dagster
- Scheduling and automation
- Production-style data engineering setup
