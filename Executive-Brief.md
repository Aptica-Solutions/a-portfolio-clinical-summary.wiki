# Executive Brief — Discharge Summary Automation

> Aptica Solutions · Intelligent Automation · ECM · Cloud Strategy

---

## What It Does

Any hospital discharge PDF — natively digital, scanned, or a faxed image — converted into a structured clinical summary in seconds. A clinician drops in a PDF; the system returns a formatted summary in Markdown, PDF, and Word-compatible RTF, plus a demographics extract and a full audit record.

**No manual transcription · No browser · No configuration at the document level**

This is what API-first automation looks like when it's built on a hardened framework from day one: observable, cost-transparent, and built to stay reliable as upstream systems change.

---

## Technologies at Work

| Layer | Technology | Why It Matters |
|---|---|---|
| Document Ingestion | Azure AI Document Intelligence `prebuilt-read` | Handles native text, scanned pages, and fax-converted images in a single cloud API call — no local OCR software, no fragile pre-processing step |
| Clinical Intelligence | Azure OpenAI GPT-4o `gpt-4o-2024-11-20` | LLM instructed via a domain-specific hospitalist prompt to extract, structure, and never fabricate clinical data |

---

## Early Usage: What the Data Shows

The solution went live processing real patient records within days of deployment. Figures below are pulled directly from Azure Cost Management for **April 18–24, 2026** — the solution's first week of active production use.

| Metric | Value |
|---|---:|
| Pages processed | 1,747 |
| Tokens consumed | ~895,530 |
| Document runs | ~100–110 |
| Total Azure cost | $5.46 |
| **Blended cost per document** | **~$0.05** |

### Azure Cost Breakdown — April 18–24, 2026

| Service | Meter | Volume | Cost |
|---|---|---:|---:|
| Foundry Tools (Document Intelligence) | S0 Read Pages | 1,747 pages | $2.62 |
| Foundry Models (GPT-4o) | Input tokens | 754,950 | $1.89 |
| Foundry Models (GPT-4o) | Output tokens | 87,588 | $0.88 |
| Foundry Models (GPT-4o) | Cached input tokens | 52,992 | $0.07 |
| **Total — April 18–24, 2026** | | ~895,530 tokens / ~100–110 runs | **$5.46** |

Blended cost per document: **~$0.05** — at the sub-$0.05 target threshold. Total cost of ownership is explicit by design: tokens, infrastructure, and model version are logged after every run. Enterprise PTU (Provisioned Throughput Unit) pricing eliminates per-token charges at scale, driving effective cost toward near-zero as volume grows.

---

## First Validated Production Run

From an 11-page scanned fax PDF — among the hardest input formats:

| Metric | Result |
|---|---|
| Document type | Scanned fax (GFI FaxMaker) — no native text layer |
| Completion status | Full summary, no truncation |
| Response time | ~11–12 seconds end-to-end |
| Clinical complexity | ICU admission, nonconvulsive status epilepticus, multi-substance withdrawal, 5 active consults, complex discharge medication regimen |

The system produced a complete, section-structured summary — diagnoses, hospital course, medications, follow-up, pending labs — from a document that would take a clinician **15–20 minutes** to manually abstract.

---

## Strategic Value

- **Time savings** — Minutes of manual abstraction compressed to ~12 seconds per chart. Fewer human touches; every touch that remains is more valuable.
- **Accuracy guard** — Technical, operational, and subject matter guardrails are at the forefront. Saving costly human touches at the price of confidently incorrect outputs quietly erodes trust and reputational capital. Our systems are designed with that tradeoff in mind.
- **Audit-ready** — Every run produces a timestamped JSON record with token counts, model version, and finish reason. Observable by design, not by afterthought.
- **Cost-transparent** — Cost per document is logged and queryable after every run. No surprise bills. Experiments stay on-budget; production usage stays predictable.
- **Extensible** — System prompt is a configuration field. The same pipeline can be re-targeted to prior auth letters, referral notes, or operative reports without code changes. We put frameworks before solutions.

---

> *"Trust the tools. Verify the results."* Aptica Solutions encourages clients to test assumptions, validate vendor claims, and measure outcomes — not accept marketing at face value. These figures are live production numbers, not projections.

---

*Enterprise discipline for lean teams.*
*Built on Microsoft Azure · Powered by GPT-4o · Deployed via Azure DevOps*

---

See also: [[Operational Adoption and Impact|Operational-Adoption-And-Impact]], [[Demo]], [[Infrastructure]]
