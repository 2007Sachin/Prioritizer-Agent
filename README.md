# FeatureFlow AI

Turns raw user feedback into a RICE-scored, prioritized roadmap, so the next thing to build is a ranked list instead of a gut call.

**Live demo:** [prioritizer-agent.vercel.app](https://prioritizer-agent.vercel.app) (runs on sample data)

![Roadmap dashboard](public/screenshots/dashboard.png)

## Problem

Feature requests arrive as free text across forms, chat and support tickets. Sorting them by hand in a spreadsheet is slow, and without a shared scoring model prioritization falls back to whoever argues loudest.

## Approach

Score every request the same way, automatically, the moment it arrives, and put the result where a PM already plans: a value-vs-effort matrix and a status board.

```mermaid
flowchart LR
    A[Feedback form / webhook] --> B[n8n workflow]
    B --> C[Gemini agent<br/>extract feature + category]
    C --> D[RICE scoring<br/>Reach, Impact, Confidence, Effort]
    D --> E[(Supabase<br/>feature_requests)]
    E --> F[React dashboard<br/>matrix + Kanban]
```

1. **Ingest:** a Tally form or API call sends raw feedback to an n8n webhook.
2. **Understand:** a Gemini agent names the feature and tags it (feature, bug, and so on).
3. **Score:** the agent estimates Reach, Impact, Confidence and Effort and computes a RICE score.
4. **Store:** the structured row is written to Supabase.
5. **Decide:** the dashboard plots score against effort and sorts the "New" column by score.

![n8n workflow](public/screenshots/n8n_workflow.png)

## What the dashboard shows

- **Strategy matrix:** RICE score vs. effort. Top-left is quick wins; bottom-right is the work to question.
- **Feature board:** New, Planned and In Progress columns. New items are ordered by RICE score.

![Kanban board](public/screenshots/kanban.png)

## Data model

`feature_requests` (see `setup_db.sql`):

| Column | Type | Notes |
| --- | --- | --- |
| `id` | serial | Primary key |
| `feature_name` | text | Extracted by the agent |
| `final_rice_score` | integer | Computed priority |
| `effort_score` | integer | Agent estimate, 1 to 10 |
| `status` | text | New, Planned, In Progress |
| `category` | text | Feature, UX, Backend, and so on |

![Supabase table](public/screenshots/supabase_grid.png)

## Tech stack

React, Vite, Tailwind CSS, Recharts · Supabase (Postgres) · n8n · Google Gemini

## Run locally

```bash
npm install
cp .env.example .env   # add your Supabase URL and anon key
npm run dev
```

| Variable | Purpose |
| --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon (public) key |

Run `setup_db.sql` in the Supabase SQL editor to create the table with sample rows.

## Product notes

- RICE was chosen over a single "AI priority" number because each input can be inspected and challenged in a review.
- The public demo uses bundled sample data and status changes stay in the browser, so it can be shared without exposing a database.
