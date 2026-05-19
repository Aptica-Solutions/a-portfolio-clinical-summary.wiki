# Infrastructure

> Audience: Platform Engineers
> Purpose: Azure resource provisioning, deployment, and infrastructure design for B124 Inpatient Clinicals Summarization

---

## Architecture Overview

The current implementation is a cloud-native Azure Functions workflow. A PDF uploaded to the private `input` blob container triggers `process_clinical_document` in `function_app.py`. The function extracts text with Azure AI Document Intelligence, applies automated PHI redaction, summarizes with Azure OpenAI, and writes de-identified artifacts back to blob storage.

```
input/<document>.pdf
        |
        v
Azure Function: process_clinical_document
        |
        +-- Azure AI Document Intelligence: prebuilt-read OCR
        +-- PHI redaction: identifiers removed, dates shifted
        +-- Azure OpenAI: structured clinical summary
        |
        +-- output/<opaque-document-id>/<run_tag>/
        +-- audit/<opaque-document-id>/<run_tag>/
        +-- failed/<opaque-document-id>/        (only on failure)
```

The Function App uses a system-assigned managed identity for storage operations. Runtime API keys are injected through Key Vault references into Function App settings. Local development can still run `medical_summary.py` with an `appsettings.json`, but production integration is the blob-triggered Function App.

---

## Azure Resources

| Resource | Purpose |
|----------|---------|
| Azure Function App | Blob trigger, demo HTTP routes, processing orchestration |
| Azure Storage | Private `input`, `output`, `audit`, `failed`, and `app-packages` containers |
| Azure AI Document Intelligence | OCR and text extraction using `prebuilt-read` |
| Azure OpenAI | Structured clinical summarization using the configured deployment |
| Azure Key Vault | Runtime secrets for Azure OpenAI and Document Intelligence |
| Log Analytics | Central destination for platform diagnostics |
| Application Insights | Workspace-based Function telemetry |
| Logic App | Optional RPA system handoff scaffold; disabled unless named |

Current dev parameters in `infra-setup/main.bicepparam` deploy to `eastus2` with:

| Setting | Value |
|---------|-------|
| App resource group | `rg-inpatient-summarization-dev` |
| Shared resource group | `rg-shared-services-dev` |
| Key Vault resource group | `rg-shared-services-prod` |
| Function App | `funcapp-inptsum-dev` |
| Storage account | `stinptsumdev` |
| Document Intelligence | `di-inptsum-dev` |
| Azure OpenAI | `aoai-inptsum-dev` |
| Model deployment | `gpt-4o-2024-11-20` |

---

## Bicep Templates

All templates live in `infra-setup/`.

| Template | Scope | Purpose |
|----------|-------|---------|
| `main.bicep` | Subscription | Creates/reuses resource groups and orchestrates modules |
| `main.bicepparam` | Subscription | Dev parameter file; review before deployment |
| `keyvault.bicep` | Resource group | Azure Key Vault in access-policy mode |
| `keyvault-access-policy.bicep` | Resource group | Function managed identity access to Key Vault secrets |
| `keyvault-diagnostics.bicep` | Resource group | Key Vault audit and metric diagnostics to Log Analytics |
| `document-intelligence.bicep` | Resource group | Azure AI Document Intelligence |
| `azure-openai.bicep` | Resource group | Optional Azure OpenAI account and model deployment |
| `function-app.bicep` | Resource group | Function App, plan, storage, containers, monitoring, managed identity, diagnostics |
| `logic-app.bicep` | Resource group | Optional HTTP-triggered Logic App scaffold |

`main.bicep` wires the Document Intelligence and Azure OpenAI endpoints into the Function App module. Do not duplicate endpoint URLs by hand unless intentionally using an existing Azure OpenAI resource through `azureOpenAiEndpoint`.

---

## Deployment

For the full deployment guide, including validation and rollback checks, see [[Deployment Runbook|Deployment-Runbook]].

Deploy infrastructure from the repo root:

