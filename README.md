# Airbnb ELT Pipeline using AWS S3, Snowflake & dbt

## Overview

This project builds an end-to-end **ELT (Extract, Load, Transform) pipeline** for Airbnb data. Raw CSV files for **listings, hosts and bookings** are stored in **AWS S3**, loaded into **Snowflake** through an external stage, and then transformed with **dbt** using the **Medallion Architecture (Bronze → Silver → Gold)**.

The final Gold layer contains a denormalized **One Big Table (OBT)**, **SCD Type 2 dimension tables** built with dbt snapshots, and a **fact table** that is ready for analytics and reporting.

## Architecture Diagram

![Architecture Diagram](architecture_diagram.png)

## Features

- **Cloud data lake to warehouse:** raw CSV files are stored in AWS S3 and loaded into Snowflake staging tables with an external stage and `COPY INTO`.
- **Medallion Architecture:** separate `BRONZE`, `SILVER` and `GOLD` schemas, configured in `dbt_project.yml`. A custom `generate_schema_name` macro makes dbt use these exact schema names.
- **Incremental loading:**
  - Bronze models load only new records, based on `created_at`.
  - Silver models merge (upsert) on their primary keys: `booking_id`, `host_id` and `listing_id`.
- **Business logic in the Silver layer:**
  - `total_booking_amount` = nights booked × booking amount + cleaning fee + service fee.
  - Host `response_rate_quality` buckets: *very good*, *good*, *fair* and *poor*.
  - Listing `price_per_night_tag`: *low*, *medium* and *high*.
  - Host names are cleaned by replacing spaces with underscores.
- **Metadata-driven Gold models:** the OBT and fact tables are generated with **Jinja loops** over a list of table, column and join configurations, instead of hand-written joins.
- **SCD Type 2 dimensions:** dbt **snapshots** (timestamp strategy) keep the full change history of listings, hosts and bookings. Current rows have `dbt_valid_to = 9999-12-31`.
- **Ephemeral models:** lightweight CTE models feed the snapshots without creating extra tables.
- **Reusable macros:** `multiply`, `tag` and `generate_schema_name`.
- **Data quality test:** a singular dbt test flags low-value bookings (`booking_amount < 300`) with a warning.

## Tech Stack

- **Cloud storage:** AWS S3
- **Data warehouse:** Snowflake
- **Transformation:** dbt Core with the `dbt-snowflake` adapter
- **Languages:** SQL, Jinja, Python 3.12
- **Package manager:** uv
- **Version control:** Git & GitHub

## Dataset

| File | Rows | Columns |
|---|---|---|
| `listings.csv` | 500 | listing_id, host_id, property_type, room_type, city, country, accommodates, bedrooms, bathrooms, price_per_night, created_at |
| `hosts.csv` | 200 | host_id, host_name, host_since, is_superhost, response_rate, created_at |
| `bookings.csv` | 5,000 | booking_id, listing_id, booking_date, nights_booked, booking_amount, cleaning_fee, service_fee, booking_status, created_at |

## Project Structure

```
Airbnb_ELT_Pipeline_using_AWS_S3_Snowflake_dbt/
├── listings.csv / hosts.csv / bookings.csv   # raw source data (uploaded to S3)
├── pyproject.toml / uv.lock                  # Python dependencies (dbt-snowflake)
└── aws_dbt_snowflake_project/                # dbt project
    ├── dbt_project.yml                       # layer configs (schemas, materializations)
    ├── models/
    │   ├── sources/sources.yml               # AIRBNB.STAGING source tables
    │   ├── bronze/                           # incremental raw loads
    │   ├── silver/                           # cleaned + business logic
    │   └── gold/
    │       ├── obt.sql                       # One Big Table
    │       ├── fact.sql                      # fact table
    │       └── ephemeral/                    # CTEs that feed the snapshots
    ├── snapshots/                            # SCD Type 2 dimensions
    ├── macros/                               # reusable Jinja macros
    ├── tests/                                # data quality tests
    └── analyses/                             # Jinja practice queries
```

## Setup

### Prerequisites

