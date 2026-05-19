# Troubleshooting

> Audience: Developers, Platform Engineers, Demo Operators
> Purpose: Common failures, verification commands, and operational checks

---

## Quick Triage

Start with these checks:

```powershell
az functionapp show `
  --resource-group rg-inpatient-summarization-dev `
  --name funcapp-inptsum-dev `
  --query "{state:state,host:defaultHostName}" `
  -o table

az storage blob list `
  --account-name stinptsumdev `
  --container-name failed `
  --auth-mode login `
  --query "[].name" `
  -o table
```

If the Function App is running and the failed container is empty, check whether the upload is still waiting on the blob trigger. Consumption-plan blob triggers can take roughly 30 seconds to start.

---

## Common Symptoms

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| PDF uploaded but no output after two minutes | Function App stopped, trigger not synced, package not loaded, or storage role missing | Start the Function App, rerun package deploy, sync triggers, verify managed identity storage roles |
| Key Vault setting shows `[Reference not resolved]` | Missing secret, disabled secret, missing access policy, or network restriction | Verify secret exists and grant Function managed identity `get` and `list` secret permissions |
| `401` or authorization failure against blob storage | Managed identity lacks data-plane role | Grant Storage Blob Data Contributor on the storage account |
| `DeploymentNotFound` from Azure OpenAI | App setting deployment name does not match Azure OpenAI deployment | Update `AZURE_OPENAI_DEPLOYMENT` or redeploy model with the configured name |
| Document Intelligence `401` | Wrong or unresolved Document Intelligence key | Rotate/update `doc-intelligence-key` and confirm Key Vault reference resolves |
| Document Intelligence `404` | Endpoint points at the wrong resource or region | Verify `AZURE_DOC_INTELLIGENCE_ENDPOINT` in Function App settings |
| Output folder exists but summary is empty or poor quality | OCR returned little text, PDF is blank/password-protected, or source is low quality | Test the PDF manually and inspect audit metadata |
| `_CONTENT_FILTER_BLOCKED.txt` appears | Azure OpenAI content filter blocked the request | Use the failure marker for manual processing; review content and model policy |
| `_FAILED.txt` appears | Unhandled runtime exception | Download the marker, then inspect Function logs and Application Insights |
| Demo upload fails immediately | File is not a PDF, route IP restriction, or sanitization failed | Use a fixture PDF and confirm caller IP is in `allowedDemoIpAddresses` |
| Demo results time out | Processing still running or failed marker exists | Check `output`, `audit`, and `failed` containers for the opaque document id |

---

## Function Logs

Use streaming logs for immediate debugging:

```powershell
az functionapp log tail `
  --resource-group rg-inpatient-summarization-dev `
  --name funcapp-inptsum-dev
```

Use Application Insights / Log Analytics for persisted traces. Replace the resource group and component names if they differ:

```powershell
az monitor app-insights query `
  --app appi-clinical-summary-* `
  --analytics-query "traces | order by timestamp desc | take 50"
```

If the wildcard is not accepted by your shell or Azure CLI version, find the component name first:

```powershell
az resource list `
  --resource-group rg-inpatient-summarization-dev `
  --resource-type Microsoft.Insights/components `
  --query "[].name" `
  -o table
```

---

## Storage Checks

List recent output blobs:

```powershell
az storage blob list `
  --account-name stinptsumdev `
  --container-name output `
  --auth-mode login `
  --num-results 20 `
  --query "[].{name:name,lastModified:properties.lastModified}" `
  -o table
```

List audit artifacts:

```powershell
az storage blob list `
  --account-name stinptsumdev `
  --container-name audit `
  --auth-mode login `
  --num-results 20 `
  --query "[].name" `
  -o table
```

Download a failure marker:

```powershell
az storage blob download `
  --account-name stinptsumdev `
  --container-name failed `
  --name "<opaque-document-id>/<timestamp>_FAILED.txt" `
  --file logs/dev-testing/latest-failure.txt `
  --auth-mode login `
  --overwrite true
```

Do not download or store real PHI in repo folders. Use only de-identified fixtures for local troubleshooting.

---

## Key Vault Checks

Confirm required secrets exist without exposing values:

```powershell
az keyvault secret show `
  --vault-name your-keyvault-name `
  --name azure-openai-api-key `
  --query "{name:name,enabled:attributes.enabled,updated:attributes.updated}" `
  -o table

az keyvault secret show `
  --vault-name your-keyvault-name `
  --name doc-intelligence-key `
  --query "{name:name,enabled:attributes.enabled,updated:attributes.updated}" `
  -o table
```

Check Function identity:

```powershell
az functionapp identity show `
  --resource-group rg-inpatient-summarization-dev `
  --name funcapp-inptsum-dev `
  --query principalId `
  -o tsv
```

---

## Log Analytics Queries

Use these in the Log Analytics workspace connected to Application Insights and diagnostics.

Recent Function exceptions:

```kusto
exceptions
| order by timestamp desc
| take 50
```

Recent traces for clinical processing:

```kusto
traces
| where message has_any ("Blob trigger", "Completed sanitized document", "Failed to process")
| order by timestamp desc
| take 100
```

Storage blob access:

```kusto
StorageBlobLogs
| where OperationName in ("PutBlob", "GetBlob", "DeleteBlob")
| order by TimeGenerated desc
| take 100
```

Key Vault secret access:

```kusto
AzureDiagnostics
| where ResourceProvider == "MICROSOFT.KEYVAULT"
| where OperationName has "Secret"
| order by TimeGenerated desc
| take 100
```

Token usage from audit artifacts is stored in `_full.json` blobs, not automatically parsed into Log Analytics yet.

---

## Manual Recovery

If processing failed for a de-identified test fixture:

1. Download the failed marker from `failed`.
2. Correct the configuration or service issue.
3. Re-upload the fixture PDF to `input`.
4. Confirm new output appears under a new opaque document id/run timestamp.

If processing failed for a real clinical document, follow the approved PHI handling process. Do not move source PDFs into repo folders or local scratch paths unless the location is authorized for PHI.
