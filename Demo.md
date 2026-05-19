# Demo Script — B124 Inpatient Clinicals Summarization

> Audience: Stakeholders, product owners, evaluators
> Purpose: Upload a de-identified clinical PDF and review the generated summary, demographics, and audit trail
> Time: ~5 minutes end-to-end once setup is complete

---

## Section 1 — Pre-Demo Checklist

Complete this section before sharing the demo link.

### 1.1 Azure Resources

| Resource | Current dev name | Check |
|----------|------------------|-------|
| Function App | `funcapp-inptsum-dev` | Overview status is **Running** |
| Storage Account | `stinptsumdev` | Containers exist and are private |
| Document Intelligence | `di-inptsum-dev` | Endpoint reachable; key secret present |
| Azure OpenAI | `aoai-inptsum-dev` | Deployment `gpt-4o-2024-11-20` is **Succeeded** |
| Key Vault | `your-keyvault-name` | `azure-openai-api-key` and `doc-intelligence-key` are present |
| Log Analytics | `law-clinical-summary-*` | Receives Function, Storage, and Key Vault diagnostics |

### 1.2 Function App Settings

Portal -> Function App -> Settings -> Environment variables. Confirm the values below are present and not blank:

| Setting | Expected |
|---------|----------|
| `AZURE_OPENAI_ENDPOINT` | Azure OpenAI endpoint |
| `AZURE_OPENAI_DEPLOYMENT` | `gpt-4o-2024-11-20` |
| `AZURE_OPENAI_API_VERSION` | `2024-12-01-preview` |
| `AZURE_DOC_INTELLIGENCE_ENDPOINT` | Document Intelligence endpoint |
| `AZURE_DOC_INTELLIGENCE_API_VERSION` | `2024-11-30` |
| `AZURE_STORAGE_ACCOUNT_NAME` | `stinptsumdev` |
| `AZURE_STORAGE_INPUT_CONTAINER` | `input` |
| `AZURE_STORAGE_OUTPUT_CONTAINER` | `output` |
| `AZURE_STORAGE_AUDIT_CONTAINER` | `audit` |
| `AZURE_STORAGE_FAILED_CONTAINER` | `failed` |
| `AzureWebJobsStorage__credential` | `managedidentity` |

If a Key Vault reference shows `[Reference not resolved]`, confirm the Function App managed identity is enabled and has `get` and `list` secret access in Key Vault.

### 1.3 Demo Access

The demo UI is served by the Function App at:

```text
https://funcapp-inptsum-dev.azurewebsites.net/api/demo
```

Access is controlled by `allowedDemoIpAddresses` in `infra-setup/main.bicepparam`. Add only approved demo runner IPs in CIDR format, for example `203.0.113.10/32`.

### 1.4 Sample Files

Use only de-identified fixture PDFs from `tests/fixture-library/`:

| File | Scenario |
|------|----------|
| `summary_1_cardiac_STEMI.pdf` | Cardiac STEMI |
| `summary_2_diabetic_DKA.pdf` | Diabetic ketoacidosis |
| `summary_3_postsurgical_hip.pdf` | Post-surgical hip |
| `summary_4_psychiatric_inpatient.pdf` | Psychiatric inpatient stay |
| `summary_5_sepsis_pneumonia.pdf` | Sepsis with pneumonia |

Do not upload known PHI unless the environment and audience are explicitly approved for PHI handling.

---

## Section 2 — Web Demo Walkthrough

### Step 1 — Open the Demo Page

1. Open `https://funcapp-inptsum-dev.azurewebsites.net/api/demo`.
2. Confirm the page loads from an approved network/IP.
3. Read the on-page PHI warning before uploading a file.

Talking point: The web demo is a controlled convenience wrapper around the same blob-triggered pipeline. It de-identifies the uploaded PDF first, stages only the sanitized PDF in `input`, and then displays generated output inline.

### Step 2 — Upload a Fixture PDF

1. Drag a fixture PDF onto the upload area or choose **browse**.
2. Click **Upload & Summarize**.
3. Wait for the upload acknowledgement.

