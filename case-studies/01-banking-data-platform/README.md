# Architecting a Governed Enterprise Banking Data Platform on Azure

**Case Study 01**

GS Cheah | Solution Architect | Data & Integration

*Independent Architecture & Engineering Portfolio*

## Architecture Signature

![Medallion Architecture](diagrams/medallion-architecture.svg)

*Progressive refinement from source preservation to trusted analytical assets.*

## Business Challenge

Banking data distributed across operational systems requires consistent integration, reliable data quality and traceability before it can support trusted enterprise analytics.

## Architecture Response

An Azure-based reference implementation designed around:

- Metadata-driven ingestion using reusable orchestration.
- Medallion Architecture from Landing to Gold.
- Workload identity separation and governed data access.
- Automated dbt validation with a blocking Silver-to-Gold execution dependency.
- Dimensional modelling for analytical consumption.
- Modular infrastructure and controlled engineering delivery.

## Demonstrated Outcomes

| Metric | Verified Result |
|---|---:|
| Synthetic banking transactions reconciled | 69,929 |
| dbt data tests passed | 92 |
| Silver and Gold dbt models | 9 |
| Reusable Terraform modules | 16 |
| Implementation sprints completed | 10 |
| Formally completed releases | 2 |

These results represent historical implementation verification within the development environment, not production performance benchmarks.

## Technology Landscape

| Capability | Technology |
|---|---|
| Data simulation | Python |
| Integration and orchestration | Azure Data Factory |
| Metadata and operational control | Azure SQL Database |
| Data storage | Azure Data Lake Storage Gen2 |
| Lakehouse processing | Azure Databricks and Delta Lake |
| Data access governance | Unity Catalog |
| Transformation and data quality | dbt |
| Infrastructure as code | Terraform |
| Engineering governance | Git and GitHub |

## Explore the Case Study

[Explore the solution architecture](architecture.md)

The architecture document presents six complementary viewpoints covering the end-to-end platform, metadata-driven ingestion, Medallion Architecture, workload identity, data quality execution gating and the analytical data model.

### Implementation Examples

Explore selected implementation patterns from the historical development environment.

| Architecture pattern | Demonstrated capability |
|---|---|
| [Metadata-driven ingestion](implementation-examples/ingestion/README.md) | Reusable orchestration, parameter-driven processing and operational auditing |
| [Data quality execution gate](implementation-examples/dbt/README.md) | Automated business validation, downstream execution control and reconciliation |
| [Modular infrastructure as code](implementation-examples/terraform/README.md) | Reusable Terraform modules, configuration management and resource dependencies |

Each example presents selected historical implementation extracts, architecture rationale and enterprise considerations rather than a complete deployment package.

### Implementation and Verification Evidence

[Explore the implementation and verification evidence](evidence.md), including end-to-end data reconciliation, automated data quality results, controlled failure and recovery, infrastructure engineering and governed delivery milestones.

The executive presentation is being prepared for publication.

## Scope

This independent reference implementation uses a fictional banking institution, synthetic data and an Azure development environment.

The architecture was designed with reference to selected BCBS 239 principles. It does not represent a production banking deployment or regulatory compliance certification.
