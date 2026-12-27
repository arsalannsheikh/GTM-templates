# Clay → n8n Demo Setup Guide
## Template 1: Buying Signal Lead Scoring

Use this for a live interview demo. Clay Template 1 scores ICP companies, builds a JSON payload in `n8n_webhook_payload`, and POSTs it to n8n. n8n routes the row by score and returns the routing decision as JSON.

## Live workflow

- **Workflow:** Clay Portfolio Demo — Buying Signal Lead Router
- **Workflow ID:** `MtyCIuXQ98PztfZl`
- **Editor:** https://editor.arsalansheikh.com/workflow/MtyCIuXQ98PztfZl
- **Status:** Published (production webhook activated)
- **Production webhook:** `POST https://hook.arsalansheikh.com/webhook/clay-buying-signal-demo`

The editor host is behind Cloudflare Access. The webhook host `hook.arsalansheikh.com` is the public production endpoint and accepted the smoke tests without an extra login.

### What the workflow does

1. **Webhook Trigger** — `POST`, path `clay-buying-signal-demo`, responds through the Respond to Webhook node.
2. **Normalize & Validate Payload** — reads the JSON body (object or stringified JSON), converts `score` to a number, sets `tier_code`:
   - `A` if score >= 70
   - `B` if score >= 60
   - `C` otherwise
   - adds `received_at` (ISO timestamp)
3. **Route by Tier** — Switch on `tier_code` into A, B, or C.
4. **Tier Set nodes**
   - **Tier A — Fast-Track AE:** `route = "Tier A - Fast-Track"`, `priority = "high"`, `next_step = "Assign to AE, post Slack alert, enroll in personalized outbound"`
   - **Tier B — Warm Nurture:** `route = "Tier B - Warm Nurture"`, `priority = "medium"`, `next_step = "Enroll in automated nurture sequence and monitor hiring signals"`
   - **Tier C — Monitor & Log:** `route = "Tier C - Monitor"`, `priority = "low"`, `next_step = "Log to CRM watchlist; re-score on next signal trigger"`
5. **Return Routing Decision** — HTTP 200 JSON:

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

## Clay HTTP API column

On table [01_Buying_Signal_Lead_Scoring](https://app.clay.com/workspaces/1458076/workbooks/wb_0tqpflrXwngAt8h3EJ9/tables/t_0tqpfp6oV3aPzCkQk7b/views/gv_0tqpfp7yZDD6ovJtCE8):

1. Add a column → **HTTP API** (or Enrichments → HTTP API).
2. Set:
   - **Method:** `POST`
   - **Endpoint:** `https://hook.arsalansheikh.com/webhook/clay-buying-signal-demo`
   - **Headers:** `Content-Type: application/json`
   - **Body:** `{{n8n_webhook_payload}}`
3. Keep **Auto-run OFF** (Manual). Run one row first, then the rows you want to show.
4. The response lands back in that HTTP API column, so the table shows n8n's `tier_code`, `route`, `priority`, and `next_step`.

This column was not added from here, so the Clay table itself was not changed. Add it manually before the interview if you want the response stored in Clay. The curl tests below already prove the webhook.

## Copy-paste smoke tests

These three payloads are real rows from Template 1.

**Tier A — Huzzle.com (score 100)**

```bash
curl -sS -X POST "https://hook.arsalansheikh.com/webhook/clay-buying-signal-demo" \
  -H "Content-Type: application/json" \
  -d '{"company":"Huzzle.com","domain":"huzzle.com","routing_tier":"Tier A - Fast-Track (AE + n8n)","score":"100"}'
```

Expected: HTTP 200, `tier_code: "A"`, `route: "Tier A - Fast-Track"`, `priority: "high"`.

**Tier B — n8n (score 60)**

```bash
curl -sS -X POST "https://hook.arsalansheikh.com/webhook/clay-buying-signal-demo" \
  -H "Content-Type: application/json" \
  -d '{"company":"n8n","domain":"n8n.io","routing_tier":"Tier B - Warm Nurture","score":"60"}'
```

Expected: HTTP 200, `tier_code: "B"`, `route: "Tier B - Warm Nurture"`, `priority: "medium"`.

**Tier C — Computrabajo (score 30)**

```bash
curl -sS -X POST "https://hook.arsalansheikh.com/webhook/clay-buying-signal-demo" \
  -H "Content-Type: application/json" \
  -d '{"company":"Computrabajo","domain":"computrabajo.com","routing_tier":"Tier C - Monitor","score":"30"}'
```

Expected: HTTP 200, `tier_code: "C"`, `route: "Tier C - Monitor"`, `priority: "low"`.

### Verified results (27 Dec 2026, 14:42 Berlin time)

| Company | Score sent | HTTP | tier_code | route | priority |
|---|---:|---:|---|---|---|
| Huzzle.com | 100 | 200 | A | Tier A - Fast-Track | high |
| n8n | 60 | 200 | B | Tier B - Warm Nurture | medium |
| Computrabajo | 30 | 200 | C | Tier C - Monitor | low |

Scores arrived as strings (`"100"`, `"60"`, `"30"`) and were returned as numbers.

## 60-second interview demo

1. Open [01_Buying_Signal_Lead_Scoring](https://app.clay.com/workspaces/1458076/workbooks/wb_0tqpflrXwngAt8h3EJ9/tables/t_0tqpfp6oV3aPzCkQk7b/views/gv_0tqpfp7yZDD6ovJtCE8). Point at `buying_signals_ai`: Clay researched hiring / funding / growth signals.
2. Point at `fit_intent_score` and `routing_tier`: both are formulas, so scoring costs 0 credits. The table has 25 companies: 9 Tier A, 4 Tier B, 12 Tier C.
3. Point at `n8n_webhook_payload`: each row is a small JSON object with company, domain, routing tier, and score.
4. Run the HTTP API column on one Tier A row (Huzzle.com), or paste the Tier A curl. n8n receives the POST.
5. Open the n8n execution (or show the JSON response). The Switch sends score 100 to **Tier A — Fast-Track AE**.
6. Show the response back in Clay (or in the terminal): `tier_code: A`, `priority: high`, and the AE next step. Repeat with n8n (Tier B) and Computrabajo (Tier C) if there is time.

Sample payloads for all 25 rows: `template01_webhook_payloads_sample.json` in the same Drive folder.
