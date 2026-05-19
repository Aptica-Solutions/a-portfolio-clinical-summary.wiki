# Inpatient Clinicals Summarization

> **End-to-end AI automation** — a serverless Azure Function that ingests inpatient discharge PDFs, redacts PHI at the boundary, and produces structured clinical summaries using GPT-4o. Built for production: HIPAA controls, zero-secret Managed Identity auth, full IaC, and a CI/CD pipeline with environment gates.

---

## The Problem It Solves

Clinical case managers were spending significant time manually reading and abstracting inpatient discharge documents before each review. This system eliminates that step: a PDF is uploaded, and within seconds a structured, consistently formatted summary is ready — covering diagnoses, hospital course, medications, labs, and discharge instructions — with no patient identifiers reaching the AI model.

---

## Architecture

```
 Blob upload: input/{filename}.pdf
        │
        ▼  (Azure Function — blob trigger, Consumption plan)
 ┌──────────────────────────────────────────────────────┐
 │                   function_app.py                    │
 │                                                      │
 │  Step 1 — OCR                                        │
 │    Azure AI Document Intelligence                    │
 │    prebuilt-read model → raw extracted text          │
 │                                                      │
 │  Step 2 — PHI Redaction  (hipaa_sanitize.py)         │
 │    SSN, MRN, NPI, names, phone, email, addresses     │
 │    Dates shifted ±7 days from a document-stable seed │
 │    Ages 90+ replaced per HIPAA Safe Harbor           │
 │    Redaction counts written to audit record          │
 │                                                      │
 │  Step 3 — Summarization  (medical_summary.py)        │
 │    Azure OpenAI GPT-4o (gpt-4o-2024-11-20)           │
 │    Hospitalist system prompt, temperature=0.1        │
 │    Structured markdown + RTF output                  │
 └──────────────────────┬───────────────────────────────┘
                        │
       ┌────────────────┼─────────────────┐
       ▼                ▼                 ▼
  output/           audit/            failed/
  {doc-id}/         {doc-id}/         {doc-id}/
  summary.md        full.json         FAILED.txt
  summary.rtf       (tokens, timing,  CONTENT_FILTER_
  demographics.txt   raw response)    BLOCKED.txt
```

**Identity model:** `ManagedIdentityCredential` for all Azure service calls in production. No secrets in app config or code. API key fallback for local development only.

**Document ID:** opaque UUID — original filename is never persisted in output paths.

---

## Documentation

| Page | Audience | Description |
|------|----------|-------------|
| [[Executive Brief\|Executive-Brief]] | Leadership, Evaluators | Production data, cost breakdown, first validated run, and strategic value |
| [[Operational Adoption and Impact\|Operational-Adoption-And-Impact]] | Leadership, Operators | Per-run metrics, first-week production data, cost observability, and rollout approach |
| [[Infrastructure]] | Platform Engineers | Azure architecture, Bicep module map, blob handoff contract, HIPAA controls, monitoring, and cost notes |
| [[Deployment Runbook\|Deployment-Runbook]] | Platform Engineers, Release Owners | Prerequisites, Bicep deployment, Function package deployment, post-deployment verification, smoke test, and rollback |
| [[Azure Function Settings\|Azure-Function-Settings]] | Developers, Platform Engineers | Runtime Function App settings, Key Vault references, platform settings, and demo route access controls |
| [[Troubleshooting]] | Developers, Platform Engineers, Demo Operators | Common symptoms, CLI checks, Function logs, storage checks, Key Vault checks, and Log Analytics queries |
| [[Demo]] | Stakeholders, Evaluators | Web demo checklist, guided upload walkthrough, storage fallback, output reference, and reset steps |

---

## PHI Redaction — `hipaa_sanitize.py`

Redaction runs on extracted text **before** any data leaves the function boundary.

| Category | Method |
|----------|--------|
| SSN, MRN, NPI, CSN, insurance IDs | Labeled regex with context anchors |
| Phone, email, IP address, URL | Pattern matching |
| Street addresses, ZIP codes | Pattern + context matching |
| Patient and provider names | Compiled phrase patterns derived from document context |
| Dates | Shifted ±7 days from a document-stable, seed-deterministic offset — preserves relative timing |
| Ages 90+ | Replaced per HIPAA Safe Harbor §164.514(b)(2) |