```powershell
az deployment sub create `
  --location eastus2 `
  --template-file infra-setup/main.bicep `
  --parameters infra-setup/main.bicepparam
```

Deploy the Function package from a Linux build host or GitHub Actions runner:

```powershell
pwsh -NoProfile -File infra-setup/deploy-function-package.ps1 `
  -ResourceGroupName rg-inpatient-summarization-dev `
  -FunctionAppName funcapp-inptsum-dev `
  -StorageAccountName stinptsumdev
```

The package deploy script builds a ZIP with `.python_packages`, uploads it to the private `app-packages` container using Entra ID auth, sets `WEBSITE_RUN_FROM_PACKAGE` to the blob URL, and syncs triggers. Because storage shared keys are disabled, do not use `func azure functionapp publish` or classic zip deploy for this app.

---

## Blob Handoff Contract

RPA system or another upstream automation stages PDFs in the `input` container. The Function App performs all processing asynchronously.

| Container | Purpose |
|-----------|---------|
| `input` | Incoming PDFs. Terminal function paths delete the transient input blob. |
| `output` | Markdown summary, RTF summary, and demographics text. |
| `audit` | JSON audit artifact per run. |
| `failed` | Content-filter or unhandled-error markers. |
| `app-packages` | Private Function deployment packages. |

Only `.pdf` blobs are processed. Non-PDF blobs are skipped with a warning log.

### Output Layout

Outputs are grouped by opaque document id and UTC run timestamp:

```
output/
  <opaque-document-id>/<YYYY-MM-DD_HH-MM-SS>/
    <timestamp>_summary.md
    <timestamp>_summary.rtf
    <timestamp>_demographics.txt

audit/
  <opaque-document-id>/<YYYY-MM-DD_HH-MM-SS>/
    <timestamp>_full.json
```

`<opaque-document-id>` must not include patient identifiers or the browser-provided filename. The Function App generates safe document stems for normal uploads; demo uploads are converted to a sanitized PDF before being staged in `input`.

### Failure Paths

| Condition | Output |
|-----------|--------|
| Azure OpenAI content filter blocked | `failed/<opaque-document-id>/<timestamp>_CONTENT_FILTER_BLOCKED.txt` |
| Unhandled processing error | `failed/<opaque-document-id>/<timestamp>_FAILED.txt` |

Upstream automation should poll `output/<opaque-document-id>/` after upload and check `failed/<opaque-document-id>/` before timing out.

---

## Runtime Configuration

Azure Functions settings override the local `appsettings.json` path used by the CLI helper. The complete setting reference is in [[Azure Function Settings|Azure-Function-Settings]].

Key app settings are deployed by Bicep:

| Setting | Source |
|---------|--------|
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI module output or `azureOpenAiEndpoint` parameter |
| `AZURE_OPENAI_API_KEY` | Key Vault reference to `azure-openai-api-key` |
| `AZURE_OPENAI_DEPLOYMENT` | `azureOpenAiDeployment` parameter |
| `AZURE_DOC_INTELLIGENCE_ENDPOINT` | Document Intelligence module output |
| `AZURE_DOC_INTELLIGENCE_API_KEY` | Key Vault reference to `doc-intelligence-key` |
| `AZURE_STORAGE_ACCOUNT_NAME` | Function storage account |
| `AZURE_STORAGE_INPUT_CONTAINER` | `input` |
| `AZURE_STORAGE_OUTPUT_CONTAINER` | `output` |
| `AZURE_STORAGE_AUDIT_CONTAINER` | `audit` |
| `AZURE_STORAGE_FAILED_CONTAINER` | `failed` |

---

## Security Design

- Runtime secrets are stored in Key Vault and referenced from Function App settings.
- The Function App uses a system-assigned managed identity.
- Storage shared keys are disabled; blob access uses Entra ID.
- Storage containers are private.
- HTTPS is required and FTPS is disabled.
- Minimum TLS version is 1.2.
- Storage encryption at rest is explicitly enabled for blob and file services.
- Key Vault soft delete and purge protection are enabled by the Key Vault module.
- Demo HTTP routes can be IP-restricted with `allowedDemoIpAddresses`.
- Production deployments should add private endpoints and network restrictions for all PaaS services.

