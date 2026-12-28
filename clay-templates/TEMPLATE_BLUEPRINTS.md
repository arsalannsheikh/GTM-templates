# Clay Template Blueprints

Column-by-column schema, scoring logic, gating logic and import steps for the three portfolio templates.

A CSV import into Clay brings in the **values**. Formula expressions and AI prompts are not stored in a CSV, so rebuild them with the definitions below. The formulas here were checked against every exported row (25/25 for Template 1, 20/20 for Template 2).

General rules when rebuilding:

- Keep each table's **Auto-run** on **Manual**.
- Test any AI column on 5 rows before running the full table.
- Formula columns cost 0 credits.

---

## 01 · Buying Signal Lead Scoring

File: [`01_buying_signal_lead_scoring.csv`](01_buying_signal_lead_scoring.csv) · 25 rows · Live table: [01_Buying_Signal_Lead_Scoring](https://app.clay.com/workspaces/1458076/workbooks/wb_0tqpflrXwngAt8h3EJ9/tables/t_0tqpfp6oV3aPzCkQk7b/views/gv_0tqpfp7yZDD6ovJtCE8)

**Source:** Clay Find Companies — mid-market tech companies, UK / Germany / Netherlands.

| Column | Type | What it holds |
| --- | --- | --- |
| `Name` | Text | Company name |
| `Domain` | URL | Company domain (1 row is blank) |
| `Description` | Text | Company description |
| `Industry` | Text | Industry |
| `Size` | Text | Employee band (51–200, 201–500) |
| `Type` | Text | Company type |
| `City`, `State or Province`, `Country` | Text | HQ location |
| `LinkedIn URL` | URL | Company LinkedIn page |
| `buying_signals_ai` | AI web research | `Hiring GTM/RevOps: Yes/No \| Recent Funding 2025-2026: Yes/No \| Growth Trigger: … \| Source: …` |
| `fit_intent_score` | Formula (0 credits) | 0–100 Fit + Intent score |
| `routing_tier` | Formula (0 credits) | Tier A / Tier B / Tier C label |
| `n8n_webhook_payload` | Formula (0 credits) | JSON payload for the n8n webhook |

### Scoring logic (`fit_intent_score`)

| Component | Points |
| --- | ---: |
| Base (ICP company in the source list) | 30 |
| `buying_signals_ai` contains `Hiring GTM/RevOps: Yes` | +40 |
| `buying_signals_ai` contains `Recent Funding 2025-2026: Yes` | +30 |

Clay formula:

```js
30
+ ({{buying_signals_ai}}.includes("Hiring GTM/RevOps: Yes") ? 40 : 0)
+ ({{buying_signals_ai}}.includes("Recent Funding 2025-2026: Yes") ? 30 : 0)
```

### Routing logic (`routing_tier`)

```js
Number({{fit_intent_score}}) >= 70 ? "Tier A - Fast-Track (AE + n8n)"
: Number({{fit_intent_score}}) >= 60 ? "Tier B - Warm Nurture"
: "Tier C - Monitor"
```

| Score | Tier | Rows |
| ---: | --- | ---: |
| 100 | Tier A - Fast-Track (AE + n8n) | 3 |
| 70 | Tier A - Fast-Track (AE + n8n) | 6 |
| 60 | Tier B - Warm Nurture | 4 |
| 30 | Tier C - Monitor | 12 |

Total: **9 Tier A / 4 Tier B / 12 Tier C**.

### Webhook payload (`n8n_webhook_payload`)

```js
JSON.stringify({
  company: {{Name}},
  domain: {{Domain}},
  routing_tier: {{routing_tier}},
  score: String({{fit_intent_score}})
})
```

Example: `{"company":"Huzzle.com","domain":"huzzle.com","routing_tier":"Tier A - Fast-Track (AE + n8n)","score":"100"}`

### Connect to n8n

Add an **HTTP API** column: method `POST`, endpoint = your n8n production webhook URL (path `clay-buying-signal-demo`), header `Content-Type: application/json`, body `{{n8n_webhook_payload}}`, Auto-run off. Run one row first. Full steps: [`../docs/Clay_to_n8n_Demo_Setup_Guide.md`](../docs/Clay_to_n8n_Demo_Setup_Guide.md).

---

## 02 · AI Research & Personalised Outbound

File: [`02_ai_research_personalised_outbound.csv`](02_ai_research_personalised_outbound.csv) · 20 rows · Live table: [02_AI_Research_Personalised_Outbound](https://app.clay.com/workspaces/1458076/workbooks/wb_0tqpflrXwngAt8h3EJ9/tables/t_0tqpga6Akrt2GF9ZgA7)

**Source:** Clay Find Companies — mid-market software and finance companies, UK / US / Netherlands.

| Column | Type | What it holds |
| --- | --- | --- |
| `Name`, `Domain`, `Description`, `Industry`, `Size`, `Type`, `City`, `State or Province`, `Country`, `LinkedIn URL` | Text / URL | Firmographics from Find Companies |
| `account_research_ai` | AI web research | `GTM Motion: Sales-Led/Hybrid/Product-Led \| Likely RevOps Pain: … \| Target Buyer: … \| Source: …` |
| `icp_priority` | Formula (0 credits) | `High` or `Standard` |
| `personalised_outbound_draft` | AI, conditionally gated | Subject line, short email and LinkedIn note. Filled only for `High` rows |

### Priority logic (`icp_priority`)

```js
({{account_research_ai}}.includes("GTM Motion: Hybrid") && {{Size}} === "201-500")
  ? "High"
  : "Standard"
```

### Conditional credit gating (`personalised_outbound_draft`)

Set the AI column's **run condition** (only run if) to:

```js
{{icp_priority}} === "High"
```

Result: **6 High** accounts got a draft, **14 Standard** accounts were skipped, so the drafting step ran on 6 of 20 rows (30%). Drafts are for review only; nothing is sent.

---

## 03 · Competitor Intelligence Tracker

File: [`03_competitor_intelligence_tracker.csv`](03_competitor_intelligence_tracker.csv) · 20 rows · Live table: [03_Competitor_Intelligence_Tracker](https://app.clay.com/workspaces/1458076/workbooks/wb_0tqpflrXwngAt8h3EJ9/tables/t_0tqpgx043KVaDVcw4hx/views/gv_0tqpgx1x5NEMNYggMet)

**Source:** Clay Find Companies — mid-market software companies, US / UK / Germany.

| Column | Type | What it holds |
| --- | --- | --- |
| `Name`, `Domain`, `Description`, `Industry`, `Size`, `Type`, `City`, `State or Province`, `Country`, `LinkedIn URL` | Text / URL | Firmographics from Find Companies |
| `competitor_intel_ai` | AI web research | `Recent Launch/Funding (2025-2026): … \| Hiring Focus: … \| Pricing: … \| …` |
| `battlecard_hook` | AI | Where the competitor is vulnerable, and how to position against them on a sales call |

Result: 20/20 competitors have both intel and a battlecard hook.

---

## Import steps (each CSV)

1. In Clay, open or create a workbook, e.g. **Portfolio_Templates**.
2. Click **+ New** → **Import from CSV** (or create an empty table and use **Import**).
3. Upload the CSV. Keep the first row as headers.
4. Open the table settings and set **Auto-run** to **Manual**.
5. Rename or drop the first column if it only holds the Find Companies search label (it is empty in all three files).
6. Recreate the formula columns above as **Formula** columns, and the AI columns as **Use AI / web research** columns with the output formats shown.
7. For Template 2, add the run condition on `personalised_outbound_draft` before running it.
8. For Template 1, add the HTTP API column to send `n8n_webhook_payload` to n8n.
9. Run AI columns on 5 rows first, check the output, then run the rest.
