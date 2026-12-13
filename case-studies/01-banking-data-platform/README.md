# Enterprise Banking Data Platform

**Case Study 01 — Independent Azure DEV reference implementation**

GS Cheah | Solution Architect — Data & Integration

[Portfolio home](../../README.md) · [View presentation (PDF)](presentation/enterprise-banking-data-platform-v1.4.pdf)

## Business problem and objectives

Banking data distributed across operational systems needs consistent integration, traceable processing and reliable quality controls before it can support analytical decisions. This case study uses a fictional bank and synthetic customer, account and transaction data to explore that problem.

The objectives are to reuse ingestion logic across datasets, preserve source traceability, separate processing and access responsibilities, block dependent transformation after failed validation, and provide consistent dimensional structures for analytics.

## Solution and architectural decisions

Azure Data Factory (ADF) uses metadata in Azure SQL Database to ingest staged CSV files into Parquet in Azure Data Lake Storage Gen2. Azure SQL also holds operational control and audit records. Databricks processing establishes governed Bronze Delta tables, Unity Catalog controls table access, and dbt builds and validates Silver and Gold models.

| Decision | Benefit | Trade-off or boundary |
|---|---|---|
| Externalize ingestion metadata | Reuse orchestration across datasets | Runtime correctness depends on controlled metadata |
| Separate ingestion and transformation | Clear processing responsibilities | Cross-service orchestration needs coordination |
| Use a logical Medallion model | Explain progressive data refinement | Logical layers do not prove physical Silver/Gold storage mapping |
| Separate workload identities and scoped grants | Distinguish authentication, orchestration and data access | Identity and permission administration remains necessary |
| Gate Gold execution on Silver validation | Stop dependent processing after failed validation | No atomic publication, automatic rollback or invalidation of existing Gold |
| Build dimensional models | Consistent analytical relationships | Current-state dimensions; SCD Type 2 is outside delivered scope |
| Use modular Terraform | Reusable infrastructure definitions | Module, state and environment lifecycle management |

## Six architecture viewpoints

### Solution architecture

![End-to-end Azure banking data platform, from staged source files through ingestion and lakehouse processing to analytical models](diagrams/solution-architecture.svg)

The end-to-end view connects integration, processing, control metadata and analytical consumption. Shaded or logical boundaries do not establish network or security isolation.

### Metadata-driven ingestion

![Reusable ADF ingestion driven by Azure SQL configuration, with source checks and operational audit records](diagrams/metadata-driven-ingestion.svg)

Dataset configuration is separated from reusable orchestration. The demonstrated path ingests staged CSV to Parquet; it is not a claim of arbitrary source-system or streaming support.

### Medallion architecture

![Logical Landing, Bronze, Silver and Gold responsibilities for progressive data refinement](diagrams/medallion-architecture.svg)

Landing preserves source files, Bronze provides source-aligned processing, and Silver and Gold express validation and analytical transformation responsibilities. The logical view is distinct from physical storage implementation.

### Workload identity

![Distinct workload identities and authorization layers for Azure orchestration, Databricks execution and governed table access](diagrams/workload-identity.svg)

Azure RBAC, job execution permissions and Unity Catalog grants serve different purposes. Scoped grants do not imply complete private connectivity.

### Data quality execution gate

![Silver validation controls dependent Gold execution, with separate failure and recovery paths](diagrams/data-quality-gate.svg)

Silver comprises three models and 39 dbt tests; Gold comprises six models and 53 tests. A failed Silver validation blocks dependent Gold execution. Existing Gold data is not automatically invalidated, rolled back or atomically republished.

### Dimensional model

![Banking transaction fact related to customer, account, product, branch and date dimensions](diagrams/dimensional-model.svg)

The model contains one transaction fact and five dimensions. Transaction amounts and non-additive balances have different analytical meanings. Branch attributes are customer-associated, and dimensions describe current state rather than SCD Type 2 history.

[Read the detailed architecture and trade-offs](architecture.md)

## Enterprise controls and technology

The demonstrated controls combine metadata and audit records, workload identity separation, scoped data grants, dbt validation and a blocking execution dependency. Infrastructure definitions and controlled engineering delivery support traceability; they do not establish a complete production control framework.

| Capability | Technology |
|---|---|
| Synthetic data simulation | Python |
| Integration and orchestration | Azure Data Factory |
| Metadata and operational control | Azure SQL Database |
| Source and lakehouse storage | Azure Data Lake Storage Gen2, Delta Lake |
| Lakehouse processing and table access | Azure Databricks, Unity Catalog |
| Transformation and data quality | dbt |
| Infrastructure as code | Terraform |
| Engineering delivery | Git and GitHub |

## Verified development outcomes

| Historical result | Verified scope |
|---|---:|
| Synthetic banking transactions reconciled | 69,929 |
| Silver models / dbt tests | 3 / 39 |
| Gold models / dbt tests | 6 / 53 |
| Total models / dbt tests | 9 / 92 |
| Successful dbt execution nodes | 101 = 9 models + 92 tests |
| Reusable Terraform modules | 16 |
| Completed implementation sprints | 10 |
| Formally completed releases | 2 |

These are historical development-environment verification results, not production performance benchmarks, availability targets or ROI measurements. Separate Python data quality tests are not included in the 92 dbt tests. Controlled failure and recovery demonstrated execution dependency behaviour within that scope.

## Explore implementation and evidence

| Reference | Focus |
|---|---|
| [Metadata-driven ingestion](implementation-examples/ingestion/README.md) | Reusable orchestration, runtime parameters and audit records |
| [Data quality execution gate](implementation-examples/dbt/README.md) | Validation, downstream execution control and reconciliation |
| [Modular infrastructure](implementation-examples/terraform/README.md) | Reusable modules, configuration and resource dependencies |
| [Implementation and verification evidence](evidence.md) | Selected historical reconciliation, failure/recovery and delivery results |

These references contain selected historical examples and rationale, not a complete deployment package.

## Presentation

[Download the slide-only presentation v1.4 (PDF)](presentation/enterprise-banking-data-platform-v1.4.pdf)

The ten-slide presentation summarizes the business context, architecture and demonstrated outcomes. Editable presentations and speaker notes are outside this portfolio's distribution scope.

## Limitations and roadmap

This is an independent Azure DEV implementation using a fictional bank and synthetic data. It contains no real bank or customer data and does not represent a production deployment. Selected BCBS 239 principles informed the architecture; alignment of selected practices is not regulatory certification.

Production hardening, full private connectivity, centralized monitoring, disaster recovery, enterprise catalog integration and automated cross-platform lineage remain future capabilities. Governed AI, historical dimensional tracking and complete end-to-end CI/CD are also future work. Demonstrated Unity Catalog table-access controls do not establish an enterprise-wide catalog or lineage capability.

**GS | Solution Architect — Data & Integration**
