# Modular Infrastructure as Code

**Case Study 01 | Implementation Example CS01-IMP-003**

[Return to case study](../../README.md) · [Solution architecture](../../architecture.md)

## 1. Business Problem

Manual cloud infrastructure provisioning introduces configuration inconsistencies, undocumented changes and duplicated engineering effort across environments.

Enterprise data platforms require repeatable infrastructure definitions, consistent naming conventions and explicit resource dependencies.

## 2. Architecture Decision

Use Terraform reusable modules to separate Azure resource implementation from environment-specific composition.

Each module exposes input and output contracts. Environment configuration determines resource naming, location, security settings and deployment composition.

The following example demonstrates provisioning an Azure resource group, an ADLS Gen2 storage account and the four Medallion storage containers.

## 3. Implementation Example

### 3.1 Environment Configuration

Environment-level variables define the deployment context.

Selected `environments/dev/variables.tf` configuration:

```hcl
variable "environment" {
  description = "Deployment environment"
  type        = string
}

variable "location" {
  description = "Azure region"
  type        = string
}
```

Centralized locals define naming conventions and common resource tags.

Selected and sanitized `environments/dev/locals.tf` configuration:

```hcl
locals {
  project_name = "Banking Data Platform"
  project_code = "bdp"

  environment = var.environment

  location      = var.location
  location_code = "sea"

  instance_number = "001"

  resource_prefix = {
    resource_group = "rg"
  }

  common_tags = {
    Project     = local.project_name
    Environment = local.environment
    ManagedBy   = "Terraform"
    Repository  = "banking-data-platform"
  }

  resource_group_names = {
    platform = format(
      "%s-%s-%s-%s-%s-%s",
      local.resource_prefix.resource_group,
      local.project_code,
      local.environment,
      local.location_code,
      "platform",
      local.instance_number
    )
  }

  data_lake_storage_account_name = "stbdpdevseadata001"

  medallion_containers = [
    "landing",
    "bronze",
    "silver",
    "gold"
  ]
}
```

Project identifiers, repository name and storage account name are illustrative replacements for the historical environment values.

The historical naming logic is preserved: resource group names are generated, while the data lake storage account name is explicitly configured.

### 3.2 Resource Group Module

The environment composition invokes the reusable resource group module.

`environments/dev/main.tf`:

```hcl
module "platform_resource_group" {
  source = "../../modules/resource-group"

  resource_group_name = local.resource_group_names.platform
  location            = var.location
  tags                = local.common_tags
}
```

`modules/resource-group/main.tf`:

```hcl
resource "azurerm_resource_group" "this" {
  name     = var.resource_group_name
  location = var.location

  tags = var.tags
}
```

`modules/resource-group/outputs.tf`:

```hcl
output "resource_group_name" {
  value = azurerm_resource_group.this.name
}
```

The module exposes the resource group name for consumption by dependent infrastructure modules.

### 3.3 ADLS Gen2 Storage Account Module

The data lake module consumes the resource group output.

`environments/dev/data-lake-storage.tf`:

```hcl
module "data_lake_storage" {
  source = "../../modules/storage-account"

  storage_account_name = local.data_lake_storage_account_name

  resource_group_name = module.platform_resource_group.resource_group_name
  location            = var.location

  is_hns_enabled = true

  storage_default_network_action = var.storage_default_network_action
  storage_allowed_ip_addresses   = var.data_lake_storage_allowed_ip_addresses

  tags = local.common_tags
}
```

The storage module encapsulates the Azure resource definition and network configuration.

`modules/storage-account/main.tf`:

```hcl
resource "azurerm_storage_account" "this" {

  name                = var.storage_account_name
  resource_group_name = var.resource_group_name
  location            = var.location

  account_tier             = var.account_tier
  account_replication_type = var.account_replication_type

  is_hns_enabled = var.is_hns_enabled

  allow_nested_items_to_be_public = var.allow_blob_public_access

  public_network_access_enabled = var.public_network_access_enabled

  dynamic "network_rules" {
    for_each = var.storage_default_network_action == "Deny" ? [1] : []

    content {
      default_action = var.storage_default_network_action
      bypass         = ["AzureServices"]
      ip_rules       = var.storage_allowed_ip_addresses
    }
  }

  tags = var.tags
}
```

Hierarchical namespace is explicitly enabled for the data lake.

The conditional network rules block is created when the configured default network action is Deny.

`modules/storage-account/outputs.tf`:

```hcl
output "storage_account_id" {
  description = "Storage Account ID"
  value       = azurerm_storage_account.this.id
}
```

### 3.4 Medallion Container Provisioning

The environment composition reuses the container module for each Medallion storage layer.

`environments/dev/data-lake-storage.tf`:

```hcl
module "data_lake_blob_container" {

  for_each = toset(local.medallion_containers)

  source = "../../modules/blob-container"

  storage_account_id = module.data_lake_storage.storage_account_id
  container_name     = each.value
}
```

`modules/blob-container/main.tf`:

```hcl
resource "azurerm_storage_container" "this" {

  name = var.container_name

  storage_account_id = var.storage_account_id

  container_access_type = var.container_access_type
}
```

The storage account ID establishes an implicit Terraform dependency. The `for_each` expression creates one module instance for each configured container.

### 3.5 Parameter and Dependency Traceability

| Parameter | Configuration origin | Value or behavior |
|---|---|---|
| environment | Environment variable | Required string |
| location | Environment variable | Required Azure region |
| resource_group_name | Naming local and resource group output | Dynamically resolved |
| storage_account_name | Environment local | Explicitly configured |
| account_tier | Storage module default | Standard |
| account_replication_type | Storage module default | LRS |
| is_hns_enabled | Environment module invocation | true |
| allow_blob_public_access | Storage module default | false |
| public_network_access_enabled | Storage module default | true |
| storage_default_network_action | Environment variable default | Deny |
| storage_allowed_ip_addresses | Environment input passed to module | Empty list by default |
| storage_account_id | Storage module output | Dynamically resolved |
| container_name | Medallion container list | One instance per layer |
| container_access_type | Container module default | private |

The table describes declared defaults and module inputs, not an assertion of every deployed runtime value.

### 3.6 Infrastructure Dependency Flow

```mermaid
flowchart TD
    A[Environment variables and locals]
    B[Resource group module]
    C[ADLS Gen2 storage module]
    D[Reusable container module]

    A --> B
    A --> C
    B -->|resource_group_name| C
    C -->|storage_account_id| D
    A -->|medallion_containers| D

    D --> E[Landing]
    D --> F[Bronze]
    D --> G[Silver]
    D --> H[Gold]
```

Terraform derives the resource dependency graph from the module references, while environment configuration determines the deployment composition.

## 4. Enterprise Considerations

The pattern promotes infrastructure reuse, consistent resource naming, centralized configuration and explicit module contracts.

Anonymous blob access is disabled by default, and containers default to private access. Network accessibility is a separate control: public network access is enabled by default, with configurable firewall restrictions and an Azure services bypass.

These settings represent development-environment design choices rather than a fully private production network architecture.

Production adoption would require security policy enforcement, appropriate network isolation, controlled state management and environment-specific deployment approvals.

## 5. Verification

The historical platform implementation contains 16 reusable Terraform modules.

This example illustrates three of those modules and their dependency relationships within the Azure development environment.

The source extracts demonstrate the infrastructure composition pattern. They omit unrelated infrastructure, provider configuration, backend configuration and environment-specific values, and are not a standalone Terraform deployment package.
