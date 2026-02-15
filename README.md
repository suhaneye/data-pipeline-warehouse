# Data Pipeline & Warehouse

A small production-style data pipeline that ingests external data, validates it, models it into a relational warehouse, and makes it queryable for downstream use.

The goal of this project was not analytics — it was to understand how raw external data becomes reliable structured data.

---

## What this system does

The pipeline processes operational data through multiple stages:

external source → raw storage → cleaned staging → modeled warehouse

The system is designed to be:
- reproducible
- inspectable
- debuggable

---

## Architecture

### 1. Ingestion
- Pulls JSON data from an external API
- Stores raw unmodified payloads
- Preserves a source-of-truth copy for reprocessing

### 2. Transformation
- Validates fields and data types
- Handles nested structures
- Normalizes into tabular format

### 3. Warehouse Modeling
- Loads data into PostgreSQL
- Uses a star schema
- Separates fact and dimension tables

### 4. Query Layer
- SQL queries operate on warehouse tables
- Enables repeatable reporting and analysis

---

## Why this project exists

Most real data problems are not machine learning problems — they are data reliability problems.

APIs return inconsistent structures.  
Fields change.  
Records duplicate.  
Types mismatch.

This project explores how to design a pipeline that tolerates those issues while still producing consistent tables.

---

## Data Model

The warehouse separates:
- transactional activity (facts)
- descriptive attributes (dimensions)

This allows:
- faster queries
- simpler joins
- stable analytics interfaces

---

## Running the pipeline

```bash
pip install -r requirements.txt

python scripts/ingestion.py
python scripts/transformation.py
python scripts/modeling.py
```

---

## Project Structure

```
scripts/
    ingestion.py       # external data collection
    transformation.py  # validation & normalization
    modeling.py        # warehouse loading

sql/
    staging_schema.sql
    dw_schema.sql
    queries.sql

data/
    raw/               # original API payloads
    processed/         # cleaned datasets
```

---

## Key considerations explored
- schema design for analytics
- handling semi-structured data
- separating raw vs processed data
- making pipelines repeatable
- avoiding manual data cleaning

---

## Limitations
This is a local pipeline and does not yet include scheduling, monitoring, or distributed execution.  
The focus was correctness and reproducibility of the data model.

---

## Takeaway

Reliable datasets don’t come from queries — they come from well-designed pipelines.
