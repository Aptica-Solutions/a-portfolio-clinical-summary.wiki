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

Blended cost per document for that first week: **~$0.05**. The run count was estimated before the counting method used below, so treat this figure as indicative. Total cost of ownership is explicit by design: tokens, infrastructure, and model version are logged after every run. At higher sustained volume, provisioned throughput (PTU) becomes an option for the model side: it replaces per-token billing with a fixed hourly reservation, which lowers unit cost once utilization passes break-even.

### Billed Actuals: July 19 to October 20, 2026

Pulled from Azure Cost Management on 2026-10-20:

| Period | Azure OpenAI | Document Intelligence | Total billed | Avg per day |
|---|---:|---:|---:|---:|
| Jul 19 to Aug 31 | $113.62 | $76.46 | $190.09 | $4.32 |
| Sep 1 to Sep 30 | $68.97 | $44.92 | $113.90 | $3.80 |
| Oct 1 to Oct 20 | $41.63 | $25.59 | $67.23 | $3.36 |
| **93-day total** | **$224.22** | **$146.97** | **$371.22** | **$3.99** |

*Totals include $0.03 of Key Vault charges.*

| Metric | Value |
|---|---:|
| Documents processed | 4,003 |
| Pages processed | 87,187 |
| Model calls (Azure OpenAI) | 4,985 |
| Total billed | $371.22 |
| **Blended cost per document** | **~$0.09** |

Daily spend fell in each period, and the split between summarization (Azure OpenAI) and OCR (Document Intelligence) held steady at roughly 60/40. Documents are counted from Azure Monitor as Document Intelligence analyze calls, one per document submitted; a document reprocessed counts again. Long records are summarized in chunks, which is why model calls run about 1.25 per document.

The first-week figures above were billed to an earlier set of Azure resources; the current resources begin billing on 2026-05-27, so the two windows are not a like-for-like comparison. On the current resources, prompt tokens per page rose about 13% at the 2026-07-08 release that stopped truncating long records: the model now reads every page of a long record, at a modest cost in extraction prompts.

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
