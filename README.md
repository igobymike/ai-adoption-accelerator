# BAITEKS AI Adoption Accelerator

**Structured AI adoption for industrial workplaces — where generic demos fail.**

[![Built by BAITEKS](https://img.shields.io/badge/Built%20by-BAITEKS-0066cc)](https://baiteks.com)
[![Status](https://img.shields.io/badge/Status-Active%20Development-brightgreen)]()
[![Stack](https://img.shields.io/badge/Stack-FastAPI%20%7C%20Claude%20API%20%7C%20React-orange)]()

---

## The Problem

AI tools fail to stick in industrial workplaces — not because workers resist them, but because the demos are irrelevant to their job.

Show a maintenance planner a generic "AI can answer questions" demo and they nod politely, go back to their desk, and never open the tool again. Not because they're opposed to it. Because the demo didn't answer anything they actually needed to know.

Meanwhile:
- **Planners spend 2–4 hours writing job plans manually** for work that's been done dozens of times before
- **Schedulers spend 30+ minutes pulling P6 reports** to answer questions that should take 30 seconds
- **Reliability engineers** can't easily access failure patterns buried in SAP work order history
- **Generic AI training** produces certificates, not behavior change

The problem isn't the AI tool. It's the adoption strategy.

---

## The Solution

**Role-specific questions. Engineered wow moments. Structured follow-through.**

The BAITEKS AI Adoption Accelerator gives every person in the room questions tailored to *their exact job* — using real equipment types, real failure modes, real job tasks. Not "what can AI do?" but "generate a job plan for a Flowserve ANSI pump mechanical seal replacement based on our plant history."

When the AI answers that question in 10 seconds instead of 2 hours, the room changes.

---

## How It Works

### 3-Stage Framework: Spark → Embed → Own

**Stage 1 — Spark (the demo session)**
- Pre-session: role-based question generation via Claude API — 10-15 tailored questions per person
- During: 10-min intro, 20-min hands-on with personal question sheet, 10-min group discussion
- Engineered "wow moment": one pre-planned question per session designed to stop the room

**Stage 2 — Embed (weeks 1–4)**
- AI Champion assigned per role group
- Weekly 5-min check-in: "what did you ask it this week?"
- Quick wins library — document every useful answer, share with the team

**Stage 3 — Own (month 2+)**
- Users generating their own questions
- Self-sufficient teams, measurable time savings
- Adoption metrics dashboard

---

## Features

- **Role-based question generator** — enter job title or describe your role, get 12 tailored questions for the specific AI tool being demoed
- **Wow moment engineering** — methodology for identifying the one question that will stop the room at any plant
- **Printable session packets** — one-page question sheets, formatted for print
- **Facilitator guide** — scripts for opening, handling skepticism, handling silence, closing
- **Feedback capture** — post-session form, aggregated into adoption metrics
- **Question banks** — 8 industrial roles × LIAM + P6 Intelligence = 240 curated questions
- **Admin dashboard** (Version B) — adoption tracking by role, department, tool

---

## Architecture

```
User Input (role + tool)
        │
        ▼
FastAPI Backend
        │
        ▼
Claude API (role-aware question generation)
        │
        ▼
Printable Question Sheet (PDF)
        │
        ▼
Demo Session → Feedback Form → Adoption Dashboard
```

---

## Target Users

| Role | What They Care About |
|---|---|
| Maintenance Planner | Job plan generation, historical repair steps, labor estimates |
| Reliability Engineer | Failure patterns, PM optimization, repeat failures |
| Maintenance Supervisor | Crew workload, recurring issues, daily summary |
| Operations Technician | Equipment history, what maintenance is coming |
| HSE | Safety-critical work, permit requirements |
| Plant Manager | KPIs, overdue work, cost variance |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, FastAPI |
| AI / Question Generation | Claude API (Anthropic) |
| Frontend V1 | HTML / CSS / JavaScript (printable sheet) |
| Frontend V2 | React, Microsoft SSO |
| Admin Dashboard | Power BI or React + Chart.js |
| Deployment | PM2, Cloudflare Tunnel |

---

## Build Status

| Phase | What | Status |
|---|---|---|
| 1 | Question generator API (role + tool → 12 questions) | ⬜ Not started |
| 2 | Printable session packet (PDF output) | ⬜ Not started |
| 3 | Feedback form + session summary | ⬜ Not started |
| 4 | Admin adoption dashboard | ⬜ Not started |
| 5 | Question bank expansion + facilitator certification | ⬜ Not started |

---

## Documentation

| Doc | Description |
|---|---|
| [Architecture Spec](docs/ADOPTION-ACCELERATOR.md) | Full 1,099-line architecture and methodology document |
| [Wiki — Adoption Framework](../../wiki/Adoption-Framework) | Spark/Embed/Own model in detail |
| [Wiki — Question Banks](../../wiki/Question-Banks) | Role-specific questions for LIAM + P6 Intelligence |
| [Wiki — Facilitator Guide](../../wiki/Facilitator-Guide) | Step-by-step session execution |
| [Wiki — Wow Moment Engineering](../../wiki/Wow-Moment-Engineering) | How to engineer the moment that drives adoption |

---

## Part of the BAITEKS Ecosystem

```
BAITEKS P6 Intelligence     → Schedule intelligence (Primavera P6)
BAITEKS LIAM                → Maintenance job plan intelligence (SAP PM)
BAITEKS AI Adoption Accelerator → Gets people actually using both ↑
BAITEKS Copilot Memory Layer → Persistent memory across all Copilot agents
```

---

## Author

**Mike Birklett** — [baiteks.com](https://baiteks.com)
Maintenance Scheduler & SAP Expert | 10+ years in industrial operations
MS in Artificial Intelligence — Lewis University (Fall 2026)

*Built by someone who has sat through the generic demos that don't work.*
