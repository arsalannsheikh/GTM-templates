# Clay + n8n GTM Portfolio

**Arsalan Sheikh** · RevOps · Sales Ops · GTM Engineering

Three small Clay showcase tables plus a live n8n lead router. Built to show how a RevOps / GTM engineer can score accounts, spend enrichment credits only where they matter, and hand a clean routing decision to automation.

| Piece | What it shows | Size |
| --- | --- | --- |
| [01 · Buying Signal Lead Scoring](clay-templates/01_buying_signal_lead_scoring.csv) | Live buying signals, a transparent 0–100 Fit + Intent score from **0-credit formulas**, Tier A/B/C routing, and an n8n-ready JSON payload | 25 companies |
| [02 · AI Research & Personalised Outbound](clay-templates/02_ai_research_personalised_outbound.csv) | Account research, then **conditional credit gating**: outbound drafts are written only for High-priority accounts | 20 accounts |
| [03 · Competitor Intelligence Tracker](clay-templates/03_competitor_intelligence_tracker.csv) | Structured competitor intel (launches/funding, hiring, pricing, complaints) plus a battlecard hook per competitor | 20 competitors |
| [n8n · Buying Signal Lead Router](n8n/clay-buying-signal-lead-router.json) | Receives the Template 1 payload, normalises the score, routes Tier A / B / C, and returns the routing decision as JSON | 7 nodes |

## Architecture

```mermaid
flowchart LR
    A["Clay Table<br/>01_Buying_Signal_Lead_Scoring"] -->|"HTTP API column<br/>POST n8n_webhook_payload"| B["n8n Webhook<br/>POST /webhook/clay-buying-signal-demo"]
    B --> C["Normalize & Validate<br/>score to number, tier_code A/B/C"]
    C --> D{"Route by Tier<br/>Switch on tier_code"}
    D -->|"score >= 70"| E["Tier A — Fast-Track AE<br/>priority: high"]
    D -->|"score 60-69"| F["Tier B — Warm Nurture<br/>priority: medium"]
    D -->|"score < 60"| G["Tier C — Monitor & Log<br/>priority: low"]
    E --> H["Respond to Webhook<br/>Structured JSON response"]
    F --> H
    G --> H
    H -->|"200 OK JSON"| A
```

Clay scores each account with formulas. The `n8n_webhook_payload` column builds a small JSON object per row:

```json
{"company":"Huzzle.com","domain":"huzzle.com","routing_tier":"Tier A - Fast-Track (AE + n8n)","score":"100"}
```

n8n re-derives the tier from the score (so routing logic lives in one place), assigns a route, priority and next step, and returns:

```json
{
  "ok": true,
  "company": "Huzzle.com",
  "domain": "huzzle.com",
  "score": 100,
  "tier_code": "A",
  "route": "Tier A - Fast-Track",
  "priority": "high",
  "next_step": "Assign to AE, post Slack alert, enroll in personalized outbound",
  "received_at": "2026-12-27T13:42:01.392Z"
}
```

Verified live on 27 Dec 2026 with real Template 1 rows: Huzzle.com (100 → A), n8n (60 → B), Computrabajo (30 → C), all HTTP 200.

## Template 1 — ICP Buying Signal & Lead Scoring Engine

- **Source:** Clay Find Companies, mid-market tech companies (51–500 employees) in the UK, Germany and the Netherlands.
- **`buying_signals_ai`** (AI web research): `Hiring GTM/RevOps: Yes/No | Recent Funding 2025-2026: Yes/No | Growth Trigger: … | Source: …`
- **`fit_intent_score`** (formula, 0 credits): base **30**, **+40** if hiring GTM/RevOps, **+30** if recent funding in 2025–2026.
- **`routing_tier`** (formula, 0 credits): **Tier A – Fast-Track (AE + n8n)** at 70+, **Tier B – Warm Nurture** at 60–69, **Tier C – Monitor** below 60.
- **`n8n_webhook_payload`** (formula, 0 credits): JSON with company, domain, routing tier and score.
- **Result:** 25 companies → **9 Tier A / 4 Tier B / 12 Tier C**.

| Signals | Score | Tier |
| --- | ---: | --- |
| Hiring GTM/RevOps + recent funding | 100 | A |
| Hiring GTM/RevOps only | 70 | A |
| Recent funding only | 60 | B |
| Neither | 30 | C |

Because the score, tier and payload are formulas, re-scoring after a signal changes costs nothing.

## Template 2 — AI Account Research & Personalised Outbound Engine