Expected behavior:

- The page reports that the upload was de-identified.
- A redaction count appears.
- The original browser-provided filename is not used as the storage folder name.
- Results usually appear within 60-90 seconds.

Talking point: The first pass extracts text and builds a de-identified PDF. The blob trigger sanitizes extracted text again before submitting it to Azure OpenAI.

### Step 3 — Review Inline Results

When processing completes, the page displays:

| Result | Description |
|--------|-------------|
| Markdown summary | Structured clinical summary rendered inline and available for download |
| RTF summary | Word-compatible summary download |
| Demographics text | Redacted demographics section rendered inline and available for download |

Talking point: Output is deterministic in structure. If a field is not documented, the model is instructed to say so instead of guessing.

### Step 4 — Verify Storage Artifacts

In the Azure portal or CLI, inspect the storage account:

| Container | Expected artifact |
|-----------|-------------------|
| `input` | Transient sanitized input, deleted by terminal Function paths |
| `output` | `<opaque-document-id>/<run_tag>/*_summary.md`, `*_summary.rtf`, `*_demographics.txt` |
| `audit` | `<opaque-document-id>/<run_tag>/*_full.json` |
| `failed` | Empty for a successful run |

The opaque document id should not contain the patient name, MRN, DOB, or original filename.

### Step 5 — Review the Audit Record

Download the `_full.json` file from the `audit` container for the same opaque document id and timestamp.

The audit record includes:

- Run timestamp
- Safe source document id
- PDF extraction metadata
- Sanitization report
- Azure OpenAI deployment/model
- Finish reason
- Prompt, completion, and total token counts

Do not add audit files containing real PHI to the repository.

---

## Section 3 — Storage-Only Fallback Demo

If the web page is unavailable but Azure Storage access is available, demonstrate the underlying handoff directly.

Upload a de-identified fixture:

```powershell
az storage blob upload `
  --account-name stinptsumdev `
  --container-name input `
  --name demo-fixture.pdf `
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

Check failures if output is missing:

```powershell
az storage blob list `
  --account-name stinptsumdev `
  --container-name failed `
  --auth-mode login `
  --query "[].name" `
  -o table
```

---

## Section 4 — Output Reference

### Summary (`_summary.md` / `_summary.rtf`)

Standard sections produced for every document:

```text
## Patient Information
## Admission Date / Discharge Date
## Reason for Admission
## Key Diagnoses / Problems
## Hospital Course / Significant Events
## Daily Hospital Course
## Procedures / Surgeries
## Medications at Discharge
## Discharge Instructions
## Follow-up Appointments
## Pending Labs / Tests
## Labs at Discharge
## Condition at Discharge
## Additional Notes
```

`## Daily Hospital Course` appears when the record contains enough multi-day context.

### Demographics (`_demographics.txt`)

Structured key-value extract:

```text
Name: [patient name or redaction placeholder]
DOB: [date of birth or redaction placeholder] (Age: [age if documented])
MRN: [medical record number or redaction placeholder]
Gender: [gender if documented]
```

### Audit (`_full.json`)

The audit JSON is an operational artifact, not a clinical note. Use it for token accounting, extraction metadata, and compliance review.

---

## Section 5 — Error Path Demo

Optional controlled failure examples:

| Action | Expected result |
|--------|-----------------|
| Upload a non-PDF through storage fallback | Function logs a warning and skips processing |
| Remove caller IP from `allowedDemoIpAddresses` | Demo page/API becomes inaccessible from that network |
| Temporarily point `AZURE_OPENAI_DEPLOYMENT` at a nonexistent deployment in a non-production environment | Failure marker appears under `failed` |

Do not intentionally trigger failures in shared environments during stakeholder demos unless the recovery path is the purpose of the session.

---

## Section 6 — Reset After Demo

- Confirm `failed` is empty or explain any markers created during the demo.
- Delete demo output and audit folders only if retention policy allows it.
- Do not delete `app-packages`.
- No application settings or infrastructure changes are needed between normal demo runs.

For deeper debugging, see [[Troubleshooting]].
