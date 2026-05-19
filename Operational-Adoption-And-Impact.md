# Operational Adoption and Impact

This page covers how the discharge summarization workflow was adopted, the operational metrics it produces, and the enablement artifacts that support ongoing use.

For the full executive-facing overview including cost breakdown and first-week production data, see [[Executive Brief|Executive-Brief]].

---

## Adoption Artifacts

The platform ships with a complete adoption surface — not just working code:

| Artifact | Audience | Purpose |
|---|---|---|
| [[Executive Brief\|Executive-Brief]] | Leadership, evaluators | Production metrics, cost breakdown, strategic value — one page |
| [[Demo]] | Stakeholders, product owners | Guided script for end-to-end live demonstration (~5 minutes) |
| [[Deployment Runbook\|Deployment-Runbook]] | Platform engineers, release owners | Step-by-step deployment, configuration, and recovery procedures |
| [[Troubleshooting]] | Developers, operators | Symptom-based diagnostics with CLI commands and Log Analytics queries |
| Smoke test procedure | Release owners | Post-deploy validation confirming the pipeline is live and processing |

---

## Operational Metrics

Every run emits a structured audit record to the `audit/` blob container. Metrics captured per run:

| Field | Description |
|---|---|
| `run_timestamp` | UTC timestamp of the run |
| `document_id` | Opaque UUID — original filename never persisted |
| `pdf_page_count` | Pages submitted to Document Intelligence |
| `redaction_counts` | Count by category: SSN, MRN, dates, names, addresses, etc. |
| `model_deployment` | Azure OpenAI deployment name used |
| `model_version` | Model version as returned by the API |
| `prompt_tokens` | Input tokens consumed |
| `completion_tokens` | Output tokens generated |
| `cached_tokens` | Prompt cache hits |
| `total_tokens` | Sum for cost allocation |
| `finish_reason` | `stop`, `length`, `content_filter`, etc. |
| `processing_time_seconds` | Wall-clock time from trigger to output |

---

## First-Week Production Data

Pulled from Azure Cost Management for **April 18–24, 2026** — the solution's first week of active production use:

| Metric | Value |
|---|---:|
| Pages processed | 1,747 |
| Tokens consumed | ~895,530 |
| Document runs | ~100–110 |
| Total Azure cost | $5.46 |
| **Blended cost per document** | **~$0.05** |

See the [[Executive Brief|Executive-Brief]] for the full line-item cost breakdown.

---

## Cost Observability

Cost per document is logged after every run and queryable from Log Analytics. Sample KQL to surface per-run token and timing data:

```kql
traces
| where message has "audit"
| extend doc = parse_json(message)
| project timestamp,
    document_id = tostring(doc.document_id),
    total_tokens = toint(doc.total_tokens),
    processing_time = todouble(doc.processing_time_seconds)
| order by timestamp desc
```

---

## Rollout Approach

The platform was introduced incrementally with operational safeguards at each step:

1. **Infrastructure provisioned** via Bicep IaC — repeatable, reviewable, idempotent
2. **DEMO environment** stood up behind a GitHub Environment approval gate — stakeholder review before any production exposure
3. **Fixture-based validation** — de-identified test documents processed and verified before live patient data
4. **Production access** scoped by IP allowlist and Managed Identity — no shared credentials
5. **Leadership brief delivered** alongside the demo — executives received cost, timing, and control evidence at the same time as the live walkthrough

---

See also: [[Executive Brief|Executive-Brief]], [[Demo]], [[Deployment Runbook|Deployment-Runbook]], [[Troubleshooting]]
