# Solution Architecture

**Case Study 01 — Governed Enterprise Banking Data Platform on Azure**

[Return to case study](README.md)

## 1. Solution Overview

![Solution Architecture](diagrams/solution-architecture.svg)

The platform integrates simulated customer, account and transaction datasets into governed analytical structures.

Source CSV files are preserved in Azure Data Lake Storage Gen2. Azure Data Factory performs metadata-driven ingestion into Bronze Parquet files and orchestrates Databricks processing. Governed Bronze Delta tables provide the foundation for dbt transformations into Silver and Gold.

Azure SQL Database maintains ingestion configuration and operational audit records. Unity Catalog governs access to lakehouse tables.

## 2. Metadata-Driven Ingestion

![Metadata-Driven Ingestion](diagrams/metadata-driven-ingestion.svg)

Dataset-specific configuration is externalized into Azure SQL control tables rather than embedded within dedicated ingestion pipelines.

A parent ADF pipeline retrieves active configuration, validates source availability and invokes reusable ingestion logic using runtime parameters.

Operational audit procedures capture ingestion start, completion, execution status and reconciliation information.

This separates dataset configuration from orchestration logic, improving reuse while introducing a dependency on metadata availability, correctness and controlled configuration changes.

## 3. Medallion Architecture

![Medallion Architecture](diagrams/medallion-architecture.svg)

| Layer | Responsibility |
|---|---|
| Landing | Preserve source files for traceability and potential replay |
| Bronze | Maintain source-aligned data and governed Delta tables |
| Silver | Standardize and validate customer, account and transaction data |
| Gold | Provide curated dimensional models for analytical consumption |

ADF manages ingestion and orchestration, while Databricks and dbt perform lakehouse processing and transformation.

The separation supports progressive refinement without embedding business transformation rules in ingestion pipelines.

## 4. Security and Workload Identity

![Workload Identity](diagrams/workload-identity.svg)

Authentication, orchestration permissions and data authorization are treated as distinct security boundaries.

- ADF managed identity supports authorized Azure resource access and Databricks job invocation.
- Bronze registration uses separately authorized execution permissions.
- A dedicated Microsoft Entra service principal executes dbt transformations.
- Unity Catalog privileges restrict the transformation identity to required Bronze read and Silver/Gold build operations.

Azure RBAC, Databricks job permissions and Unity Catalog privileges address different authorization layers.

Key Vault, virtual networking, network security groups and platform-managed encryption provide supporting security foundations.

## 5. Data Quality and Execution Gating

![Data Quality Execution Gate](diagrams/data-quality-gate.svg)

dbt builds and validates three Silver models using 39 data tests. Gold execution depends on successful completion of the Silver task.

The Gold build contains six models and 53 data tests.

Controlled negative-path verification demonstrated that a Silver validation failure prevents dependent Gold execution. Subsequent recovery verification demonstrated successful Silver processing following remediation.

This is an execution dependency control, not an atomic publication or rollback mechanism. Existing analytical tables are not automatically invalidated by upstream failure.

## 6. Analytical Data Model

![Dimensional Model](diagrams/dimensional-model.svg)

Gold implements a star schema containing one transaction fact and five dimensions:

- Customer
- Account
- Product
- Branch
- Date

The transaction fact maintains one row per source banking transaction. Deterministic surrogate keys support repeatable dimensional builds.

Product attributes originate from account data, while branch attributes represent customer-associated branches rather than transaction-origin locations.

The model distinguishes transaction amounts from non-additive post-transaction balances. Current-state dimensions are implemented; historical dimension tracking using SCD Type 2 remains outside the delivered scope.

## 7. Engineering Delivery

Infrastructure is managed through 16 reusable Terraform modules and a remote state backend.

Architecture decisions, sprint records, pull requests, verification evidence and release records provide engineering traceability across ten completed implementation sprints and two releases.

Documented delivery governance and implemented verification controls are distinguished from future end-to-end CI/CD automation.

## 8. Architecture Decisions and Trade-offs

| Decision | Rationale | Trade-off |
|---|---|---|
| Externalized ingestion metadata | Reusable, configuration-driven integration | Runtime metadata dependency |
| Separate ingestion and transformation | Clear processing responsibilities | Cross-service orchestration complexity |
| Medallion Architecture | Progressive data refinement | Additional storage and processing |
| Workload identity separation | Reduced credential exposure and privilege separation | Identity and permission administration |
| Blocking dbt quality gate | Prevent dependent processing after failed validation | Failed runs require remediation |
| Dimensional modelling | Consistent analytical structures | Current-state historical limitations |
| Modular Terraform | Repeatable infrastructure and controlled change | Module and state lifecycle management |

## 9. Scope and Evolution

This development reference implementation demonstrates selected banking data architecture and governance practices informed by BCBS 239 principles.

Production hardening, comprehensive private connectivity, centralized monitoring, disaster recovery, automated cross-platform lineage, historical dimensional tracking, published enterprise data products and governed AI remain future architecture capabilities.

The implementation does not establish production readiness or regulatory compliance certification.
