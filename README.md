
# Snowflake Schema Variables – Stop Hard-Coding Configuration

## 📌 Project Overview

This project demonstrates how to use **Snowflake Schema Variables** to manage pipeline configurations dynamically without hard-coding values into SQL queries.

In traditional data pipelines, configuration changes often require modifying SQL code. This project solves that problem by separating configuration values from business logic.

Using Snowflake Schema Variables, Streams, Tasks, Views, and Role-Based Access Control (RBAC), we build a flexible and manageable data processing pipeline.

## 🎯 Project Objectives

- Eliminate hard-coded configuration values.
- Dynamically manage fraud detection thresholds.
- Enable or disable pipelines using a configuration variable.
- Automate data processing using Snowflake Streams and Tasks.
- Implement role-based access control for configuration management.

## 🏗️ Architecture Overview

The project follows this processing flow:

```text
              SOURCE ORDERS TABLE
                       |
                       v
                SNOWFLAKE STREAM
              (Capture Data Changes)
                       |
                       v
                 SNOWFLAKE TASK
              (Automated Processing)
                       |
                       v
                FRAUD DETECTION
              (Dynamic Threshold)
                       |
                       v
                TARGET ORDERS TABLE
```

Configuration and security are managed separately:

```text
          SCHEMA VARIABLES
                  |
          +-------+--------+
          |                |
          v                v
    FRAUD THRESHOLD   PIPELINE FLAG
          |                |
          v                v
    Dynamic Fraud     Pipeline Enable/
      Detection        Disable Control

             ROLE-BASED ACCESS
                     |
             +-------+-------+
             |               |
             v               v
        ANALYST ROLE     ON-CALL ROLE
        Read Threshold  Read/Modify Flag
```

## 🛠️ Technologies Used

- Snowflake
- Snowflake SQL
- Schema Variables
- Snowflake Streams
- Snowflake Tasks
- Views
- Role-Based Access Control (RBAC)

## 🗂️ Database Structure

**Database:** `SV_STARTER_DB`

| Schema | Purpose |
|---|---|
| CTRL | Stores configuration variables |
| APP | Stores application tables, streams, views, and tasks |

### Main Objects

| Object | Name | Purpose |
|---|---|---|
| Source Table | ORDERS_RAW | Stores incoming order records |
| Target Table | ORDERS_SCORED | Stores processed order records |
| Stream | ORDERS_RAW_STREAM | Captures source table changes |
| View | V_BIG_ORDERS | Filters orders using a dynamic threshold |
| Task | TSK_SCORE_ORDERS | Automates order processing |
| Variable | CFG_FRAUD_THRESHOLD_USD | Controls fraud detection threshold |
| Variable | FLAG_PIPELINE_ENABLED | Controls pipeline execution |

## ⚙️ Key Features

### 1. Dynamic Fraud Threshold

Instead of hard-coding the fraud threshold in SQL, we use a schema variable.

```sql
SELECT
    ORDER_ID,
    AMOUNT_USD,
    AMOUNT_USD > $SV_STARTER_DB.CTRL.CFG_FRAUD_THRESHOLD_USD
        AS IS_FRAUD
FROM SV_STARTER_DB.APP.ORDERS_RAW;
```

The threshold can be modified without changing the SQL logic.

### 2. Pipeline Kill Switch

We use a Boolean schema variable to control pipeline execution.

```sql
SET SV_STARTER_DB.CTRL.FLAG_PIPELINE_ENABLED = FALSE;
```

- TRUE: Pipeline is enabled.
- FALSE: Scheduled task execution is prevented by the task condition.

### 3. Automated Processing Using Streams and Tasks

- Streams capture changes from the source table.
- Tasks check whether stream data is available.
- Tasks also check the pipeline enablement flag.
- Eligible records are processed and inserted into the target table.

### 4. Role-Based Access Control (RBAC)

We implement two roles with different permissions.

| Role | Permissions |
|---|---|
| SV_STARTER_ANALYST | Read fraud threshold |
| SV_STARTER_ONCALL | Read and modify pipeline flag |

We also grant database-level and schema-level USAGE privileges to allow the roles to access the required objects.

## 🔐 Security Implementation

We use the following commands to test role permissions:

```sql
USE ROLE SV_STARTER_ANALYST;
USE SECONDARY ROLES NONE;
```

The Analyst can read the fraud threshold but cannot modify it.

```sql
USE ROLE SV_STARTER_ONCALL;
USE SECONDARY ROLES NONE;
```

The On-call role can read and modify the pipeline enablement flag.

Using `USE SECONDARY ROLES NONE` helps validate permissions granted directly to the selected primary role.

## 🚀 Implementation Steps

1. Create the database and schemas.
2. Create the source and target tables.
3. Insert sample order records.
4. Create a Snowflake Stream.
5. Create Schema Variables for the fraud threshold and pipeline flag.
6. Create a dynamic view using the fraud threshold.
7. Create a Snowflake Task for automated processing.
8. Test the pipeline enablement and disablement.
9. Create Analyst and On-call roles.
10. Grant database, schema, and variable-level privileges.
11. Validate RBAC permissions using the primary roles.

## 📊 Expected Results

- Fraud threshold changes dynamically without modifying SQL code.
- Pipeline execution can be controlled through a Boolean variable.
- Streams capture changes in the source table.
- Tasks automate eligible data processing.
- Analysts can read configuration values without modifying them.
- On-call users can control pipeline enablement.

## 💡 Key Learnings

Through this project, we understand:

- How Snowflake Schema Variables work.
- How to separate configuration from business logic.
- How to use Streams and Tasks together.
- How to build dynamic SQL logic.
- How to implement object-level and variable-level permissions.
- How to validate role permissions using secondary role settings.

## 🎯 Conclusion

This project demonstrates how Snowflake Schema Variables can make data pipelines more dynamic, flexible, secure, and maintainable.

By separating configuration from business logic, we reduce unnecessary SQL changes and make pipeline management easier.

---

**Project:** Stop Hard-Coding Configuration in Snowflake

**Platform:** Snowflake

**Focus:** Schema Variables | Streams | Tasks | RBAC
