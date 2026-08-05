# 👨‍💻 Snowflake Healthcare Data Pipeline

This project demonstrates a complete healthcare data engineering pipeline implemented in Snowflake.
It includes raw ingestion, transformation, validation, security, and analytics support for patient, appointment, and billing data.

## Project Overview

- End-to-end Snowflake implementation for healthcare data processing.
- Ingests, cleans, validates, and transforms raw datasets into analytical models.
- Uses Snowflake native capabilities such as stages, file formats, streams, tasks, and masking policies.

## Core Contributions

- Designed the overall **data architecture** and **schema structure**.
- Configured **Snowflake stages** and **file formats** for reliable data ingestion.
- Built **raw ingestion pipelines** using `COPY INTO`.
- Created raw tables for **patients**, **appointments**, and **billing** datasets.
- Developed cleaning and transformation pipelines:
  - `CLEAN_PATIENTS`
  - `CLEAN_BILLING`
- Implemented billing validation and exception handling logic.
- Created reusable validation logic via the SQL UDF `IS_VALID_BILLING`.
- Modeled a **Star Schema** with fact and dimension tables.
- Implemented **Streams & Tasks (CDC)** for incremental processing.
- Automated data synchronization with **MERGE** statements.
- Applied **dynamic data masking** for sensitive fields such as phone numbers and email addresses.
- Enforced data quality through:
  - date validation
  - amount validation
  - null checks
  - duplicate removal

## Technical Highlights

- ✅ Multi-format date parsing with `TRY_TO_DATE` and `COALESCE`
- ✅ Reusable SQL validation UDF: `IS_VALID_BILLING`
- ✅ Deduplication using `ROW_NUMBER()`
- ✅ Incremental data processing via **Streams & Tasks (CDC)**
- ✅ Automated upserts using **MERGE**
- ✅ Dynamic data masking with Snowflake policies
- ✅ Star Schema modeling (fact and dimension tables)
- ✅ Exception handling for invalid records
- ✅ Data quality enforcement using `GREATEST(NET_AMOUNT, 0)`

## Analytics Views

| View Name                    | Description                                                 |
| ---------------------------- | ----------------------------------------------------------- |
| `VW_DEPT_APPT_SUMMARY`       | Department-wise appointment performance and completion rate |
| `VW_DAILY_OPD`               | Daily patient visits and doctor workload analysis           |
| `VW_REVENUE_BY_DEPT`         | Department-wise revenue insights                            |
| `VW_PATIENT_UTILIZATION`     | Patient engagement and lifetime value tracking              |
| `VW_REVENUE_BY_PAYMENT_TYPE` | Revenue distribution by payment mode                        |


## Datasets Link 
https://drive.google.com/drive/folders/1bLB4TwTdZf4UVnTX5j5E_CfDOurh4VQu?usp=sharing
