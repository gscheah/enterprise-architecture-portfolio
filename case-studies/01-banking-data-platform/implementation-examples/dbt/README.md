# Data Quality Execution Gate

**Case Study 01 | Implementation Example CS01-IMP-002**

[Return to case study](../../README.md) · [Solution architecture](../../architecture.md)

## 1. Business Problem

Successful ingestion does not guarantee that banking data is suitable for analytical consumption.

Invalid identifiers, inconsistent customer-account relationships and incomplete transaction datasets can undermine reporting accuracy and confidence in downstream analytics.

Data quality must therefore be integrated into the processing workflow rather than treated solely as a retrospective monitoring activity.

## 2. Architecture Decision

Implement standardized Silver data models and automated data tests using dbt.

Use Databricks job task dependencies to prevent downstream Gold processing when the Silver build fails.

![Data Quality Execution Gate](../../diagrams/data-quality-gate.svg)

## 3. Implementation Example

The following example traces transaction data through source declaration, standardization, business validation, execution gating and downstream reconciliation.

### 3.1 Governed Source Declaration

Bronze Delta tables are exposed through Unity Catalog and declared as dbt sources.

Selected `models/bronze/sources.yml` configuration:

```yaml
version: 2

sources:
  - name: bronze
    catalog: banking_dev
    schema: bronze

    tables:
      - name: customers
      - name: accounts
      - name: transactions
```

The catalog name has been sanitized.

### 3.2 Silver Data Standardization

The Silver transaction model standardizes identifiers, dates, transaction classifications, currency and monetary values.

Selected transformation logic:

```sql
{{ config(
    materialized='table'
) }}

select
    trim(transaction_id) as transaction_id,
    trim(account_id) as account_id,
    trim(customer_id) as customer_id,

    to_date(transaction_date, 'yyyy-MM-dd')
        as transaction_date,

    upper(trim(transaction_type)) as transaction_type,

    cast(amount as decimal(18, 2)) as amount,

    upper(trim(currency)) as currency

from {{ source('bronze', 'transactions') }}
```

The `source()` reference resolves the governed Bronze transaction table declared in the source configuration.

Separate Silver account and customer models standardize the corresponding reference datasets.

### 3.3 Automated Data Quality Rules

Declarative dbt tests enforce identifier completeness, uniqueness and referential integrity.

Selected transaction model tests:

```yaml
version: 2

models:
  - name: transactions
    columns:
      - name: transaction_id
        data_tests:
          - not_null
          - unique

      - name: account_id
        data_tests:
          - not_null
          - relationships:
              arguments:
                to: ref('accounts')
                field: account_id

      - name: customer_id
        data_tests:
          - not_null
          - relationships:
              arguments:
                to: ref('customers')
                field: customer_id

      - name: amount
        data_tests:
          - not_null
```

Referential integrity alone does not establish that the transaction customer matches the owner of the associated account.

A custom SQL test enforces this business relationship.

```sql
select
    t.transaction_id,
    t.account_id,
    t.customer_id as transaction_customer_id,
    a.customer_id as account_customer_id
from {{ ref('transactions') }} t
join {{ ref('accounts') }} a
    on t.account_id = a.account_id
where t.customer_id <> a.customer_id
```

Returned records represent business rule violations. Separate relationship and null tests address missing references.

### 3.4 Quality Gate Configuration

The dbt project assigns tags to the Silver and Gold model groups and their corresponding standalone data tests.

Selected `dbt_project.yml` configuration:

```yaml
models:
  phoenix_dbt:
    silver:
      +schema: silver
      +tags: ["silver_gate"]

    gold:
      +schema: gold
      +tags: ["gold_gate"]

data_tests:
  phoenix_dbt:
    silver:
      +tags: ["silver_gate"]

    gold:
      +tags: ["gold_gate"]
```

The tags provide a logical execution boundary between transformation stages.

### 3.5 Blocking Execution Dependency

The Databricks job invokes dbt builds using the configured tags.

Selected Terraform job task properties:

```hcl
task {
  task_key = "silver_dbt_build"

  dbt_task {
    commands = [
      "dbt build --select tag:silver_gate --exclude path:tests/gold",
    ]
  }
}

task {
  task_key = "gold_dbt_build"

  depends_on {
    task_key = "silver_dbt_build"
  }

  dbt_task {
    commands = [
      "dbt build --select tag:gold_gate",
    ]
  }
}
```

The Gold task depends on successful completion of the Silver task.

| Execution outcome | Downstream behavior |
|---|---|
| Silver models and required tests succeed | Gold build becomes eligible to execute |
| Silver build fails | Dependent Gold task does not execute |
| Failure corrected and Silver succeeds | Gold execution can proceed |

ADF orchestrates job execution, while a dedicated dbt service principal provides a separate transformation execution identity.

### 3.6 Downstream Reconciliation

A Gold data test compares the transaction fact table record count against the standardized Silver transaction dataset.

```sql
with silver as (

    select count(*) as row_count
    from {{ ref('transactions') }}

),

gold as (

    select count(*) as row_count
    from {{ ref('fact_transaction') }}

)

select
    silver.row_count as silver_row_count,
    gold.row_count as gold_row_count
from silver
cross join gold
where silver.row_count <> gold.row_count
```

A mismatch returns a failure record.

This provides a record-count completeness control between the Silver transaction dataset and the Gold transaction fact table.

## 4. Enterprise Considerations

The architecture combines declarative data validation, business-specific rules and orchestration-level execution controls.

It reduces the risk of failed Silver processing propagating into a new Gold build.

The execution dependency does not provide atomic publication, automatic rollback or invalidation of previously published Gold datasets. Production adoption would require additional publication lifecycle, freshness, incident management and recovery controls.

## 5. Verification

| Verification scenario | Historical result |
|---|---|
| Silver transformation and validation | 3 models, 39 data tests passed |
| Gold transformation and validation | 6 models, 53 data tests passed |
| Controlled Silver quality failure | Gold execution blocked |
| Recovery after correction | Successful execution restored |
| Silver-to-Gold transaction count | 69,929 records reconciled |

Reference: Release 2 — End-to-End Banking Data Pipeline (SPR-010).

These results represent historical development-environment verification, not production performance benchmarks.

The selected extracts demonstrate the quality execution pattern and are not a complete deployable dbt project.