- **`account_research_ai`** (AI web research): `GTM Motion: Sales-Led/Hybrid/Product-Led | Likely RevOps Pain: … | Target Buyer: … | Source: …`
- **`icp_priority`** (formula, 0 credits): **High** when the GTM motion is Hybrid **and** the company has 201–500 employees; otherwise **Standard**.
- **`personalised_outbound_draft`** (AI, **conditionally gated**): runs only when `icp_priority = High`. It writes a subject line, a short email and a LinkedIn note grounded in the research. Nothing is sent.
- **Result:** 20 accounts → **6 High** (drafts written) / **14 Standard** (skipped). The expensive AI step ran on 30% of rows, which is the credit-saving logic worth pointing out in an interview.

## Template 3 — Competitor Intelligence System

- **`competitor_intel_ai`** (AI web research): `Recent Launch/Funding (2025-2026) | Hiring Focus | Pricing | …`
- **`battlecard_hook`** (AI): where the competitor is vulnerable, and how to position against them on a sales call.
- **Result:** 20 competitors, each with a structured intel line and a battlecard hook.

## Repository layout

```
.
├── README.md
├── clay-templates/
│   ├── 01_buying_signal_lead_scoring.csv
│   ├── 02_ai_research_personalised_outbound.csv
│   ├── 03_competitor_intelligence_tracker.csv
│   └── TEMPLATE_BLUEPRINTS.md      # column schema, formulas, import steps
├── n8n/
│   └── clay-buying-signal-lead-router.json
├── samples/
│   └── template01_webhook_payloads_sample.json
└── docs/
    └── Clay_to_n8n_Demo_Setup_Guide.md
```

## Quickstart

### Import the n8n workflow

1. In n8n, open **Workflows → Import from File** (or paste the JSON onto the canvas).
2. Select [`n8n/clay-buying-signal-lead-router.json`](n8n/clay-buying-signal-lead-router.json).
3. Save, then **Activate / Publish** the workflow. The webhook needs no credentials.
4. Test it with a sample payload:

```bash
curl -sS -X POST "https://<your-n8n-host>/webhook/clay-buying-signal-demo" \
  -H "Content-Type: application/json" \
  -d '{"company":"Huzzle.com","domain":"huzzle.com","routing_tier":"Tier A - Fast-Track (AE + n8n)","score":"100"}'
```

More payloads are in [`samples/template01_webhook_payloads_sample.json`](samples/template01_webhook_payloads_sample.json).

### Import the Clay templates

1. In Clay, create a workbook (for example `Portfolio_Templates`).
2. **New table → Import from CSV** and upload one of the files in [`clay-templates/`](clay-templates/).
3. Set the table's **Auto-run** to **Manual** before adding or running any AI column.
4. Rebuild the formula and AI columns from [`clay-templates/TEMPLATE_BLUEPRINTS.md`](clay-templates/TEMPLATE_BLUEPRINTS.md). A CSV import brings the values, not the live formulas or AI prompts.
5. To connect Template 1 to n8n, add an **HTTP API** column: `POST`, your webhook URL, header `Content-Type: application/json`, body `{{n8n_webhook_payload}}`. See [`docs/Clay_to_n8n_Demo_Setup_Guide.md`](docs/Clay_to_n8n_Demo_Setup_Guide.md).

## Live Clay tables

These links open the original tables in the author's Clay workspace and may require access.

- [Portfolio_Templates workbook](https://app.clay.com/workspaces/1458076/workbooks/wb_0tqpflrXwngAt8h3EJ9)
- [01_Buying_Signal_Lead_Scoring](https://app.clay.com/workspaces/1458076/workbooks/wb_0tqpflrXwngAt8h3EJ9/tables/t_0tqpfp6oV3aPzCkQk7b/views/gv_0tqpfp7yZDD6ovJtCE8)
- [02_AI_Research_Personalised_Outbound](https://app.clay.com/workspaces/1458076/workbooks/wb_0tqpflrXwngAt8h3EJ9/tables/t_0tqpga6Akrt2GF9ZgA7)
- [03_Competitor_Intelligence_Tracker](https://app.clay.com/workspaces/1458076/workbooks/wb_0tqpgx043KVaDVcw4hx)

## Notes

- Company data is public firmographic and web-research data exported from Clay. Some AI research cells were shortened in the Clay CSV export.
- The n8n export contains no credentials, API keys or tokens.
- Outbound drafts are generated for review only; nothing is sent.

## Author

**Arsalan Sheikh** — RevOps working student at Personio, MSc IMIS candidate. [GitHub](https://github.com/arsalannsheikh)
