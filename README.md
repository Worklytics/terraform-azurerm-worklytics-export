# Worklytics Export to Azure Terraform Module

<p>
  <a href="https://github.com/Worklytics/terraform-azurerm-worklytics-export/releases/latest"><img src="https://img.shields.io/github/v/release/Worklytics/terraform-azurerm-worklytics-export" alt="Latest Release" style="display: inline-block; margin-right: 4px;"></a>
  <a href="https://github.com/Worklytics/terraform-azurerm-worklytics-export/actions?query=branch%3Amain"><img src="https://img.shields.io/github/actions/workflow/status/Worklytics/terraform-azurerm-worklytics-export/terraform_integration.yaml?label=tests" alt="tests" style="display: inline-block;"></a>
</p>

This module creates infra to support exporting data from Worklytics to [Azure Blob Storage].

It is intended for the [Terraform Registry](https://registry.terraform.io/modules/Worklytics/worklytics-export/azurerm/latest)
(`Worklytics/worklytics-export/azurerm`).

If it does not meet your needs, feel free to directly copy the `main.tf` file into your own Terraform
configuration and adapt it to your requirements.

## What it provisions

1. **Optional storage** — an Azure storage account and/or blob container, unless you pass existing
   names.
2. **Entra application + service principal** with a federated identity credential that trusts your
   Worklytics tenant's GCP service account (`issuer = https://accounts.google.com`,
   `subject = worklytics_tenant_id`).
3. **RBAC** so that identity can write blobs in the export container (`Storage Blob Data
   Contributor` on the container, `Storage Blob Delegator` on the account).

Worklytics then exchanges a Google ID token for an Entra access token and writes export objects
to the container.

## Usage

from Terraform registry (once published):
```hcl
module "worklytics-export" {
  source  = "Worklytics/worklytics-export/azurerm"
  version = "~> 0.2.0"

  # numeric ID of your Worklytics Tenant SA (21-digit unique ID, not the email)
  worklytics_tenant_id = "123456789012345678901"
  azure_tenant_id      = "11111111-1111-1111-1111-111111111111"
  resource_group_name  = "worklytics"
}
```

via GitHub:
```hcl
module "worklytics-export" {
  source = "git::https://github.com/Worklytics/terraform-azurerm-worklytics-export/?ref=v0.2.0"

  worklytics_tenant_id = "123456789012345678901"
  azure_tenant_id      = "11111111-1111-1111-1111-111111111111"
  resource_group_name  = "worklytics"
}
```

The calling configuration must declare `azurerm` and `azuread` providers. This module does not
configure providers (so it can be composed into an existing Azure workspace).

```hcl
provider "azurerm" {
  features {}
  subscription_id = var.subscription_id
}

provider "azuread" {
  tenant_id = var.azure_tenant_id
}
```

## Inputs

<table>
  <thead>
    <tr>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Name</th>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Required</th>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Default</th>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Example</th>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>worklytics_tenant_id</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">yes</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>&quot;123456789012345678901&quot;</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">21-digit unique ID of the Worklytics tenant GCP SA (not the email)</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>azure_tenant_id</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">yes</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>&quot;11111111-1111-1111-1111-111111111111&quot;</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Entra tenant ID (for instructions / deep-link)</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>resource_group_name</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">yes</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>&quot;worklytics&quot;</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Existing resource group for the storage account</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>storage_account_name</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">no</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>null</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>&quot;myexistingaccount&quot;</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Reuse this account; otherwise one is created</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>storage_container_name</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">no</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>null</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>&quot;worklytics-export&quot;</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Fixed container name (create or reuse); otherwise <code>{prefix}container</code></td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>account_replication_type</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">no</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>GRS</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>&quot;GZRS&quot;</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Replication for a <em>created</em> account, set at creation only; <code>LRS</code> for dev / pre-prod only (see <a href="#replication">Replication</a>)</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>infrastructure_encryption_enabled</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">no</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>true</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>true</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Double-encrypt a <em>created</em> account</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>blob_diagnostics</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">no</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>null</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">see <a href="#blob-diagnostics">below</a></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Optional Monitor diagnostics for blob read/write/delete (see <a href="#blob-diagnostics">examples</a>)</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>location</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">no</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">RG location</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>&quot;eastus&quot;</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Region used only when creating a storage account</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>resource_name_prefix</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">no</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>worklytics-export-</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>&quot;acme-worklytics-export-&quot;</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Prefix for Entra names; container fallback when <code>storage_container_name</code> unset</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>owners</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">no</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>[]</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>[&quot;22222222-2222-2222-2222-222222222222&quot;]</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Entra object IDs set as owners of the application</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>worklytics_host</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">no</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>app.worklytics.co</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>&quot;app.worklytics.co&quot;</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Hostname for connect TODOs / deep-links</td>
    </tr>
  </tbody>
