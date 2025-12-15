# project
# MedAdvantage RAF Engine

## 📌 Project Overview

This project is a **mini end-to-end risk adjustment analytics pipeline** modeled after Medicare Advantage RAF (Risk Adjustment Factor) calculations. It demonstrates how raw healthcare claims data can be transformed into **member-level risk scores** using modern analytics engineering best practices.

The project uses **PostgreSQL + dbt** and synthetic data to simulate a real-world healthcare analytics workflow.

---

## 🧱 Architecture Overview

**Raw Data → Staging → Core → Marts → Analytics Output**

```
CSV Files
   ↓
PostgreSQL (raw)
   ↓
dbt staging models
   ↓
dbt core models
   ↓
dbt marts
   ↓
Member Risk Scores
```

---

## 📂 Data Sources (Synthetic)

| Table           | Description                        |
| --------------- | ---------------------------------- |
| members         | Member demographic/enrollment data |
| medical_claims  | Diagnosis-based claims (ICD codes) |
| pharmacy_claims | Prescription claims (NDC codes)    |
| icd_to_hcc      | ICD → HCC mapping with weights     |
| ndc_to_rxhcc    | NDC → RXHCC mapping with weights   |

Mapping tables are loaded as **dbt seeds**.

---

## 🧪 dbt Model Layers

### 1️⃣ Staging Models (`models/staging`)

Purpose: clean and standardize raw data.

Examples:

* `stg_members`
* `stg_medical_claims`
* `stg_pharmacy_claims`

Responsibilities:

* Type casting
* Renaming columns
* Minimal transformations

---

### 2️⃣ Core Models (`models/core`)

Purpose: business-aligned cleaned views.

Examples:

* `core_members`
* `core_medical_claims`
* `core_pharmacy_claims`

Responsibilities:

* Enforce grain
* Prepare data for analytics

---

### 3️⃣ Mart Models (`models/marts`)

Purpose: analytics-ready tables.

#### `member_hccs`

* Joins medical claims to `icd_to_hcc`
* Produces one row per **member + HCC + year**

Columns:

* member_id
* service_year
* hcc_code
* hcc_weight

#### `member_risk_scores`

* Aggregates medical HCCs
* Aggregates pharmacy RXHCCs
* Produces final RAF-style score

Columns:

* member_id
* service_year
* hcc_weight
* rxhcc_weight
* total_risk_score

---

## ⚙️ How to Run the Project

```bash
# Load mapping tables
dbt seed

# Build staging + core + marts
dbt run

# Or step-by-step
dbt run --select staging
dbt run --select core
dbt run --select marts

# Run tests
dbt test
```

---

## ✅ Data Quality Tests

Implemented using dbt tests:

* `not_null` on primary keys
* `accepted_values` on service_year
* `relationships` between facts and dimensions

---

## 🧠 Key Skills Demonstrated

* Analytics engineering (dbt)
* Dimensional modeling
* Healthcare risk adjustment logic
* Debugging schema & type mismatches
* Building end-to-end data pipelines

---

## 🚀 Possible Extensions

* Add demographic RAF factors
* Add interaction terms
* Materialize marts incrementally
* Expose to Power BI / Tableau

---

## 👤 Author

Built by **icefloqx** as a portfolio-grade analytics engineering project.
