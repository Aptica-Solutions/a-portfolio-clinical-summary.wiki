# Deployment Runbook

> Audience: Platform Engineers, Release Owners
> Purpose: Repeatable infrastructure and Function package deployment steps

---

## Prerequisites

Run from the repository root.

| Requirement | Notes |
|-------------|-------|
| PowerShell 7+ | All project commands use `pwsh` |
| Azure CLI | Must be logged in to the target subscription |
| Bicep CLI | Available through recent Azure CLI versions |
| Python 3.11 | Matches the Function runtime |
| Azure Functions Core Tools v4 | Useful for local trigger validation |
| Contributor access | Required on target resource groups/subscription |
| Key Vault secret access | Required to create or verify runtime secrets |

Confirm the active subscription:

```powershell
az account show --query "{name:name,id:id,tenantId:tenantId}" -o table
```

Validate the Bicep templates before deployment:

```powershell
az bicep build --file infra-setup/main.bicep
az bicep build --file infra-setup/function-app.bicep
az bicep build --file infra-setup/keyvault-access-policy.bicep
az bicep build --file infra-setup/keyvault-diagnostics.bicep
```

---

## 1. Review Parameters

Open `infra-setup/main.bicepparam` and verify:

| Parameter | Check |
|-----------|-------|
| `location` | Declared data residency region |
| `appResourceGroupName` | Target application resource group |
| `sharedResourceGroupName` | Target shared AI resource group |
| `keyVaultResourceGroupName` | Resource group that contains the Key Vault |
| `keyVaultName` | Existing or target Key Vault name |
| `functionAppName` | Globally unique enough for Function host naming |
| `storageAccountName` | Globally unique, lowercase, 3-24 characters |
| `deploymentPrincipalObjectId` | GitHub Actions service principal object ID |
| `azureOpenAiDeployment` | Matches the deployed model name |
| `allowedDemoIpAddresses` | Contains only approved demo runner IPs |
| `storeFunctionHostKeysInKeyVault` | `false` for shared dev vaults; production only with a per-app vault |

Never put API keys, connection strings, or PHI in parameter files.

---

## 2. Ensure Key Vault Secrets Exist

The Function App expects these secrets unless the code is changed to use token-only service auth:

| Secret | Value |
|--------|-------|
| `azure-openai-api-key` | Azure OpenAI key |
| `doc-intelligence-key` | Document Intelligence key |

Set or rotate values with:

```powershell
az keyvault secret set `
  --vault-name <vault-name> `
  --name azure-openai-api-key `
  --value "<value-from-secure-channel>"

az keyvault secret set `
  --vault-name <vault-name> `
  --name doc-intelligence-key `
  --value "<value-from-secure-channel>"
```

Do not paste real secret values into checked-in docs, scripts, logs, or chat transcripts.

---

## 3. Deploy Infrastructure

Deploy the subscription-scoped orchestration:

```powershell
az deployment sub create `
  --location eastus2 `
  --template-file infra-setup/main.bicep `
  --parameters infra-setup/main.bicepparam
```

Capture outputs for verification:

```powershell
az deployment sub show `
  --name main `
  --query properties.outputs `
  -o json
```

If a deployment name other than `main` is used by Azure CLI, list recent deployments:

```powershell
az deployment sub list `
  --query "[?contains(name,'main') || contains(properties.provisioningState,'Succeeded')].[name,properties.provisioningState,timestamp]" `
  -o table
```

---

## 4. Deploy Function Package

Run package deployment from Linux or a Linux CI runner so native wheels match Azure Functions. The repository script is in `infra-setup/`.

```powershell
pwsh -NoProfile -File infra-setup/deploy-function-package.ps1 `
  -ResourceGroupName rg-inpatient-summarization-dev `
  -FunctionAppName funcapp-inptsum-dev `
  -StorageAccountName stinptsumdev
```

The script uploads the private package to `app-packages`, sets `WEBSITE_RUN_FROM_PACKAGE`, and syncs triggers.

Do not use `func azure functionapp publish` or classic zip deploy for this app because storage shared keys are disabled.

---

## 5. Post-Deployment Verification

Verify the Function App is running:

```powershell
az functionapp show `
  --resource-group rg-inpatient-summarization-dev `
  --name funcapp-inptsum-dev `
  --query "{state:state,host:defaultHostName,identity:identity.principalId}" `
  -o table
```

Verify Key Vault references:

```powershell
az functionapp config appsettings list `
  --resource-group rg-inpatient-summarization-dev `
  --name funcapp-inptsum-dev `
  --query "[?contains(name,'AZURE_') || contains(name,'AzureWebJobsStorage')].[name,value]" `
  -o table
```

In the Azure portal, check that `AZURE_OPENAI_API_KEY` and `AZURE_DOC_INTELLIGENCE_API_KEY` do not show `[Reference not resolved]`.

Verify private containers:

```powershell
az storage container list `
  --account-name stinptsumdev `
  --auth-mode login `
  --query "[].name" `
  -o table
```

Expected containers:

- `app-packages`
- `input`
- `output`
- `audit`
- `failed`

---

## 6. Smoke Test

Use only de-identified fixtures from `tests/fixture-library/`.

```powershell
az storage blob upload `
  --account-name stinptsumdev `
  --container-name input `
  --name smoke-test.pdf `
  --file tests/fixture-library/summary_1_cardiac_STEMI.pdf `
  --auth-mode login `
  --overwrite true
```

Wait up to two minutes, then list outputs:

```powershell
az storage blob list `
  --account-name stinptsumdev `
  --container-name output `
  --auth-mode login `
  --query "[].name" `
  -o table
```

Also check the failed container:

```powershell
az storage blob list `
  --account-name stinptsumdev `
  --container-name failed `
  --auth-mode login `
  --query "[].name" `
  -o table
```

Expected result: summary `.md`, summary `.rtf`, demographics `.txt`, and audit `_full.json` appear under an opaque document id.

---

## 7. Rollback

Infrastructure rollback is redeployment of the last known-good Bicep parameter set and package URL.

For Function code rollback:

1. Identify the previous package blob in `app-packages`.
2. Set `WEBSITE_RUN_FROM_PACKAGE` back to that blob URL.
3. Sync Function triggers.
4. Run the smoke test again.

Do not delete deployment packages until a newer package has passed smoke testing and any retention requirement has been met.
