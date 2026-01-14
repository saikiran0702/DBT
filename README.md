# DBT Learning Repository – Parking Violations (Medallion Architecture)

This repository contains my hands-on work using **dbt Core** to design and implement a **medallion architecture (Bronze, Silver, Gold)** for a **Parking Violations dataset**. The project focuses on applying analytics engineering best practices to transform raw data into clean, analytics-ready models.

---

## 📌 Project Overview

The goal of this project is to:

* Build a dbt Core project from scratch
* Apply **medallion architecture** principles using dbt models
* Transform raw parking violations data into curated analytical tables
* Practice real-world dbt workflows, testing, and documentation

This is a **learning-focused project**, designed to mirror production-style dbt implementations.

---

## 🏗️ Architecture – Medallion Pattern

The project follows a standard medallion architecture:

### 🥉 Bronze Layer (Raw)

* Ingests raw parking violations data
* Minimal transformations
* Preserves source structure and data fidelity

### 🥈 Silver Layer (Cleaned & Standardized)

* Data cleansing and standardization
* Type casting and normalization
* Deduplication and basic business logic

### 🥇 Gold Layer (Analytics / Business Models)

* Aggregated and analytics-ready tables
* Business-friendly naming and metrics
* Designed for BI, reporting, and downstream analytics

---

## 📂 Repository Structure

```
DBT/
│
├── models/
│   ├── bronze/         # Raw source models
│   ├── silver/         # Cleaned and standardized models
│   ├── gold/           # Analytics and reporting models
│
├── tests/              # dbt tests
├── macros/             # Custom dbt macros
├── seeds/              # Seed data (if applicable)
├── snapshots/          # Snapshots (if used)
├── analyses/           # Ad-hoc analyses
├── dbt_project.yml     # dbt project configuration
├── packages.yml       # dbt packages
├── README.md           # Project documentation
```

> Note: Local-only folders such as `.venv`, `.vscode`, or `.devcontainer` are intentionally excluded from version control.

---

## 🛠️ Tools & Technologies

* **dbt Core (v1.6.1)**
* **dbt-duckdb (v1.6.0)**
* **DuckDB (v0.9.0)**
* **SQL**
* **Python** (local setup and automation)
* **Git & GitHub** for version control
* **PyCharm** for development

---

## 🚀 Project Setup (Local)

### Python Environment

This project uses the following versions:

* `dbt-core==1.6.1`
* `dbt-duckdb==1.6.0`
* `duckdb==0.9.0`

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate

pip install dbt-core==1.6.1
pip install dbt-duckdb==1.6.0
pip install duckdb==0.9.0
```

Validate dbt installation:

```bashbash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies (if required):

```bash
pip install -r requirements.txt
```

Initialize and validate dbt:

```bash
dbt debug
dbt run
dbt test
```

---

## 📊 Dataset

* **Parking Violations Data**
* Used for learning data modeling, transformations, and analytics design
* Structured to simulate real-world data engineering scenarios

---

## 📖 Learning Focus Areas

* dbt Core project setup and configuration
* Medallion architecture implementation
* Source definitions and testing
* Incremental models
* Data quality and validation
* Documentation and lineage

---

## 🔖 Notes

* This repository is for **personal learning and practice**
* Not intended for production use
* Structure and models will evolve as learning progresses

---

## 👤 Author

**Sai Kiran Bommena**
Data Engineer | Analytics Engineering Learner

---

## 📄 Disclaimer

This project is built for educational purposes only. Any external references or datasets are used solely for learning and practice.
