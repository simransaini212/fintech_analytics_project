# 🚀 Fintech User Onboarding Funnel & Conversion Latency Lakehouse Pipeline

An end-to-end cloud Data Engineering pipeline built on **Databricks**, **Apache Spark (PySpark)**, and **Delta Lake** analyzing onboarding drop-offs, identity verification (KYC), and first-deposit latency across 1,000 users over a 218-day transactional dataset.

---

## 📌 Business Problem & Motivation
In digital retail fintech products, customer acquisition cost (CAC) is high, while revenue realization is delayed because users stall before depositing capital.

This Lakehouse pipeline solves two primary business objectives:
1. **Quantify Conversion Latency:** Measure exact funnel drop-offs and elapsed time between user registration, KYC submission, KYC approval, and first capital deposit.
2. **Capital Segmentation (Whale Analysis):** Segment depositors into revenue tiers (`NTILE(4)`) to uncover capital concentration and enable targeted CRM retention workflows.

---

## 🏗️ Lakehouse Architecture & Medallion Pipeline
The project implements a 3-layer **Medallion Architecture** on **Databricks** backed by **Unity Catalog** (`workspace.fintech_db`) and **Delta Lake** ACID storage:

- **Landing Zone (Unity Catalog Managed Volume):** Raw CSV event streams (`events_raw.csv`) stored in `/Volumes/workspace/fintech_db/raw_files/` tracking onboarding milestones (`Signup`, `KYC_Submitted`, `KYC_Approved`, `First_Deposit`).
- **Bronze Layer (`bronze_events`):** PySpark ingestion notebook (`01_Bronze_Ingestion`) loads raw, untouched records into a Delta table with schema enforcement and ingestion audit timestamps (`_ingested_at`).
- **Silver Layer (`silver_events`):** PySpark transformation notebook (`02_Silver_Cleaning`) handles null values, removes duplicate events, casts data types, standardizes timestamps, and executes idempotent **Delta `MERGE` (Upsert)** operations.
- **Gold Layer (`gold_user_segments` & `gold_funnel_kpis`):** Spark SQL & PySpark analytics notebook (`03_Gold_Analytics`) materializes business-ready aggregate tables using Window Functions (`NTILE(4)`, `SUM() OVER()`, `DATEDIFF`) for BI consumption.

---

## 📊 Key Analytical Findings & Metrics

| Metric | Measured Value | Business Interpretation |
| :--- | :--- | :--- |
| **Total Onboarded Users** | 1,000 | Complete cohort tracked over 218 days |
| **Converted Depositors** | 422 (42.2%) | Users who completed bank setup & funded account |
| **Fastest Conversion** | 32.0 Hours (~1.3 Days) | High-intent power users |
| **Average Conversion Latency** | **132.0 Hours (~5.5 Days)** | Major friction window post-KYC verification |
| **Slowest Conversion** | 238.0 Hours (~10 Days) | Users needing multiple days of consideration |

### 🔍 Funnel Drop-off Cohorts
- **Never Deposited (Churned):** 578 users (57.8%) abandoned the platform after registration.
- **Deposited After 5 Days (Slow):** 235 users (55.7% of converted base) converted late, making **Day 2 to Day 5** the prime friction window for automated retention nudges.
- **Converted Within 5 Days (Fast):** 187 users (44.3% of converted base).

### 💰 Deposit Value Segmentation (`NTILE(4)`)
- **Total First-Deposit Revenue:** ₹55,16,318.81
- **Top 50% Users (Quartiles 1 & 2):** Contributed **73.3%** of total capital (~₹40.46 Lakhs).
- **Quartile 1 (Whales):** Average deposit of ₹21,860.88 (42.0% share).
- **Quartile 4 (Micro-Depositors):** Average deposit of ₹3,741.47 (7.1% share) despite taking 25% of operational volume.

---

## 🛠️ Tech Stack
- **Lakehouse Platform:** Databricks (Serverless Compute, Unity Catalog Schemas & Volumes)
- **Distributed Processing:** Apache Spark, PySpark (`DataFrame API`, `pyspark.sql.functions`, `Window`)
- **Storage & Table Format:** Delta Lake (ACID Transactions, Schema Enforcement, Time Travel, `MERGE INTO` Upserts)
- **Analytical SQL:** Spark SQL (`%sql` CTEs, Conditional Aggregations, Window Functions: `NTILE`, `SUM() OVER()`, `DATEDIFF`)
- **Orchestration & Version Control:** Databricks Workflows / Jobs, GitHub
- **Business Intelligence:** Microsoft Power BI (Executive KPIs, Quartile Distribution, Cohort Slicers)

---

## 📂 Repository Contents
- `01_Bronze_Ingestion.ipynb` (or `.py`): PySpark notebook for raw CSV ingestion from Unity Catalog Volume into `bronze_events` Delta table.
- `02_Silver_Cleaning.ipynb` (or `.py`): PySpark data cleansing, type casting, deduplication, and Delta `MERGE` pipeline producing `silver_events`.
- `03_Gold_Analytics.ipynb` (or `.sql`): Spark SQL & PySpark notebook computing funnel latency metrics and `NTILE(4)` customer segments (`gold_user_segments`).
- `events_raw.csv`: Sample onboarding event stream dataset.
