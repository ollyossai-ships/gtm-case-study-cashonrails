# Case study: a signal-led outbound system for Cashonrails

A portfolio case study by Olly Ossai. It covers the outbound GTM system I built for [Cashonrails](https://www.cashonrails.com/), payment infrastructure for businesses selling across Africa, between 18 November and 4 December 2026.

- **Landing page:** `index.html` (static, no build step)
- **Whiteboard:** [Miro board, as built](https://miro.com/app/board/uXjVEG4PEpY=/)

## What the system does

1. **Signal.** Clay Find Jobs pulls job posts for payments roles and for country or Africa-regional leaders in Cashonrails' 15 covered markets. 187 posts, at 0 credits.
2. **Qualify.** Free formula checks (title, country, date, exclusions, 90-day cooldown), company enrichment, AI segment classification with a Claygent fallback, and a licence gate for gaming companies.
3. **Route.** Role type times segment gives nine cells, and each cell has its own message angle.
4. **People and emails.** The CFO always, plus the Head of Payments when there is one. A 5-provider email waterfall found 13 emails for the 14 people chosen.
5. **Deliver.** Clay Audiences feed two Clay Sequencer sequences (drafted, waiting for sending inboxes).
6. **Hand off.** A positive reply creates or updates the company and contact in HubSpot. A HubSpot workflow sets MQL, assigns the owner and creates a call task.
7. **Automate.** An n8n workflow takes each send-ready lead from Clay by webhook, scores it, removes duplicates, writes it to the right Google Sheet tab and alerts Slack on any failure.

## What is in this repo

| Path | What it is |
|---|---|
| `index.html` | The case study page |
| `assets/shots/` | Screenshots from the live Clay workspace and n8n. Prospect names, emails and domains are blurred |
| `system/gtm-system-as-built.json` | Spec of the whiteboard: every step, decision and link |
| `system/n8n-clay-to-sheet.json` | The n8n workflow, exported, with credentials, webhook IDs and test data removed |

The working repo (the Context OS with research, ICP, specs and copy) stays private because it holds company material.

## Numbers (live from Clay, 4 December 2026)

| Stage | Count |
|---|---|
| Job posts pulled | 187 |
| Passed job checks | 91 |
| Companies enriched | 44 |
| Companies ready for people | 9 |
| People found, chosen | 34, 14 |
| Work emails found | 13 |
| Ready to contact (sent to n8n, all landed) | 11 |
| Clay credits, whole build | 39.6 |

No emails have been sent yet, so there are no reply or meeting numbers.
