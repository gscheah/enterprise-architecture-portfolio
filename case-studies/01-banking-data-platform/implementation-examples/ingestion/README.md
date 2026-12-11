# Metadata-Driven Ingestion

**Case Study 01 | Implementation Example CS01-IMP-001**

[Return to case study](../../README.md) · [Solution architecture](../../architecture.md)

## 1. Business Problem

Enterprise banking platforms ingest data from multiple operational systems. Developing dedicated pipelines for every dataset increases engineering effort, configuration duplication and operational complexity.

The architecture requires a reusable ingestion mechanism with centralized configuration, execution traceability and consistent operational controls.

## 2. Architecture Decision

Separate dataset configuration from pipeline implementation using Azure SQL Database as the ingestion control store and Azure Data Factory (ADF) as the orchestration engine.

A reusable child pipeline performs CSV-to-Parquet ingestion, followed by Databricks processing to establish governed Bronze Delta tables.

![Metadata-Driven Ingestion](../../diagrams/metadata-driven-ingestion.svg)

## 3. Implementation Example

The following example traces a core banking transaction dataset from Landing through Bronze registration and execution auditing.

### 3.1 Metadata Configuration

Three banking entities share the same ingestion pipeline, `pl_ingest_csv_to_bronze`.

| Source system | Entity | Landing source | Bronze target | Sequence |
|---|---|---|---|---:|
| CRM | customers | crm/customers.csv | crm/customers.parquet | 1 |
| CBS | accounts | cbs/accounts.csv | cbs/accounts.parquet | 2 |
| CBS | transactions | cbs/transactions.csv | cbs/transactions.parquet | 3 |

The configuration is maintained in `control.ctl_ingestion_config` using a SQL MERGE operation keyed by source system and entity name.

A filtered unique index prevents duplicate active configurations for the same business key.

```sql
CREATE UNIQUE NONCLUSTERED INDEX
    UX_ctl_ingestion_config_active_entity
ON control.ctl_ingestion_config
(
    source_system,
    entity_name
)
WHERE is_active = 1;
```

### 3.2 Metadata-Driven Orchestration

The parent ADF pipeline retrieves active configurations within their effective date range.

```sql
SELECT
    ingestion_config_id,
    source_system,
    entity_name,
    source_folder,
    source_file_name,
    target_folder,
    target_file_name,
    load_sequence
FROM control.ctl_ingestion_config
WHERE is_active = 1
  AND effective_start_date <= SYSUTCDATETIME()
  AND
  (
      effective_end_date IS NULL
      OR effective_end_date > SYSUTCDATETIME()
  )
ORDER BY load_sequence;
```

The configurations are processed sequentially. Each iteration invokes the reusable child pipeline with dataset-specific parameters.

Selected Execute Pipeline activity properties:

```json
{
  "pipeline": {
    "referenceName": "pl_ingest_csv_to_bronze",
    "type": "PipelineReference"
  },
  "waitOnCompletion": true,
  "parameters": {
    "p_sourceFolder": {
      "value": "@item().source_folder",
      "type": "Expression"
    },
    "p_sourceFile": {
      "value": "@item().source_file_name",
      "type": "Expression"
    },
    "p_targetFolder": {
      "value": "@item().target_folder",
      "type": "Expression"
    },
    "p_targetFile": {
      "value": "@item().target_file_name",
      "type": "Expression"
    }
  }
}
```

### 3.3 Parameter Traceability

For the transaction dataset:

| Control metadata | Child pipeline parameter | Resolved value |
|---|---|---|
| source_folder | p_sourceFolder | cbs |
| source_file_name | p_sourceFile | transactions.csv |
| target_folder | p_targetFolder | cbs |
| target_file_name | p_targetFile | transactions.parquet |

The child pipeline checks source file existence before copying data. Its parameterized datasets resolve the source and target file locations.

The Bronze Parquet dataset uses a fixed Bronze container with dynamic folder and file parameters.

### 3.4 Governed Bronze Registration

Following successful ingestion, the orchestration invokes a Databricks job to convert the Bronze Parquet dataset into a Unity Catalog Delta table.

Selected notebook logic:

```python
bronze_source_path = (
    f"/Volumes/{catalog}/{schema}/"
    f"{target_folder}/{target_file}"
)

bronze_target_table = (
    f"{catalog}.{schema}.{entity_name}"
)

bronze_df = (
    spark.read
    .format("parquet")
    .load(bronze_source_path)
)
```

The notebook enriches the dataset with technical metadata before writing the Delta table.

| Metadata attribute | Purpose |
|---|---|
| _bronze_ingestion_timestamp | Processing timestamp |
| _bronze_source_file | File traceability |
| _bronze_source_folder | Folder traceability |
| _bronze_pipeline_run_id | Execution correlation |
| _bronze_ingestion_config_id | Configuration correlation |

The resulting dataset is written and reconciled.

```python
(
    registered_bronze_df.write
    .format("delta")
    .mode("overwrite")
    .option("overwriteSchema", "true")
    .saveAsTable(bronze_target_table)
)

written_bronze_df = spark.table(
    bronze_target_table
)

source_count = bronze_df.count()
target_count = written_bronze_df.count()

if source_count != target_count:
    raise ValueError(
        "Bronze Parquet-to-Delta row-count reconciliation failed."
    )
```

### 3.5 Operational Audit and Security

The SQL audit framework separates ingestion instructions from execution history.

| Execution stage | Operational control |
|---|---|
| Before ingestion | Create RUNNING audit record |
| Successful ingestion and Bronze registration | Record SUCCEEDED outcome |
| Copy or Bronze registration failure | Record FAILED outcome and available diagnostics |

Audit records reference the ingestion configuration and pipeline run identifier. Available row counts, timestamps and error details support operational investigation.

ADF uses managed identity authentication and receives stored procedure execution permissions for audit operations.

```sql
GRANT EXECUTE
ON OBJECT::audit.usp_ingestion_audit_start
TO [adf-managed-identity];

GRANT EXECUTE
ON OBJECT::audit.usp_ingestion_audit_complete
TO [adf-managed-identity];
```

The principal name has been sanitized.

## 4. Enterprise Considerations

The pattern reduces pipeline duplication while centralizing dataset configuration and execution traceability.

The demonstrated implementation is sequential and full-load oriented. File locations are parameterized, while additional metadata fields for retry, timeout and data quality do not all dynamically control execution.

Bronze registration uses overwrite semantics and record-count reconciliation. Production adoption would require appropriate schema evolution, replay, concurrency, failure propagation and recovery controls.

## 5. Verification

Historical development-environment verification covered successful ingestion, missing source files, controlled copy failures, Bronze registration failures and SQL audit recording.

Reference: Release 2 — End-to-End Banking Data Pipeline (SPR-010).

The source extracts are selected from the historical implementation and are not a standalone deployment package. Environment-specific identifiers and unrelated configuration have been omitted.