- A Snowflake account
- An AWS account with an S3 bucket
- Python 3.12+ and [uv](https://docs.astral.sh/uv/) (or pip)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/monik-de/Airbnb_ELT_pipeline_using_AWS_S3_snowflake_-_dbt.git
cd Airbnb_ELT_pipeline_using_AWS_S3_snowflake_-_dbt
```

### 2. Install dependencies

```bash
uv sync
```

Or, with pip:

```bash
pip install dbt-snowflake
```

### 3. Upload the data to S3

Upload `listings.csv`, `hosts.csv` and `bookings.csv` to your S3 bucket.

### 4. Create the staging layer in Snowflake

Run this in a Snowflake worksheet, replacing the `<placeholders>` with your own values:

```sql
-- Database and staging schema
CREATE DATABASE IF NOT EXISTS AIRBNB;
CREATE SCHEMA IF NOT EXISTS AIRBNB.STAGING;

-- CSV file format
CREATE OR REPLACE FILE FORMAT AIRBNB.STAGING.CSV_FORMAT
  TYPE = 'CSV'
  SKIP_HEADER = 1
  FIELD_OPTIONALLY_ENCLOSED_BY = '"';

-- External stage pointing to the S3 bucket
CREATE OR REPLACE STAGE AIRBNB.STAGING.S3_STAGE
  URL = 's3://<your-bucket-name>/'
  CREDENTIALS = (AWS_KEY_ID = '<your-aws-access-key-id>' AWS_SECRET_KEY = '<your-aws-secret-key>')
  FILE_FORMAT = AIRBNB.STAGING.CSV_FORMAT;

-- Staging tables
CREATE OR REPLACE TABLE AIRBNB.STAGING.LISTINGS (
  listing_id INT, host_id INT, property_type STRING, room_type STRING,
  city STRING, country STRING, accommodates INT, bedrooms INT, bathrooms INT,
  price_per_night NUMBER(10,2), created_at TIMESTAMP
);

CREATE OR REPLACE TABLE AIRBNB.STAGING.HOSTS (
  host_id INT, host_name STRING, host_since DATE, is_superhost BOOLEAN,
  response_rate INT, created_at TIMESTAMP
);

CREATE OR REPLACE TABLE AIRBNB.STAGING.BOOKINGS (
  booking_id STRING, listing_id INT, booking_date DATE, nights_booked INT,
  booking_amount NUMBER(10,2), cleaning_fee NUMBER(10,2), service_fee NUMBER(10,2),
  booking_status STRING, created_at TIMESTAMP
);

-- Load the data from S3
COPY INTO AIRBNB.STAGING.LISTINGS FROM @AIRBNB.STAGING.S3_STAGE FILES = ('listings.csv');
COPY INTO AIRBNB.STAGING.HOSTS    FROM @AIRBNB.STAGING.S3_STAGE FILES = ('hosts.csv');
COPY INTO AIRBNB.STAGING.BOOKINGS FROM @AIRBNB.STAGING.S3_STAGE FILES = ('bookings.csv');
```

> **Security note:** never commit AWS keys or Snowflake passwords to Git. In production, use a Snowflake **storage integration** instead of keys in the stage.

### 5. Configure the dbt connection

Create a `profiles.yml` file inside `aws_dbt_snowflake_project/`. This file is listed in `.gitignore`, so it won't be pushed to GitHub.

```yaml
aws_dbt_snowflake_project:
  target: dev
  outputs:
    dev:
      type: snowflake
      account: <your-account-identifier>
      user: <your-username>
      password: <your-password>
      role: <your-role>
      warehouse: <your-warehouse>
      database: AIRBNB
      schema: STAGING
      threads: 4
```

Test the connection:

```bash
cd aws_dbt_snowflake_project
dbt debug
```

## Running the Project

Run the layers in this order. If you installed with uv, put `uv run` in front of each command, or activate `.venv` first.

```bash
dbt run --select bronze silver   # Bronze + Silver layers
dbt run --select obt             # Gold: One Big Table
dbt snapshot                     # Gold: SCD Type 2 dimensions
dbt run --select fact            # Gold: fact table
dbt test                         # data quality tests
```

To view the lineage graph and model documentation:

```bash
dbt docs generate
dbt docs serve
```

## Usage

Query the final tables in Snowflake:

```sql
-- Fact table
SELECT * FROM AIRBNB.GOLD.FACT LIMIT 10;

-- Current version of each host (SCD Type 2)
SELECT * FROM AIRBNB.GOLD.DIM_HOSTS
WHERE dbt_valid_to = '9999-12-31';

-- Top 10 cities by confirmed booking revenue
SELECT city,
       COUNT(*)                  AS bookings,
       SUM(total_booking_amount) AS revenue
FROM AIRBNB.GOLD.OBT
WHERE booking_status = 'confirmed'
GROUP BY city
ORDER BY revenue DESC
LIMIT 10;
```

## Key Configurations

**Layer settings in `dbt_project.yml`:**

```yaml
models:
  aws_dbt_snowflake_project:
    bronze:
      +materialized: table
      +schema: bronze
    silver:
      +materialized: table
      +schema: silver
    gold:
      +materialized: table
      +schema: gold
      ephemeral:
        +materialized: ephemeral
```

**Incremental Bronze model** (`models/bronze/bronze_bookings.sql`):

```sql
{{ config(materialized='incremental') }}

select * from {{ source('staging', 'bookings') }}
{% if is_incremental() %}
    where created_at > (select coalesce(max(created_at), '1900-01-01') from {{ this }})
{% endif %}
```

**SCD Type 2 snapshot** (`snapshots/dim_hosts.yml`):

```yaml
snapshots:
  - name: dim_hosts
    relation: ref('hosts')
    config:
      schema: gold
      database: airbnb
      unique_key: host_id
      strategy: timestamp
      updated_at: host_created_at
      dbt_valid_to_current: "to_date('9999-12-31')"
```

## Author

[@monik-de](https://github.com/monik-de) on GitHub
