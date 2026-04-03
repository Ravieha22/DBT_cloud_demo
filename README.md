## Project Overview

This repository contains a dbt project used for transforming and organizing data across multiple layers.

The main purpose of this project is to:

- Transform raw data into clean, usable datasets
- Organize SQL logic in a modular and reusable way
- Apply data quality checks
- Support scalable analytics workflows
- Demonstrate a practical implementation of dbt with Databricks

dbt is widely used in modern data engineering and analytics engineering workflows because it allows teams to manage transformations using SQL with version control, testing, and documentation support.

---

## What is dbt?

**dbt (Data Build Tool)** is a transformation tool that helps data teams model, clean, test, and document data directly inside a data warehouse.

Instead of writing long, hard-to-maintain SQL scripts, dbt lets you build transformation logic in a modular structure using:

- **SQL**
- **Jinja templating**
- **YAML configuration**
- **Built-in testing**
- **Dependency management**

dbt focuses on the **transformation layer** of the data pipeline.

> dbt does **not** handle data ingestion from source systems. 
> It works after the data has already landed in your warehouse/lakehouse.

---

## How dbt Works

dbt typically works in the following flow:

### 1. Define Models
Write SQL files that transform raw data into structured datasets.

### 2. Build Dependency Graph (DAG)
dbt automatically understands which models depend on others.

### 3. Run Transformations
Models are executed in the correct order.

### 4. Test and Document
dbt validates data quality and can generate documentation automatically.

This makes dbt extremely useful for building clean and maintainable transformation pipelines.

---

## Architecture Used in This Project

This project follows the **Medallion Architecture**, which organizes data into three transformation layers:

### Bronze Layer
The **Bronze** layer stores raw or minimally transformed data.

**Purpose:**
- Preserve source-level data
- Keep ingestion logic light
- Serve as the starting point for all transformations

### Silver Layer
The **Silver** layer contains cleaned, filtered, standardized, and transformed data.

**Purpose:**
- Improve data quality
- Apply business cleaning logic
- Standardize formats and fields

### Gold Layer
The **Gold** layer contains business-ready datasets for analytics and reporting.

**Purpose:**
- Prepare final reporting tables
- Build KPI-ready datasets
- Support dashboards and business intelligence

As data moves upward through these layers, quality improves while business value increases.

---

## Project Structure

```bash
.
├── macros/       # Reusable SQL/Jinja logic
├── models/       # Core transformation models
├── seeds/        # Static CSV seed files
├── snapshots/      # Historical tracking of changing data
├── tests/        # Data quality tests
│
├── dbt_project.yml   # Main dbt project configuration
├── packages.yml     # dbt package dependencies
└── package-lock.yml   # Locked dependency versions
```

---

## Tech Stack

This project uses:

- **dbt**
- **Databricks**
- **Delta Lake**
- **SQL**
- **Jinja**
- **YAML**

---

# Setup & Usage Guide

This section explains how to use the project step by step.

## Clone the Repository

```bash
git clone https://git.10pearls.com/innovation-hub/dbt-databuildtool.git
cd dbt-databuildtool
```

### Repository Browser Link

If you want to view the repository in browser:

```text
https://git.10pearls.com/innovation-hub/dbt-databuildtool/-/tree/main
```

## Install dbt

Since this project connects to **Databricks**, install the Databricks adapter:

```bash
pip install dbt-databricks
```

Verify installation:

```bash
dbt --version
```

## Create `profiles.yml` (Important)

To connect dbt with your data warehouse, you **must create a `profiles.yml` file**.

This file is **not stored inside the project repository**. 
Instead, it should be created in your local dbt configuration folder.

### Default dbt profile location

#### On Windows:
```bash
C:\Users\<your-username>\.dbt\profiles.yml
```

#### On Mac/Linux:
```bash
~/.dbt/profiles.yml
```

## Add the Following Databricks Profile Configuration

Create a file named **`profiles.yml`** and paste the following configuration:

```yaml
IH_DBT:
 outputs:
  dev:
   catalog: workspace
   host:
   http_path:
   schema: dbtcloud
   threads: 1
   token:
   type: databricks
 target: dev
```

## Fill in Your Databricks Credentials

You need to replace the blank values with your actual Databricks connection details:

- `host` → Your Databricks workspace URL
- `http_path` → Your SQL warehouse / cluster HTTP path
- `token` → Your Databricks personal access token

Example (illustrative only):

```yaml
IH_DBT:
 outputs:
  dev:
   catalog: workspace
   host: your-databricks-host
   http_path: your-http-path
   schema: dbtcloud
   threads: 1
   token: your-access-token
   type: databricks
 target: dev
```

> **Do not upload your real `profiles.yml` file to GitHub**, because it contains sensitive credentials.

## Make Sure Your `dbt_project.yml` Uses the Same Profile Name

Inside your `dbt_project.yml`, the `profile:` value must match the profile name in `profiles.yml`.

For this project, it should be:

```yaml
profile: 'IH_DBT'
```

---

# How to Run the Project

## Install dbt dependencies

```bash
dbt deps
```

## Check dbt connection

```bash
dbt debug
```

## Load seed files

```bash
dbt seed
```

## Run all models

```bash
dbt run
```

## Run tests

```bash
dbt test
```

## Run snapshots

```bash
dbt snapshot
```

## Generate dbt documentation

```bash
dbt docs generate
dbt docs serve
```

---

# Data Testing in This Project

dbt supports automated testing to improve data reliability.

Common tests include:

- **not_null** → Ensures important fields are not empty
- **unique** → Ensures key fields do not contain duplicates
- **relationships** → Checks referential integrity between models
- **Custom SQL tests** → Used for business-specific validation rules

Testing is one of the strongest features of dbt because it helps catch issues early in the transformation pipeline.

---

# Macros & Reusability

The `macros/` folder is used to store reusable Jinja logic.

Macros help you:

- Avoid repeating SQL logic
- Keep transformations consistent
- Simplify maintenance
- Standardize common calculations

This is useful when the same transformation logic is needed across multiple models.

---

# Why This Project is Useful

This project is a strong example of how modern data teams can:

- Structure transformation pipelines cleanly
- Improve trust in data
- Scale analytics workflows
- Keep SQL logic maintainable
- Support reporting and BI use cases

It is also useful as a **learning project**, **portfolio project**, or **starter architecture** for analytics engineering workflows.

---

# Common VS Code Issue

If you see this error:

> **dbt configuration is invalid: dbt not found**

It usually means:

- dbt is not installed
- VS Code is using the wrong Python interpreter
- the dbt extension cannot detect your installed environment

### Fix:

1. Install dbt:
```bash
pip install dbt-databricks
```

2. Check installation:
```bash
dbt --version
```

3. In VS Code:
- Press `Ctrl + Shift + P`
- Search: **Python: Select Interpreter**
- Choose the environment where dbt is installed

4. Restart VS Code

---

# Future Improvements

Possible next enhancements for this project:

- Add **incremental models**
- Add **source freshness checks**
- Expand **test coverage**
- Add **CI/CD automation**
- Add **model documentation**
- Integrate orchestration tools like **Airflow**

---

# Author

**Ravieha Haleem**

---

# License

This project is for **learning, development, and demonstration purposes**.

You may add an **MIT License** if you want to make it open source.

---

# Support

If this project helped you, consider giving it a on GitHub.
