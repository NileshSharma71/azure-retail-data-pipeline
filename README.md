# 🚀 RetailMart — End-to-End Cloud Data Analytics Platform

> **Medallion Architecture pipeline on Azure Databricks that transforms fragmented e-commerce CSV data into centralized, business-ready analytics.**

Built as a final project during my internship at **Celebal Technologies**.

---

## 📌 Problem Statement

RetailMart, a rapidly scaling e-commerce company, had critical data (customers, orders, products, payments) scattered across disconnected CSV systems — leaving business teams blind to revenue trends, customer behavior, and product performance. This project builds a centralized platform to ingest, clean, and transform that data into structured analytical layers using the **Medallion Architecture** (Bronze → Silver → Gold).

---

## 🏗️ Architecture

```
  Raw CSVs (ADLS Gen2)  →  🥉 Bronze (Raw Delta)  →  🥈 Silver (Cleaned)  →  🥇 Gold (Business Tables)
```

| Layer | Purpose |
|---|---|
| **Bronze** | Raw CSV ingestion into Delta format — zero transformation |
| **Silver** | Null removal, deduplication, type casting, anomaly filtering |
| **Gold** | Customer 360, Trending Products, Monthly Revenue, SCD2 Catalogue |

---

## ⚙️ Tech Stack

| Component | Technology |
|---|---|
| Cloud Storage | Azure Data Lake Storage Gen2 (ADLS) |
| Compute | Azure Databricks — Single-node (Standard_D4ds_v4, 16 GB, 4 Cores) |
| Processing | PySpark + Spark SQL |
| Storage Format | Delta Lake (ACID transactions, schema enforcement) |
| Orchestration | Databricks Workflows (sequential DAG) |
| Runtime | Databricks 17.3 LTS, Spark 4.0.0, Photon enabled |

---

## 📊 Datasets

| Dataset | Records | Description |
|---|---|---|
| Customers | ~15,000 | Customer demographics and location |
| Orders | ~50,000 | Order status and timestamps |
| Items | ~86,000 | Line items with pricing and freight |
| Payments | ~57,000 | Payment methods and amounts |
| Products | ~3,000 | Product catalog with categories and dimensions |

---

## 📂 Project Structure

```
azure-retail-data-pipeline/
├── data/                               # Raw CSV source files
├── notebooks/
│   ├── 01-bronze-ingestion.ipynb       # Raw CSV → Bronze Delta
│   ├── 02-silver-transformation.ipynb  # Data cleansing & conformity
│   ├── 03-gold-business-logic.ipynb    # Business aggregates (SQL)
│   └── 04-gold-SCD2.ipynb             # SCD Type 2 product catalogue
├── screenshots/                        # Azure Portal & Databricks screenshots
├── docs/                               # Project report (LaTeX/PDF)
└── README.md
```

---

## 📸 Screenshots

### Azure Databricks Workspace Setup
![Databricks workspace creation — Validation Succeeded](screenshots/Screenshot%20from%202026-07-16%2018-15-17.png)

### Compute Cluster Configuration
![Single-node cluster with Spark 4.0.0 and Photon acceleration](screenshots/Screenshot%20from%202026-07-16%2018-41-38.png)

### Pipeline DAG — All Tasks Succeeded
![Databricks Workflow DAG — 4 tasks, total 1m 57s](screenshots/Screenshot%20from%202026-07-16%2020-07-06.png)

---

## 🛡️ Key Design Decisions

- **Idempotent pipeline** — All layers use `.mode("overwrite")` + Delta transactions, safe to re-run
- **SCD Type 2** — Product catalogue preserves historical states via Delta MERGE
- **Auto-shutdown** — Cluster terminates after 30 min idle to protect Azure student credits
- **Secure networking** — No Public IP (Secure Cluster Connectivity enabled)

---



---

*Built with ☁️ Azure Databricks | 🔺 Delta Lake | 🐍 PySpark*