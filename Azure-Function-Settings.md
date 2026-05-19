# Azure Function Settings

> Audience: Developers, Platform Engineers
> Purpose: Runtime configuration reference for the Azure Functions deployment

---

## Configuration Model

The Azure Function does not read `appsettings.json` at runtime. `function_app.py` builds its configuration from Function App environment variables in `_build_config()`.

The local CLI helper `medical_summary.py` still supports `appsettings.json` for developer and legacy executable workflows. In Azure, Function App settings override that path entirely.

---

## Required Settings

| Setting | Required | Source | Notes |
|---------|----------|--------|-------|
| `AZURE_OPENAI_ENDPOINT` | Yes | Bicep parameter/module output | Example: `https://<resource>.openai.azure.com/` or Cognitive Services endpoint for the deployed Azure OpenAI resource |
| `AZURE_OPENAI_API_KEY` | Yes for current runtime | Key Vault reference | Resolved from `azure-openai-api-key` by default |
| `AZURE_DOC_INTELLIGENCE_ENDPOINT` | Yes | Document Intelligence module output | Example: `https://<resource>.cognitiveservices.azure.com/` |
| `AZURE_DOC_INTELLIGENCE_API_KEY` | Yes for current runtime | Key Vault reference | Resolved from `doc-intelligence-key` by default |
| `AZURE_STORAGE_ACCOUNT_NAME` | Yes | Function storage account | Used to create a managed-identity `BlobServiceClient` |
| `AZURE_STORAGE_OUTPUT_CONTAINER` | Yes | Bicep output | Usually `output` |
| `AZURE_STORAGE_AUDIT_CONTAINER` | Yes | Bicep output | Usually `audit` |
| `AZURE_STORAGE_FAILED_CONTAINER` | Yes | Bicep output | Usually `failed` |

---

## Optional Settings

| Setting | Default | Notes |
|---------|---------|-------|
| `AZURE_STORAGE_INPUT_CONTAINER` | `input` | Source container for transient PDF uploads |
| `AZURE_OPENAI_DEPLOYMENT` | `gpt-4o-2024-11-20` | Must match the Azure OpenAI deployment name |
| `AZURE_OPENAI_API_VERSION` | `2024-12-01-preview` | Passed to the OpenAI client |
| `AZURE_DOC_INTELLIGENCE_API_VERSION` | `2024-11-30` | Passed to Document Intelligence |
| `MODEL_MAX_CHARS` | `100000` | Extracted text is truncated to this many characters before model submission |
| `MODEL_MAX_TOKENS` | `4096` | Maximum model output tokens |
| `MODEL_TEMPERATURE` | `0.1` | Low temperature keeps output more deterministic |
| `LOG_LEVEL` | `WARNING` | Supports standard Python levels such as `DEBUG`, `INFO`, `WARNING`, and `ERROR` |
| `AZURE_KEY_VAULT_URL` | Empty | Deployed for operator visibility; current Function code receives resolved secrets through app settings |

---

## Platform Settings

These settings are deployed by `infra-setup/function-app.bicep` and should not be edited manually unless debugging a deployment:

| Setting | Expected value |
|---------|----------------|
| `FUNCTIONS_EXTENSION_VERSION` | `~4` |
| `FUNCTIONS_WORKER_RUNTIME` | `python` |
| `AzureWebJobsFeatureFlags` | `EnableWorkerIndexing` |
| `WEBSITE_RUN_FROM_PACKAGE_BLOB_MI_RESOURCE_ID` | `SystemAssigned` |
| `AzureWebJobsStorage__credential` | `managedidentity` |
| `AzureWebJobsStorage__accountName` | Function storage account name |
| `AzureWebJobsStorage__blobServiceUri` | Blob service URI |
| `AzureWebJobsStorage__queueServiceUri` | Queue service URI |
| `AzureWebJobsStorage__tableServiceUri` | Table service URI |
| `APPLICATIONINSIGHTS_CONNECTION_STRING` | Workspace-based Application Insights connection string |
| `APPLICATIONINSIGHTS_AUTHENTICATION_STRING` | `Authorization=AAD` |

When `storeFunctionHostKeysInKeyVault = true`, Bicep also adds:

| Setting | Expected value |
|---------|----------------|
| `AzureWebJobsSecretStorageType` | `keyvault` |
| `AzureWebJobsSecretStorageKeyVaultUri` | Target Key Vault URI |

Use host-key storage in Key Vault only with a per-app vault or a reviewed isolation design.

---

## Key Vault References

Bicep writes the API-key settings as Key Vault references:

```text
@Microsoft.KeyVault(VaultName=<keyVaultName>;SecretName=azure-openai-api-key)
@Microsoft.KeyVault(VaultName=<keyVaultName>;SecretName=doc-intelligence-key)
```

If the portal shows `[Reference not resolved]`, check:

- The secret exists and is enabled.
- The Function App system-assigned managed identity is on.
- The Key Vault access policy grants `get` and `list` secrets to the Function App identity.
- The vault firewall or private endpoint allows the Function App path used by this environment.

---

## Demo Route Access

`allowedDemoIpAddresses` in `infra-setup/main.bicepparam` controls access to `/api/demo/*` through Function App IP restrictions. Use CIDR notation such as `203.0.113.10/32`.

Keep demo routes restricted in shared environments. They are intended for controlled demonstrations, not public intake.
