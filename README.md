# 🧾 Telecom Data Platform (End-to-End Data Engineering Project)

## 🚀 Overview

Built a **modern ELT data pipeline** using:

* **AWS S3** → Data Lake
* **Snowflake** → Data Warehouse
* **dbt** → Transformations & Testing
* **Dagster** → Orchestration & Scheduling

The pipeline processes telecom data (users, recharge, usage) and produces **business KPIs and user segmentation**.

# 🧠 Architecture

```
S3 (Raw Data Lake)
    ↓
Snowflake RAW (ingestion)
    ↓
Snowflake STAGING (cleaning & standardization)
    ↓
Snowflake ANALYTICS (facts, dimensions, KPIs)
    ↓
dbt (modular transformations + tests)
    ↓
Dagster (orchestration + scheduling)
```

# ☁️ Data Lake (AWS S3)

### Structure

```
raw/
  ├── users/
  ├── recharge/
  └── usage/
```

### Why S3?

* Cheap, scalable storage
* Industry standard for raw data
* Decouples ingestion from compute

# 🧱 Snowflake Design (Core of Project)

## Medallion Architecture

| Layer     | Purpose             | Key Idea           |
| --------- | ------------------- | ------------------ |
| RAW       | Store raw data      | No transformations |
| STAGING   | Clean & standardize | Fix data issues    |
| ANALYTICS | Business-ready      | Facts + Dimensions |

# 📥 RAW Layer (Ingestion)

### What happens here:

* Data loaded from S3 using **external stage**
* Stored exactly as received

### Why:

* Traceability
* Easy debugging
* Reprocessing capability

# 🧼 STAGING Layer (Transformation Layer 1)

### What you did:

* Converted timestamps (critical issue)
* Standardized schema
* Prepared clean datasets

### Why staging exists:

* Separate cleaning from business logic
* Make data reliable before analytics
* Avoid repeating transformation

---

# 🧠 ANALYTICS Layer (Business Layer)

This is where **real value is created**.

## Fact Tables (Events)

### fact_recharge

* Each recharge transaction
* Deduplicated
* Time dimensions added

### fact_usage

* Aggregated usage per user per day
* Metrics:

  * total MB used
  * event count

## Dimension Table (Context)

### dim_user

* User attributes:

  * city
  * signup date

# 📊 Business Metrics Layer

## user_metrics

Combines:

* recharge data
* usage data
* user info

### Metrics:

* total recharge
* total usage
* active days
* ARPU (Average Revenue Per User)

## user_segments

### Logic:

```
High Value → high recharge + high usage  
Medium Value → moderate activity  
Low Value → low spend  
Inactive → no activity  
```

# 🔁 dbt Layer (Modern Transformation Layer)


## What dbt does:

| Problem             | dbt Solution        |
| ------------------- | ------------------- |
| messy SQL scripts   | modular models      |
| no structure        | DAG-based execution |
| no testing          | built-in tests      |
| manual dependencies | `ref()` system      |


## dbt Layers

### Staging models

* Cleaned views of staging tables

### Mart models

* Fact tables
* Metrics tables

👉 dbt manages dependencies automatically

---

# ⚙️ Dagster (Orchestration)

* Automated pipeline execution

## Pipeline Flow

```
dbt run → build tables
dbt test → validate data
```

## What Dagster adds:

* Scheduling (daily runs)
* Monitoring
* Retry handling
* UI for pipeline runs

👉 Runs:

* UI
* scheduler
* daemon

# Key Learnings

* Built an end-to-end telecom data pipeline using AWS S3, Snowflake, dbt, and Dagster
* Designed a medallion architecture (RAW, STAGING, ANALYTICS) for scalable data modeling
* Implemented ingestion from S3 to Snowflake using external stages
* Developed fact and dimension tables to support analytics and KPI reporting
* Created dbt models with testing and dependency management
* Orchestrated and scheduled pipelines using Dagster