</table>

Your Worklytics tenant identity is the **numeric unique ID** of the tenant's GCP service account.
The SA email cannot be used as the federated credential subject. Obtain the ID from the Worklytics
app, or:

```bash
gcloud iam service-accounts describe EMAIL --format='value(uniqueId)'
```

### Blob diagnostics

`blob_diagnostics` takes an object with **exactly one** destination (plus `eventhub_name` when
using an Event Hub). Each value is the ARM resource id of a destination you already own:

```hcl
# Log Analytics workspace
blob_diagnostics = {
  log_analytics_workspace_id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/logs/providers/Microsoft.OperationalInsights/workspaces/my-workspace"
}

# ... or a *different* storage account (never the export account itself)
blob_diagnostics = {
  storage_account_id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/logs/providers/Microsoft.Storage/storageAccounts/mylogsaccount"
}

# ... or an Event Hub
blob_diagnostics = {
  eventhub_authorization_rule_id = "/subscriptions/00000000-0000-0000-0000-000000000000/resourceGroups/logs/providers/Microsoft.EventHub/namespaces/my-ns/authorizationRules/RootManageSharedAccessKey"
  eventhub_name                  = "storage-logs"
}
```

## Outputs

#### `storage_account_name` / `storage_account_id`
The storage account used as the export destination (created or reused).

#### `storage_container_name` / `storage_container_resource_manager_id`
The blob container Worklytics writes to. Compose with additional `azurerm_*` resources for
retention, encryption, or extra RBAC.

#### `application_client_id`
Entra application (client) ID. Worklytics uses this when exchanging a Google ID token for an Azure
access token.

#### `service_principal_object_id`
Object ID of the service principal granted blob access. Compose with additional `azurerm_role_assignment`
resources if you use a customer-managed encryption key or extra locks.

#### `todo_markdown` / `connect_url`
Post-apply instructions and a deep-link to finish setup in Worklytics. Write `todo_markdown` to a
file from your root module if you want a local copy (see `examples/basic/`).

## Compatibility

This module is meant for use with Terraform 1.3+ and:

- `azurerm` `>= 4.0` (storage + Azure RBAC)
- `azuread` `>= 2.47` (Entra app, service principal, federated identity credential)

Both providers are required: HashiCorp splits Azure Resource Manager from Entra ID. This module
does not configure provider blocks; the caller must.

If you find incompatibilities, please open an issue.

## Usage Tips

By default, the module names the blob container `{resource_name_prefix}container` (for example,
`worklytics-export-container`). Set `storage_container_name` for an exact name or when reusing an
existing container (see Existing storage account / container).

### Custom container name

```hcl
module "worklytics-export" {
  source = "Worklytics/worklytics-export/azurerm"

  worklytics_tenant_id     = "123456789012345678901"
  azure_tenant_id          = "11111111-1111-1111-1111-111111111111"
  resource_group_name      = "worklytics"
  storage_container_name   = "my-company-worklytics-exports"
}
```

The module still creates a storage account (with a generated globally unique name) unless you also
set `storage_account_name`.

### Existing storage account / container

To use pre-existing storage, set `storage_account_name` and `storage_container_name` to the
**exact** names of the account and container. Configuring the module with matching names is
required — the module looks up the account and grants RBAC on that container without creating
`azurerm_storage_*` resources.

```hcl
module "worklytics-export" {
  source = "Worklytics/worklytics-export/azurerm"

  worklytics_tenant_id     = "123456789012345678901"
  azure_tenant_id          = "11111111-1111-1111-1111-111111111111"
  resource_group_name      = "worklytics"
  storage_account_name     = "myexistingaccount"
  storage_container_name   = "worklytics-export"
}
```

If you omit only `storage_container_name`, the module creates a private container on the existing
account.

### Replication

`account_replication_type` defaults to `GRS` (geo-redundant), which is appropriate for production
and available in every region. Use `GZRS` / `RAGZRS` for zone + geo redundancy where your region
supports it. `LRS` (or `ZRS`) is fine for dev / pre-production testing, but use a geo-redundant
option for production:

```hcl
module "worklytics-export" {
  source = "Worklytics/worklytics-export/azurerm"
  # ...
  account_replication_type = "LRS" # dev / pre-production only
}
```

