# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.1.0] - Unreleased

Terraform module to export data from Worklytics to Azure Blob Storage. Published as
`Worklytics/worklytics-export/azurerm`.

### Changed
- `worklytics_tenant_id` is now required (no `null` / pre-production mode). A `moved` block keeps
  existing federated identity credential state.
- `account_replication_type` defaults to `GRS` (was `LRS`). It is applied at creation only
  (`lifecycle.ignore_changes`), so existing accounts are never modified or recreated by this.

### Deprecated
- `worklytics_tenant_sa_email`: ignored; will be removed in the next major version.
