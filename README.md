# DBT Learning Repository

This repository contains my hands-on learning, practice work, and examples related to **dbt (data build tool)** and modern data engineering concepts. The goal of this repo is to build a strong understanding of dbt project structure, modeling best practices, and analytics engineering workflows.

---

## 📌 Purpose of This Repository

* Practice dbt fundamentals and advanced concepts
* Understand real-world dbt project structure
* Build and test models locally using dbt
* Experiment with analytics engineering patterns
* Maintain a clean, version-controlled learning repo

This repository is primarily for **learning and personal development**.

---

## 📂 Repository Structure

```
DBT/
│
├── models/            # dbt models (staging, intermediate, marts)
├── tests/             # dbt tests
├── macros/            # Custom dbt macros
├── seeds/             # Seed data files
├── snapshots/         # dbt snapshots
├── analyses/          # Ad-hoc analyses
├── dbt_project.yml    # dbt project configuration
├── packages.yml      # dbt packages
├── README.md          # Project documentation
```

> Note: Some folders such as `.venv`, `.vscode`, or `.devcontainer` are intentionally excluded or created locally as needed.

---

## 🛠️ Tools & Technologies

* **dbt (data build tool)**
* **SQL**
* **Python** (for setup, automation, and validation)
* **Git & GitHub** for version control
* **MacOS / PyCharm** for local development

---

## 🚀 How This Repo Was Created

* Cloned a public dbt learning repository for reference
* Copied relevant files and folder structure into this repo
* Customized and organized content for personal learning
* Pushed changes to a separate branch for clean version control

All content is used for **educational purposes only**.

---

## ⚙️ Local Setup (Optional)

Create and activate a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies (if applicable):

```bash
pip install -r requirements.txt
```

Initialize dbt:

```bash
dbt debug
dbt run
dbt test
```

---

## 📖 Learning Focus Areas

* dbt project structure and best practices
* Source freshness and testing
* Incremental models
* Snapshots and slowly changing dimensions
* Macros and reusable logic
* Documentation and lineage

---

## 🔖 Notes

* This is a **learning repository**, not a production project
* Commit history reflects learning progress
* Folder structure may evolve over time

---

## 👤 Author

**Sai Kiran Bommena**
Data Engineer | Analytics Engineering Learner

---

## 📄 Disclaimer

This repository is for personal learning and practice. Any referenced external material is used solely for educational purposes.