Replication is applied **only when the account is created**; the module ignores later changes to
this value (`lifecycle.ignore_changes`) so a change can never force Terraform to recreate the
storage account and lose exported data. To change replication on an existing account, use the
Azure portal or `az storage account update --sku`.

### Permissions granted to Worklytics

<table>
  <thead>
    <tr>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Role</th>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Scope</th>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Why</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Storage Blob Data Contributor</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">container</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Write/overwrite export blobs</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Storage Blob Delegator</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">storage account</td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">User delegation keys used by Azure SDKs</td>
    </tr>
  </tbody>
</table>

The federated credential trusts Google (`accounts.google.com`) as issuer and your
`worklytics_tenant_id` as subject, with audience `api://AzureADTokenExchange`.

## Development

This module is written and maintained by [Worklytics, Co.](https://worklytics.co/) and intended to
guide our customers in setting up their own infra to export data from Worklytics to Azure Blob
Storage.

As this is [published as a Terraform module](https://developer.hashicorp.com/terraform/registry/modules/publish),
we will strive to follow [standard Terraform module structure](https://developer.hashicorp.com/terraform/language/modules/develop/structure)
and [style conventions](https://developer.hashicorp.com/terraform/language/syntax/style).

See [examples/basic/](examples/basic/) for a simple example of how to use this module.

### Releasing

Registry versions are **git tags** (`vX.Y.Z`) on `main`, not GitHub Releases. After a change is on
`main` and CI is green:

```bash
./tools/release.sh v0.2.0 --wait
```

That tags the current `origin/main` commit and pushes the tag. The tag-triggered workflow creates
the GitHub Release (notes / README badge). First-time listing on
[registry.terraform.io](https://registry.terraform.io/modules/Worklytics/worklytics-export/azurerm)
is a one-time Publish in the HashiCorp UI (`Worklytics/worklytics-export/azurerm`); later tags are
picked up by the Registry webhook.

### Tests

<table>
  <thead>
    <tr>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Workflow</th>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">What it covers</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>terraform_lint.yaml</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>terraform fmt -check</code></td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>terraform_validate.yaml</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>terraform init</code> / <code>validate</code> on <code>examples/basic</code>, plus <code>terraform test</code> unit tests</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>terraform_integration.yaml</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Apply in a CI Azure subscription, then read/write a blob as the stand-in Worklytics GCP identity</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>terraform_security.yaml</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Trivy IaC scan</td>
    </tr>
  </tbody>
</table>

Unit tests live in [`tests/`](tests/) and use Terraform's native test framework with mocked
`azurerm` / `azuread` providers (no cloud credentials).

Integration tests authenticate to **Azure** (GitHub → Entra OIDC) to apply this module, and to
**GCP** (GitHub → WIF) to impersonate the stand-in Worklytics tenant SA. The test then exchanges a
Google ID token for an Entra token and PUTs/GETs a blob. Required GitHub secrets (public repo) or
variables (private repo):

<table>
  <thead>
    <tr>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Name</th>
      <th align="left" style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>GCP_WORKLOAD_IDENTITY_PROVIDER</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">GitHub Actions WIF provider</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>GCP_SERVICE_ACCOUNT</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">CI agent SA (e.g. <code>gh-actions-tf-azure-export@...</code>)</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>ENTRA_ID_CLIENT_ID</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Entra app for GitHub OIDC</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>ENTRA_ID_TENANT_ID</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Entra tenant</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>AZURE_SUBSCRIPTION_ID</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Subscription that contains the CI resource group</td>
    </tr>
    <tr>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;"><code>AZURE_RESOURCE_GROUP_NAME</code></td>
      <td style="text-align: left; border: 1px solid #d0d7de; padding: 6px 13px;">Pre-created sandbox resource group (Owner scoped to this RG)</td>
    </tr>
  </tbody>
</table>

The CI agent SA must be able to impersonate the stand-in tenant SA
(`w8s-export-tf-ci-tenant@worklytics-ci.iam.gserviceaccount.com`, shared with GCP export CI). The
Entra GitHub OIDC app must be able to create storage accounts, Entra applications, and role
assignments **in the CI resource group** (not subscription-wide). The resource group is provisioned
by `worklytics-infra` (`src/org-github`) and is delete-locked; workflows must not create or delete
it. Expected name: `rg-w8s-tf-azure-export-ci`.

(c) 2026 Worklytics, Co

[Azure Blob Storage]: https://learn.microsoft.com/en-us/azure/storage/blobs/