### Function Host Keys in Key Vault

Azure Functions host/function keys are encrypted by the platform by default. For production, `storeFunctionHostKeysInKeyVault = true` can store host keys in Key Vault by setting:

- `AzureWebJobsSecretStorageType = keyvault`
- `AzureWebJobsSecretStorageKeyVaultUri = <vault URI>`

Use this only with a per-app production vault or a reviewed isolation design. Azure Functions host-key storage in Key Vault is not scoped per Function App, so multiple Function Apps pointed at the same vault can collide.

---

## HIPAA Cloud Controls

### Encryption At Rest

The Function storage account is deployed as `StorageV2` with Microsoft-managed encryption explicitly enabled for blob and file services. Customer-managed keys for storage can be added later if production key-management requirements call for them.

### Access Logging

Diagnostic settings are enabled for:

| Resource | Categories | Destination |
|----------|------------|-------------|
| Storage blob service | `StorageRead`, `StorageWrite`, `StorageDelete`, `Transaction` metrics | Log Analytics |
| Key Vault | `AuditEvent`, `AzurePolicyEvaluationDetails`, `AllMetrics` | Log Analytics |
| Function App | Application Insights workspace telemetry | Log Analytics |

Use these logs to answer who accessed blobs, who read or changed secrets, when processing failed, and whether PHI-handling paths behaved as expected.

### Data Residency

All deployed resources must use the declared `location` from `infra-setup/main.bicepparam`; current dev is `eastus2`. The app resource group, shared AI resource group, monitoring workspace, storage account, Function App, Document Intelligence resource, and Azure OpenAI resource must remain in the same declared region unless a written exception is approved.

If Azure OpenAI model availability requires a different region, treat that as a data residency decision. Document the target region, model deployment name, reason for exception, and approval before deployment.

### PHI Handling

The demo web flow treats uploaded PDFs as transient source material. It extracts text, applies automated PHI redaction, writes a generated de-identified PDF under an opaque document id, and avoids storing the browser-provided filename. The blob-trigger path sanitizes extracted text again before Azure OpenAI submission and deletes the transient input blob in terminal paths.

Automated redaction is a safeguard, not a guarantee. Demo users must still avoid uploading known PHI unless explicitly authorized.

---

## Monitoring

Application Insights is workspace-based and connected to the Log Analytics workspace created by `function-app.bicep`. Use it for Function invocations, exceptions, traces, and performance. Storage and Key Vault platform diagnostics are also sent to the workspace.

Recommended alerts to add before production:

| Alert | Signal |
|-------|--------|
| Function failures | Failed `process_clinical_document` invocations or exceptions |
| Cold starts / duration | Function duration above baseline |
| Content filter blocks | Failed container marker plus Function trace |
| Key Vault reference failures | App setting reference errors or Key Vault `SecretGet` failures |
| Storage access failures | Blob authorization failures or failed writes |

See [[Troubleshooting]] for operational queries and common fixes.

---

## Cost Notes

Primary variable costs are Document Intelligence pages, Azure OpenAI tokens, Azure Functions execution, storage, and Log Analytics ingestion. Per-chart costs vary by page count and extracted text length. Use the `_full.json` audit artifact for token counts and Function/Application Insights telemetry for duration.

Add Azure budget alerts at 80% and 100% of the monthly budget for production subscriptions. Keep resource tags current for cost attribution.

---

## Resource Tagging

All resources should be tagged at deployment time. Current parameters use:

| Tag | Value |
|-----|-------|
| `project` | `inpatient-summarization` |
| `managedBy` | `bicep` |
| `environment` | `dev` |

Production should add owner, cost center, entity, data classification, and workload tags if required by the landing zone.