Every redaction category is counted and written to the `audit/` JSON alongside tokens, timing, and the raw model response.

---

## Summarization Output

The hospitalist system prompt produces a structured markdown report with these sections, then converts to RTF for direct use in Word-based case management workflows:

```
## Patient Information            ## Key Diagnoses / Problems
## Admission / Discharge Date     ## Hospital Course / Significant Events
## Reason for Admission           ## Daily Hospital Course (one subsection per day)
## Procedures / Surgeries         ## Medications at Discharge
## Discharge Instructions         ## Follow-up Appointments
## Pending Labs / Tests           ## Labs at Discharge
## Condition at Discharge         ## Additional Notes
```

The model is instructed to extract only what is documented — absent fields are written as *"Not specifically documented."* — never fabricated.

---

## Infrastructure (Azure Bicep)

Nine modules orchestrated from a subscription-scoped `main.bicep`. Deploys into pre-existing resource groups (landing zone pattern). Fully idempotent.

| Module | What it provisions |
|--------|--------------------|
| `function-app.bicep` | Function App (Y1 Consumption), Storage, App Insights, Log Analytics |
| `azure-openai.bicep` | Azure OpenAI resource + model deployment with capacity config |
| `document-intelligence.bicep` | Azure AI Document Intelligence (F0/S0) |
| `keyvault.bicep` | Key Vault for runtime secrets |
| `keyvault-access-policy.bicep` | get/list secrets grant scoped to the Function's managed identity |
| `keyvault-diagnostics.bicep` | Key Vault audit logging → Log Analytics |
| `logic-app.bicep` | Optional RPA handoff scaffold (disabled until contract finalized) |

```powershell
az deployment sub create `
  --location eastus2 `
  --template-file infra-setup/main.bicep `
  --parameters infra-setup/main.bicepparam
```

---

## CI/CD

| Workflow | Trigger | Target |
|----------|---------|--------|
| `deploy-function.yml` | Push to `cloud-native` or `develop` (source paths only) | DEV |
| `deploy-function-demo.yml` | Manual `workflow_dispatch` with explicit app name input | DEMO — requires GitHub Environment approval gate |
| `secret-scan.yml` | Every push and PR | gitleaks credential scan |

The DEMO workflow requires a human approval step via GitHub Environments before any package touches the demo infrastructure.

---

## Running Locally

```bash
python -m venv .venv
source .venv/bin/activate      # macOS/Linux
# .venv\Scripts\Activate.ps1   # Windows

pip install -r requirements.txt

# Run the test suite
pytest tests/ -v

# Or start the function host
cp .env.example .env  # fill in your Azure endpoints
func start
```

Drop a PDF into the `input/` blob container via Azure Storage Explorer to trigger a local run.

---

## Key Environment Variables

| Variable | Required | Default | Description |
|----------|----------|---------|-------------|
| `AZURE_OPENAI_ENDPOINT` | Yes | — | Azure OpenAI resource endpoint |
| `AZURE_OPENAI_API_KEY` | Local only | — | API key (Managed Identity used in Azure) |
| `AZURE_OPENAI_DEPLOYMENT` | No | `gpt-4o-2024-11-20` | Model deployment name |
| `AZURE_DOC_INTELLIGENCE_ENDPOINT` | Yes | — | Document Intelligence endpoint |
| `AZURE_DOC_INTELLIGENCE_API_KEY` | Local only | — | API key (Managed Identity used in Azure) |
| `AZURE_STORAGE_ACCOUNT_NAME` | Yes | — | Storage account for output/audit/failed |
| `MODEL_TEMPERATURE` | No | `0.1` | Lower = more deterministic output |
| `LOG_LEVEL` | No | `WARNING` | `DEBUG` / `INFO` / `WARNING` / `ERROR` |

See [[Azure Function Settings\|Azure-Function-Settings]] for the complete reference.
