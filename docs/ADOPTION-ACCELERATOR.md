# BAITEKS AI Adoption Accelerator — Architecture & Methodology Specification

**Version:** 1.0
**Date:** 2026-03-06
**Status:** Draft
**Author:** BAITEKS Engineering
**Classification:** Internal / Client-Facing (selectively)

---

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [The Adoption Problem in Industrial Workplaces](#2-the-adoption-problem-in-industrial-workplaces)
3. [The BAITEKS Adoption Framework](#3-the-baiteks-adoption-framework)
4. [Question Generation Engine](#4-question-generation-engine)
5. [Role Taxonomy & Question Templates](#5-role-taxonomy--question-templates)
6. [Version A — MVP Web Form](#6-version-a--mvp-web-form)
7. [Version B — Full Platform](#7-version-b--full-platform)
8. [Data Model](#8-data-model)
9. [Technical Architecture](#9-technical-architecture)
10. [Integration Points](#10-integration-points)
11. [Metrics & Success Criteria](#11-metrics--success-criteria)
12. [Deployment & Rollout Strategy](#12-deployment--rollout-strategy)
13. [Appendices](#13-appendices)

---

## 1. Executive Summary

The BAITEKS AI Adoption Accelerator is a structured methodology and software tool that solves the #1 reason AI deployments fail in industrial workplaces: **the relevance gap between what AI can do and what workers actually need it to do.**

In non-IT industrial environments — chemical plants, refineries, manufacturing facilities — AI adoption does not fail because workers resist technology. It fails because the initial demo is irrelevant to their job. A generic "ask the AI anything" presentation produces polite nodding and zero follow-through. A session where a Maintenance Planner asks the AI about THEIR pump failure history, THEIR backlog prioritization, THEIR specific job plan — that stops the room.

The Adoption Accelerator generates role-specific, tool-specific question sets that engineer that "stop the room" moment. A worker selects their role (or describes it in free text), selects the AI tool being demonstrated (LIAM, P6 Intelligence, or custom), and receives 10–15 tailored questions designed to demonstrate immediate, tangible value during a live demo session.

The tool supports a 3-stage adoption framework — **Spark, Embed, Own** — that takes a workforce from first exposure to self-sustaining AI usage in 8–12 weeks.

**Where it fits:** The Adoption Accelerator is the deployment layer for the BAITEKS AI product suite. P6 Intelligence delivers scheduling intelligence. LIAM delivers maintenance-domain AI. The Accelerator is what makes them stick. It is sold alongside those products as the adoption infrastructure — not optional, but integral to the deployment contract.

---

## 2. The Adoption Problem in Industrial Workplaces

### 2.1 Why AI Fails to Stick in Non-IT Environments

Enterprise AI adoption statistics tell a consistent story: **70–85% of AI pilot projects fail to reach production adoption** (Gartner, McKinsey). In industrial environments specifically, the failure rate is higher and the reasons are different from IT/knowledge-worker contexts.

In a software company, you can deploy an AI coding assistant and measure adoption in days. Developers are comfortable with new tools, they have low switching costs, and the feedback loop is immediate. In a chemical plant or refinery, the dynamics are fundamentally different:

- **Workers are domain experts, not technology adopters.** A Maintenance Planner with 20 years of experience on rotating equipment has deep knowledge that is not easily replaced or augmented. They need to see the AI handle THEIR domain before they trust it.
- **The cost of error is physical, not digital.** Wrong code can be reverted. A wrong maintenance decision can cause a safety incident, an environmental release, or a multi-million-dollar unplanned shutdown. Workers apply a higher trust threshold.
- **Technology decisions are made by committee, not individuals.** A developer can install a VS Code extension on their own. A plant change goes through MOC (Management of Change), procurement, IT security review, and supervisor approval.
- **Training time is scarce and expensive.** Taking a crew off-shift for a training session costs $5,000–$15,000 in loaded labor rates for a single session. There is no tolerance for wasted sessions.
- **The workforce is aging and experienced.** Average age of skilled trades workers in US industrial facilities is 48–55. These are not digital natives, but they are domain masters. The approach must respect their expertise while showing them a new tool.

### 2.2 The Relevance Gap

The most common failure mode is the **generic demo**. A vendor arrives on-site, connects the AI to a projector, and shows pre-built examples:

> "Look, you can ask the AI to summarize a document!"
> "Here's how AI can help with scheduling!"
> "Watch it answer a question about maintenance!"

The audience is polite. They nod. They fill out the feedback form: "Interesting." They go back to their desk and never think about it again.

The relevance gap is the distance between what the demo showed and what the worker actually does for 10 hours a day. If the demo does not address:

- The specific equipment they maintain
- The specific software systems they use (SAP PM, Maximo, P6, Magellan)
- The specific pain points they experience weekly
- The specific decisions they make under pressure

...then the demo is entertainment, not evidence. Entertainment does not drive adoption.

**The Accelerator closes this gap by generating questions that force the AI to perform on the worker's actual domain.** Instead of the vendor controlling the narrative, the worker walks in with a question sheet built around THEIR job. The demo becomes a test, not a show.

### 2.3 The Trust Gap

Industrial workers trust peer validation over vendor claims. This is not cynicism — it is rational. They have seen dozens of technology deployments come and go. The vendors are always enthusiastic. The technology always "can do everything." And then six months later, the software sits unused.

The trust hierarchy in an industrial workplace:

1. **Highest trust:** The senior peer who has done the job for 20 years and says "this actually helped me."
2. **High trust:** The supervisor who has used the tool and can speak to specific results.
3. **Moderate trust:** The site engineer who evaluated the tool technically.
4. **Low trust:** The vendor who is selling the tool.
5. **Lowest trust:** The corporate mandate that says "use this tool."

The Accelerator is designed to manufacture trust event #1. By engineering a demo where the most experienced person in the room asks a hard, domain-specific question and gets a useful answer, you create the single most powerful adoption catalyst available: **unsolicited peer endorsement.**

### 2.4 The Follow-Through Gap

Even when a demo goes well, adoption dies over the weekend. The worker was impressed on Tuesday. By the following Monday, they have 47 work orders, a pump that tripped overnight, and a planner who is out sick. The AI tool is forgotten.

The follow-through gap has three causes:

1. **No clear next action.** The demo ended with "feel free to try it out!" — which is not a next action. Workers need "log in, ask this specific question about your top-priority work order, and tell your supervisor what it said."
2. **No accountability structure.** Nobody is checking whether the worker followed up. There is no 5-minute check-in, no assigned champion, no lightweight tracking.
3. **No visible wins.** If the first useful result is not captured, documented, and shared, it is as if it never happened. The Accelerator's "Quick Wins Library" ensures that every useful AI answer is recorded and broadcast.

### 2.5 Change Management in Industrial Culture

Change management in industrial environments follows specific cultural rules:

- **Hierarchy matters.** If the Maintenance Manager visibly uses the AI tool, the planners will try it. If the Manager dismisses it, nothing will make the planners adopt it. Adoption must be modeled from the top of the maintenance hierarchy, not just mandated.
- **Lead users matter more than training.** A 2-hour training class produces compliance. A respected peer who says "I used this yesterday and it found a failure pattern I missed" produces curiosity. Curiosity converts to usage; compliance does not.
- **Peer validation is the unlock.** The single most predictive variable for industrial technology adoption is whether a peer (not a supervisor, not a vendor) voluntarily endorses the tool in a group setting. The entire Spark session is designed to create this moment.
- **Incremental trust-building beats big-bang rollout.** Industrial workers accept new tools gradually: watch someone else use it → try it with support → try it alone → teach someone else. The 3-stage framework mirrors this natural progression.

### 2.6 Awareness vs. Adoption vs. Embedding

These are three distinct states, often conflated:

| State | Definition | Indicator | Typical Industrial Timeline |
|-------|-----------|-----------|---------------------------|
| **Awareness** | The worker knows the AI tool exists and has a general idea of what it does. | Can name the tool. Has attended a session. | Week 0–1 |
| **Adoption** | The worker has used the AI tool voluntarily at least once to solve a real work problem. | Has logged in independently. Has asked a work-related question. | Week 2–6 |
| **Embedding** | The AI tool is part of the worker's standard workflow. They would notice and complain if it were removed. | Uses the tool multiple times per week without prompting. Has taught a peer. | Month 2–4 |

Most AI deployments declare victory at Awareness. The Accelerator is designed to push through to Embedding.

---

## 3. The BAITEKS Adoption Framework

The adoption framework is a 3-stage model: **Spark → Embed → Own.** Each stage has specific activities, deliverables, roles, and success criteria. The framework is designed for a single site deployment and is repeated per-site in multi-site rollouts.

### 3.1 Stage 1 — Spark (The Demo Session)

**Duration:** 60 minutes
**Participants:** 6–12 workers from the same role group (do not mix roles in a single session)
**Facilitator:** BAITEKS consultant or trained site champion
**Goal:** Create at least one genuine "wow moment" per participant. Identify 1–2 champion users.

#### Pre-Session Prep (1–2 days before)

1. **Role identification.** Confirm the exact roles attending. "Maintenance Planner" is insufficient — specify "Maintenance Planner, rotating equipment, SAP PM, chemical plant." The more specific the role input, the better the generated questions.

2. **Question generation.** Use the Accelerator tool to generate 10–15 questions per role. Each participant receives a printed question sheet (single page, front and back). The sheet includes:
   - Their name and role (personalized header)
   - 10–15 questions organized in three tiers (Easy Wins, Core Value, Stretch)
   - Space next to each question for handwritten notes: "What did the AI say? Was it useful? Score 1–5."
   - A final question at the bottom: "What question do YOU want to ask that isn't on this list?"

3. **Environment setup.** The AI tool (LIAM, P6 Intelligence, etc.) must be configured with relevant plant data BEFORE the session. If the AI cannot answer questions about their specific equipment, the session will backfire. This is non-negotiable.

4. **Facilitator briefing.** The facilitator reviews the generated questions, identifies which 2–3 are most likely to produce a "wow moment," and plans to call on the most respected/senior person in the room to ask one of those questions first.

#### During the Session (60 minutes)

**Minute 0–10: Introduction**
- No slides. No corporate overview. No "AI is transforming industry" preamble.
- Facilitator introduces themselves, explains the format: "You have a question sheet. We're going to ask these questions to the AI, one at a time, and see what it says. Your job is to judge whether the answers are useful for your actual work."
- Set expectations: "Some answers will be great. Some will be wrong. Both are useful information. We're testing this, not selling it."

**Minute 10–40: Hands-On Question Testing**
- Each participant asks 3–5 questions from their sheet. In a group of 8, this yields 24–40 questions across the 30-minute block.
- Facilitator strategy: Start with the most senior/respected person in the room. Have them ask one of the pre-identified "wow moment" questions. If the AI answers well, the room's posture shifts immediately.
- For each question: the participant reads it aloud, the AI responds, the participant scores it on their sheet and provides brief verbal commentary.
- Facilitator captures standout moments: "That's exactly right" or "I've been trying to get that report for six months" — these are gold. Record them.

**Minute 40–55: Round Table**
- Open discussion. Facilitator asks three questions:
  1. "What surprised you?"
  2. "What would you use this for tomorrow morning?"
  3. "What did it get wrong that we should fix?"
- The third question is critical. Acknowledging limitations builds trust. If a worker catches the AI in an error and the facilitator says "Great catch — we'll fix that," the worker now has ownership stake in the tool's improvement.

**Minute 55–60: Next Steps & Feedback Capture**
- Hand out feedback forms (paper or QR code to digital form). Three questions max:
  1. "Would you use this tool in your daily work?" (Yes / Maybe / No)
  2. "What was the most useful thing it did today?" (free text)
  3. "Would you be willing to be an AI Champion for your team?" (Yes / No)
- Announce the follow-up plan: "Your supervisor will check in with you next week. Try asking it one question before then."

#### Post-Session (same day)

1. **Scan/photograph all question sheets.** The handwritten scores are primary data.
2. **Identify champion candidates.** People who scored questions highly AND showed enthusiasm AND are respected by peers. Ideally 1–2 per session.
3. **Log standout moments.** Capture the 3–5 best responses for the Quick Wins Library.
4. **Send a follow-up summary** to the Maintenance Manager / Supervisor within 24 hours: session attendance, average scores, champion candidates, notable moments.

### 3.2 Stage 2 — Embed (Weeks 1–4)

**Goal:** Convert curiosity into habit. Move participants from Awareness to Adoption.

#### Week 1: Momentum

- **Assign AI Champions.** One champion per role group (e.g., one for Planners, one for Reliability Engineers). Champions are volunteers, not appointees. They receive a 30-minute orientation on common questions, the Quick Wins Library, and how to escalate issues.
- **Quick Wins Library launch.** Publish the standout moments from the Spark session. Format: "Question asked → AI answer → Why it was useful." Distribute via email, printed poster in the break room, or intranet post. Physical visibility matters in plant environments.
- **5-minute check-in.** Supervisor or champion asks each participant: "Did you log in this week? What did you ask?" This is not surveillance — it is social reinforcement. The question signals that usage is expected and valued.

#### Week 2: Depth

- **Second question set.** Generate a new set of 5–10 questions per role, slightly more complex than the first set. Distribute to participants. This maintains the structured-question approach while the habit forms.
- **Champion office hours.** AI Champion is available for 30 minutes mid-week. Participants can bring questions, get help logging in, or troubleshoot. This eliminates the "I tried but couldn't figure it out" failure mode.
- **First win showcase.** Champion or supervisor shares one concrete example in the daily standup or toolbox talk: "Planner X used the AI to find a recurring failure pattern on Pump P-201. That's now a PM task. Estimated savings: 4 hours per month."

#### Week 3: Independence

- **Reduce structured questions.** Provide only 3–5 new questions. The rest should come from the participants themselves. Champion collects participant-generated questions and adds them to the library.
- **Complexity increase.** Introduce multi-step workflows: "Ask the AI to draft a job plan, then review it against the OEM manual." This moves from Q&A to workflow integration.
- **Peer teaching.** Champion identifies one participant who is comfortable with the tool and asks them to show one other person how they use it. Peer-to-peer transmission is the strongest adoption vector.

#### Week 4: Handoff

- **Assessment checkpoint.** Review metrics: How many participants logged in independently? How many asked at least 5 questions without prompting? How many generated their own questions?
- **Champion debrief.** 30-minute session with the champion: What worked? What didn't? What questions are people struggling with? What features are missing?
- **Formal transition to Stage 3.** Participants who have not adopted by Week 4 are offered a 1:1 session with the champion. Those who have adopted move to the self-sustaining model.

### 3.3 Stage 3 — Own (Month 2+)

**Goal:** Self-sustaining AI usage without external facilitation. The tool is embedded in daily workflow.

#### Activities

- **Users generating their own questions.** No more externally provided question sheets. Workers ask the AI about whatever they need, when they need it. The question generation engine remains available for onboarding new users or introducing new AI tool features.
- **AI Champion maintains the question library.** The library evolves from curated examples to a living knowledge base: common questions, best prompts for specific tasks, known limitations, workarounds.
- **Monthly metrics review.** Champion or supervisor reviews:
  - Interactions per week (per user and aggregate)
  - Job plans generated or reviewed with AI assistance
  - Time saved (self-reported, validated quarterly)
  - Error/limitation reports submitted
- **Quarterly business review.** BAITEKS and site leadership review:
  - Adoption rate by role
  - Measurable productivity impact
  - Feature requests and roadmap alignment
  - Decision: expand to additional roles, additional tools, or additional sites

#### Success Indicators for Stage 3

- 60%+ of trained users interact with the AI tool at least 3x per week
- At least one user-generated question added to the library per week per role group
- Champion can run onboarding for new hires without BAITEKS support
- Supervisor references AI tool outputs in routine planning/scheduling decisions

---

## 4. Question Generation Engine

The Question Generation Engine is the technical core of the Adoption Accelerator. It transforms a role description and tool selection into a tailored, ordered question set.

### 4.1 Input Specification

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `role` | Enum or Free Text | Yes | The worker's role. Can be selected from a predefined dropdown or entered as free text description. |
| `tool` | Enum | Yes | The AI tool being demoed. Options: LIAM, P6 Intelligence, Custom. |
| `industry` | Enum | Yes | Chemical, Refining, Manufacturing, Power Generation, Mining, Other. |
| `plant_context` | Free Text | No | Additional context: plant name, specific equipment, systems in use (SAP, Maximo, etc.). |
| `experience_level` | Enum | No | Junior (0–3 years), Mid (3–10 years), Senior (10+ years). Adjusts question complexity. |

When `role` is free text, the engine first classifies the description into the closest canonical role (see Section 5), then generates questions using both the canonical role template and any unique aspects of the free-text description.

### 4.2 Processing Pipeline

```
Input → Role Classification → Template Selection → Context Injection →
Question Generation (Claude API) → Quality Filtering → Ordering → Output
```

**Step 1: Role Classification**
If the role is entered as free text, classify it against the canonical role taxonomy (Section 5). Use Claude to parse the description and map it to:
- Primary role (e.g., "Maintenance Planner")
- Specialization (e.g., "rotating equipment," "electrical," "instrumentation")
- Systems used (e.g., "SAP PM," "P6," "Magellan")

**Step 2: Template Selection**
Each canonical role has a base question template — a set of question patterns that reflect the role's core responsibilities, pain points, and decision-making contexts. The template is not a fixed list of questions; it is a structured prompt that guides Claude to generate role-appropriate questions.

**Step 3: Context Injection**
Layer in:
- The specific AI tool's capabilities (what can LIAM do vs. P6 Intelligence?)
- Industry-specific terminology and equipment types
- Any plant-specific context provided by the user
- Experience level adjustments (senior workers get more complex scenarios)

**Step 4: Question Generation**
Call the Claude API with the assembled prompt. The prompt includes:
- Role context and pain points
- Tool capabilities
- Specificity rules (see Section 4.3)
- Output format requirements
- Number of questions per tier

**Step 5: Quality Filtering**
Automated checks on generated questions:
- Reject any question that does not reference a specific equipment type, system, or task
- Reject any question answerable with a simple yes/no
- Reject any question longer than 200 characters (must be speakable in one breath)
- Reject duplicates or near-duplicates

**Step 6: Ordering**
Questions are ordered into three tiers:

| Tier | Count | Purpose | Selection Criteria |
|------|-------|---------|-------------------|
| **Easy Wins** | 3–4 | Build confidence. The AI will answer these well. | Questions about factual lookups, standard procedures, simple data retrieval. |
| **Core Value** | 5–7 | Demonstrate the "wow moment." | Questions about analysis, pattern recognition, recommendations — the AI's unique value. |
| **Stretch** | 2–4 | Test the tool honestly. Some may fail. | Edge cases, complex multi-step scenarios, questions requiring judgment. |

### 4.3 Question Quality Rules

Every generated question MUST satisfy ALL of the following:

1. **Specific, not generic.** "How can AI help with maintenance?" is rejected. "What are the top 3 failure modes for centrifugal pumps in sulfuric acid service?" is accepted.
2. **Answerable in under 30 seconds.** If the AI needs 2 minutes to respond, the demo loses momentum. Questions must be scoped to produce concise answers.
3. **Relevant to the role's daily work.** A question about financial reporting does not belong on a Maintenance Planner's sheet. Every question must map to something the worker does or decides regularly.
4. **Uses the worker's vocabulary.** "Asset lifecycle optimization" is vendor language. "How do I decide when to replace P-201A instead of repairing it again?" is worker language.
5. **References real-world artifacts.** Equipment tags (P-201A), systems (SAP PM transaction IW39), documents (OEM manual, P&ID), and tasks (job planning, backlog screening) ground the question in reality.
6. **Tests a tool capability.** Each question must map to at least one capability of the target AI tool. A question the tool cannot possibly answer wastes demo time.
7. **Progressively challenging.** Easy Wins are simpler than Core Value, which are simpler than Stretch. The ordering builds a narrative: this tool can handle basics → this tool can do things you can't easily do yourself → here's where this tool's limits are.

### 4.4 Example: Generated Question Set

**Role:** Maintenance Planner, Rotating Equipment
**Tool:** LIAM
**Industry:** Chemical Plant

**Easy Wins:**
1. What is the recommended PM interval for a centrifugal pump in sulfuric acid service, API 610 type?
2. List the standard spare parts for a mechanical seal replacement on a single-stage horizontal pump.
3. What safety precautions are required before performing hot work on a pump in a classified area?

**Core Value:**
4. I have a recurring vibration issue on P-201A (centrifugal pump, 100HP, 3560 RPM). What are the most likely root causes, and what diagnostics should I run first?
5. Draft a job plan for replacing the impeller on a multistage centrifugal pump, including labor estimate, required tools, and safety permits.
6. Based on typical failure patterns, should I run P-305B to failure or schedule a preventive overhaul at the next turnaround?
7. Compare the maintenance costs of a packed seal vs. mechanical seal conversion for a high-temperature hydrocarbon pump.
8. What does it mean when bearing temperature trends upward by 15°F over 6 weeks on a constant-speed pump, but vibration readings are stable?

**Stretch:**
9. I have 47 open work orders for rotating equipment. How should I prioritize them if I can only complete 15 this week?
10. Our MTBF on cooling water pumps has dropped from 18 months to 9 months over the past 2 years. What should I investigate?
11. Write a reliability improvement proposal for our pump fleet, including the data I would need to collect and the analysis approach.

### 4.5 Claude API Integration

The question generation uses the Claude API (Anthropic SDK). Key implementation details:

- **Model:** Claude Sonnet 4.6 for production (cost-effective, fast). Claude Opus 4.6 for quality validation during development.
- **System prompt:** Contains role taxonomy, tool capability matrices, and question quality rules. Approximately 2,000–3,000 tokens.
- **User prompt:** Contains the specific role, tool, industry, and context. Approximately 200–500 tokens.
- **Output format:** Structured JSON with question text, tier assignment, capability mapping, and quality scores.
- **Temperature:** 0.7 — enough variation to avoid repetitive outputs across sessions, low enough to maintain quality.
- **Max tokens:** 2,000 — sufficient for 15 questions with metadata.
- **Retry logic:** If quality filtering rejects more than 3 questions, regenerate with adjusted prompt (add "avoid generic language" reinforcement).

---

## 5. Role Taxonomy & Question Templates

### 5.1 Canonical Roles

The following roles are the primary targets for the Adoption Accelerator. Each role has a defined set of pain points, decision contexts, and question patterns.

#### Maintenance Planner

**Core responsibilities:** Work order planning, job plan creation, resource estimation, material procurement coordination, backlog management, scheduling coordination with Operations.

**Primary pain points:**
- Backlog prioritization with incomplete information
- Job plan creation for unfamiliar equipment (the "I've never done this before" problem)
- Estimating labor hours for complex jobs
- Finding the right OEM manual, P&ID, or procedure
- Coordinating with multiple crafts and Operations for execution windows

**Question patterns:**
- "Draft a job plan for [specific task] on [specific equipment]"
- "What spare parts do I need for [specific repair]?"
- "How should I prioritize these [N] work orders given [constraint]?"
- "What's the typical duration for [specific job] with [N] craftspeople?"
- "What safety permits are required for [specific task] in [specific area]?"

#### Reliability Engineer

**Core responsibilities:** Failure analysis, reliability improvement, PM optimization, bad actor identification, turnaround scope development, equipment strategy (repair vs. replace vs. redesign).

**Primary pain points:**
- Root cause analysis with limited data
- Identifying repeat failures across large equipment populations
- Justifying capital projects with reliability data
- Optimizing PM intervals (too frequent = waste, too infrequent = failures)
- Translating reliability analysis into actionable maintenance strategies

**Question patterns:**
- "What are the most common failure modes for [equipment type] in [service]?"
- "Analyze this failure history and identify the root cause pattern"
- "Is the current PM interval for [equipment] optimal based on failure data?"
- "Which equipment in [unit/area] has the highest maintenance cost per unit of output?"
- "Build a business case for replacing [equipment] vs. continued repair"

#### Maintenance Supervisor

**Core responsibilities:** Daily work execution management, crew assignment, safety oversight, schedule compliance, contractor coordination, performance tracking.

**Primary pain points:**
- Too many priorities, not enough people
- Visibility into what's coming next week (schedule look-ahead)
- Tracking crew productivity without micromanaging
- Emergency work disrupting planned schedules
- Ensuring safety compliance during field execution

**Question patterns:**
- "Given my crew of [N] and these [M] work orders, what's the optimal assignment?"
- "What should I focus my crew on today if we have an unexpected callout?"
- "Summarize the safety requirements for all jobs scheduled this week"
- "What's the schedule compliance trend for my area over the past month?"
- "Flag any upcoming work that requires special permits or procedures"

#### Operations Personnel (Operators, Control Room, Shift Supervisors)

**Core responsibilities:** Process monitoring, equipment operation, isolation and permitting for maintenance, turnaround coordination, safety and environmental compliance.

**Primary pain points:**
- Understanding maintenance impact on production
- Preparing equipment for maintenance (isolation, decontamination, permitting)
- Communicating between shifts about ongoing maintenance activities
- Prioritizing which maintenance requests to support when constrained
- Tracking turnaround scope changes and their production impact

**Question patterns:**
- "What's the production impact if we take [equipment] offline for [duration]?"
- "What isolation steps are required to prepare [equipment] for [maintenance activity]?"
- "Summarize all active maintenance activities in [unit] for the incoming night shift"
- "If I can only release one piece of equipment this shift, which has the highest maintenance priority?"
- "What's the current turnaround scope for [unit] and what changed this week?"

#### Maintenance Engineer

**Core responsibilities:** Technical problem-solving, specification development, MOC (Management of Change), equipment modification design, materials of construction selection, vendor technical interface.

**Primary pain points:**
- Specifying replacement equipment or materials
- Evaluating alternative repair methods
- Managing MOC documentation and approvals
- Troubleshooting chronic equipment problems
- Keeping up with code and standard changes (API, ASME, NFPA)

**Question patterns:**
- "What material of construction should I specify for [service conditions]?"
- "Compare [repair option A] vs. [repair option B] for [specific problem]"
- "What API/ASME standards apply to [specific equipment modification]?"
- "Draft an MOC justification for [proposed change]"
- "What has changed in [specific standard] in the last revision that affects our equipment?"

#### HSE (Health, Safety, Environment)

**Core responsibilities:** Permit management, incident investigation, regulatory compliance, safety auditing, risk assessment, training compliance tracking.

**Primary pain points:**
- Incident investigation thoroughness and timeliness
- Permit-to-work system bottlenecks
- Tracking regulatory changes and compliance deadlines
- Contractor safety qualification management
- Leading vs. lagging indicator tracking

**Question patterns:**
- "What are the OSHA PSM requirements for [specific activity]?"
- "Help me structure a root cause investigation for [incident type]"
- "What permits are required for [specific work] in [specific area classification]?"
- "Summarize recent regulatory changes that affect [specific process/area]"
- "What leading indicators should I track for [specific risk category]?"

#### Procurement / Materials Management

**Core responsibilities:** Spare parts management, vendor evaluation, purchase order processing, inventory optimization, emergency procurement, long-lead item tracking.

**Primary pain points:**
- Finding the right part number for obsolete equipment
- Evaluating vendor alternatives when OEM parts are unavailable
- Emergency procurement for critical equipment failures
- Inventory optimization (too much stock = tied capital, too little = downtime)
- Long-lead item tracking for turnarounds

**Question patterns:**
- "What are the cross-reference part numbers for [specific OEM part]?"
- "Which vendors supply [specific part type] with [specific material/rating]?"
- "What's a reasonable lead time for [specific equipment/part]?"
- "Based on failure rates, what should my safety stock level be for [specific spare]?"
- "What materials should I pre-order for the [upcoming turnaround scope]?"

### 5.2 Free-Text Role Handling

When a user enters a free-text role description instead of selecting from the dropdown, the system:

1. Sends the description to Claude for classification
2. Maps it to the closest canonical role (or combination of roles)
3. Extracts any specialization keywords (e.g., "electrical," "I&E," "heavy equipment")
4. Generates questions using the canonical role template, supplemented by specialization-specific questions
5. If the description does not map to any canonical role with >70% confidence, prompts the user to clarify or select from the dropdown

**Example free-text inputs and mappings:**

| Free Text | Mapped Role | Specialization |
|-----------|------------|----------------|
| "I plan maintenance jobs for pumps and compressors in Unit 3" | Maintenance Planner | Rotating Equipment, Unit-specific |
| "I'm the reliability guy for the whole plant" | Reliability Engineer | Plant-wide scope |
| "I run the night shift in the control room" | Operations Personnel | Shift Supervisor, Control Room |
| "I do a bit of everything — planning, supervising, sometimes I'm in the field" | Maintenance Planner + Maintenance Supervisor | Multi-role, blended question set |

---

## 6. Version A — MVP Web Form

### 6.1 Overview

Version A is a single-page web application. No login, no database (beyond session storage), no admin panel. The entire workflow fits on one screen.

**User flow:**
1. Open URL
2. Select or describe role
3. Select AI tool
4. Select industry
5. (Optional) Add plant-specific context
6. Click "Generate Questions"
7. View question set on screen
8. Print or download as PDF

**Target delivery time:** Question generation completes in under 10 seconds.

### 6.2 UI Layout

```
┌─────────────────────────────────────────────────────────┐
│  BAITEKS AI ADOPTION ACCELERATOR                        │
│  Generate Your Demo Question Sheet                      │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  Your Role:    [Dropdown ▼] or [Describe your role...] │
│                                                         │
│  AI Tool:      [LIAM ▼]                                │
│                                                         │
│  Industry:     [Chemical ▼]                            │
│                                                         │
│  Plant Context (optional):                              │
│  [We use SAP PM, mostly rotating equipment in Unit 3...]│
│                                                         │
│  [  Generate Questions  ]                               │
│                                                         │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  YOUR DEMO QUESTION SHEET                               │
│  Role: Maintenance Planner — Rotating Equipment         │
│  Tool: LIAM    Industry: Chemical                       │
│  Date: 2026-03-06                                       │
│                                                         │
│  ── EASY WINS ──────────────────────────────────────    │
│  1. [Question text]                         Score: ___  │
│  2. [Question text]                         Score: ___  │
│  3. [Question text]                         Score: ___  │
│                                                         │
│  ── CORE VALUE ─────────────────────────────────────    │
│  4. [Question text]                         Score: ___  │
│  5. [Question text]                         Score: ___  │
│  ...                                                    │
│                                                         │
│  ── STRETCH ────────────────────────────────────────    │
│  12. [Question text]                        Score: ___  │
│  ...                                                    │
│                                                         │
│  YOUR QUESTION: ___________________________________     │
│                                                         │
│  [ Print ] [ Download PDF ]                             │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

### 6.3 Tech Stack (Version A)

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Frontend | Next.js (React) | Fast to build, SSR for initial load, familiar ecosystem |
| Styling | Tailwind CSS | Rapid prototyping, consistent design, print-friendly utilities |
| AI Backend | Claude API (Anthropic SDK) | Question generation via server-side API route |
| PDF Generation | @react-pdf/renderer or browser print CSS | Clean, printable output |
| Hosting | Vercel | Zero-config deployment, free tier sufficient for MVP |
| State | React useState / useReducer | No external state management needed |

### 6.4 API Route Design

Single API endpoint:

```
POST /api/generate-questions
```

**Request body:**
```json
{
  "role": "maintenance_planner",
  "roleDescription": "I plan maintenance for rotating equipment in Unit 3",
  "tool": "liam",
  "industry": "chemical",
  "plantContext": "SAP PM, 200+ centrifugal pumps, sulfuric acid and caustic service",
  "experienceLevel": "senior"
}
```

**Response body:**
```json
{
  "sessionId": "uuid-v4",
  "generatedAt": "2026-03-06T14:30:00Z",
  "role": {
    "canonical": "Maintenance Planner",
    "specialization": "Rotating Equipment",
    "mappedFrom": "I plan maintenance for rotating equipment in Unit 3"
  },
  "tool": "LIAM",
  "industry": "Chemical",
  "questions": [
    {
      "id": 1,
      "tier": "easy_win",
      "text": "What is the recommended PM interval for a centrifugal pump in sulfuric acid service?",
      "capability": "knowledge_retrieval",
      "estimatedAnswerTime": "15s"
    },
    ...
  ]
}
```

### 6.5 Print/PDF Formatting

The printed question sheet must:
- Fit on a single page (front and back) at US Letter or A4 size
- Use a clean, professional layout with BAITEKS branding
- Include score fields (1–5 scale) next to each question
- Include a "Notes" area for handwritten comments
- Include a "Your Own Question" blank field at the bottom
- Include the date, role, tool, and industry as a header
- Use 11pt minimum font size (readability in industrial settings — bright lights, safety glasses)

---

## 7. Version B — Full Platform

### 7.1 Overview

Version B extends the MVP into a complete adoption management platform. It adds user accounts, session management, feedback capture, admin dashboards, and multi-site support.

### 7.2 Additional Features (Beyond Version A)

#### Pre-Session Management
- **Session scheduling.** Create a Spark session with date, time, location, facilitator, and participant list.
- **Question set review.** Facilitator can preview, edit, and approve generated questions before the session.
- **Participant packets.** Generate personalized question sheets for all participants in a session, bundled as a single PDF for printing.
- **Facilitator guide.** Auto-generated briefing document: participant roles, pre-identified wow-moment questions, session flow checklist.

#### Post-Session Feedback
- **Digital feedback form.** QR code on the printed question sheet links to a mobile-friendly feedback form.
- **Score capture.** Participants enter their scores for each question (1–5). Notes are optional text fields.
- **Champion identification.** System flags participants who scored 4+ on average AND answered "yes" to the champion question.
- **Session summary report.** Auto-generated after all feedback is submitted: average scores by question tier, standout moments, champion candidates, facilitator notes.

#### Admin Dashboard
- **Adoption metrics.** Track adoption stage (Spark / Embed / Own) per participant, per role group, per site.
- **Usage trends.** Weekly interaction counts, question volume, active users vs. trained users.
- **Quick Wins Library.** Centralized, searchable repository of successful AI interactions. Filterable by role, tool, and site.
- **Multi-site rollout tracker.** Gantt-style view of deployment progress across sites.
- **ROI calculator.** Estimated time saved, cost avoided, and productivity gains based on self-reported and system-measured data.

#### Multi-Tool Support
- Tool capability profiles for LIAM, P6 Intelligence, and custom tools
- Question generation adapts to the selected tool's specific capabilities
- Cross-tool comparison: "Which tool should I use for this type of question?"

### 7.3 Tech Stack (Version B)

| Component | Technology | Rationale |
|-----------|-----------|-----------|
| Frontend | Next.js (React) | Carry forward from Version A |
| Styling | Tailwind CSS | Carry forward from Version A |
| Backend | Next.js API routes + tRPC | Type-safe API layer, server-side validation |
| Database | PostgreSQL (via Supabase or Neon) | Relational data, strong querying, proven at scale |
| ORM | Drizzle ORM | Type-safe, lightweight, good DX |
| Auth | Supabase Auth or NextAuth.js | Role-based access (admin, facilitator, participant) |
| AI Backend | Claude API (Anthropic SDK) | Carry forward from Version A |
| PDF Generation | @react-pdf/renderer | Server-side PDF generation for participant packets |
| File Storage | Supabase Storage or S3 | Scanned question sheets, session documents |
| Hosting | Vercel (frontend) + Supabase (backend) | Managed infrastructure, minimal ops |
| Analytics | PostHog or Plausible | Usage tracking, adoption metrics |

### 7.4 User Roles (Version B)

| Role | Permissions |
|------|------------|
| **System Admin** | Full access. Manage sites, users, tools, and system configuration. |
| **Site Admin** | Manage sessions, participants, and reports for their assigned site(s). |
| **Facilitator** | Create sessions, generate questions, review feedback, manage Quick Wins Library. |
| **Participant** | View their question sheets, submit feedback, view Quick Wins Library. |
| **Observer** | Read-only access to dashboards and reports (for corporate leadership). |

---

## 8. Data Model

### 8.1 Core Entities

```
┌──────────────┐     ┌──────────────┐     ┌──────────────────┐
│    Site       │     │   Session    │     │   Participant    │
│──────────────│     │──────────────│     │──────────────────│
│ id           │──┐  │ id           │──┐  │ id               │
│ name         │  └─>│ site_id      │  └─>│ session_id       │
│ industry     │     │ date         │     │ user_id          │
│ location     │     │ facilitator  │     │ role             │
│ systems[]    │     │ tool         │     │ role_description │
│ created_at   │     │ status       │     │ question_set_id  │
└──────────────┘     │ notes        │     │ champion_flag    │
                     └──────────────┘     └──────────────────┘

┌──────────────────┐     ┌──────────────────┐
│  QuestionSet     │     │   Feedback       │
│──────────────────│     │──────────────────│
│ id               │──┐  │ id               │
│ participant_id   │  │  │ question_set_id  │
│ role             │  └─>│ question_id      │
│ tool             │     │ score (1-5)      │
│ industry         │     │ notes            │
│ plant_context    │     │ submitted_at     │
│ questions[]      │     └──────────────────┘
│ generated_at     │
└──────────────────┘

┌──────────────────┐     ┌──────────────────┐
│  QuickWin        │     │   User           │
│──────────────────│     │──────────────────│
│ id               │     │ id               │
│ session_id       │     │ email            │
│ question_text    │     │ name             │
│ ai_response      │     │ role             │
│ why_useful       │     │ site_id          │
│ submitted_by     │     │ system_role      │
│ created_at       │     │ created_at       │
└──────────────────┘     └──────────────────┘
```

### 8.2 Question Schema (JSON)

Each question in a `QuestionSet.questions[]` array:

```json
{
  "id": 1,
  "tier": "easy_win | core_value | stretch",
  "text": "Question text here",
  "capability": "knowledge_retrieval | analysis | generation | comparison",
  "estimatedAnswerTime": "15s",
  "score": null,
  "notes": null,
  "asked": false
}
```

---

## 9. Technical Architecture

### 9.1 Version A Architecture

```
┌──────────────────────────────────────┐
│            Browser (Client)          │
│                                      │
│  Next.js React App                   │
│  ┌──────────┐  ┌──────────────────┐ │
│  │ Form UI  │  │ Question Display │ │
│  │          │  │ + Print/PDF      │ │
│  └────┬─────┘  └────────▲─────────┘ │
│       │                 │            │
└───────┼─────────────────┼────────────┘
        │ POST            │ JSON
        ▼                 │
┌───────────────────────────────────────┐
│      Next.js API Route (Server)      │
│                                      │
│  /api/generate-questions             │
│  ┌─────────────────────────────────┐ │
│  │ 1. Validate input               │ │
│  │ 2. Classify role (if free text) │ │
│  │ 3. Build prompt                 │ │
│  │ 4. Call Claude API              │ │
│  │ 5. Parse + filter questions     │ │
│  │ 6. Return JSON                  │ │
│  └─────────────┬───────────────────┘ │
│                │                     │
└────────────────┼─────────────────────┘
                 │
                 ▼
┌────────────────────────┐
│    Claude API          │
│    (Anthropic)         │
└────────────────────────┘
```

### 9.2 Version B Architecture

```
┌──────────────────────────────────────────────────┐
│                  Browser (Client)                │
│                                                  │
│  Next.js React App                               │
│  ┌────────┐ ┌──────────┐ ┌────────┐ ┌────────┐ │
│  │Sessions│ │Questions │ │Feedback│ │ Admin  │ │
│  │  Mgmt  │ │Generator │ │ Forms  │ │Dashboard│ │
│  └───┬────┘ └────┬─────┘ └───┬────┘ └───┬────┘ │
│      │           │            │           │      │
└──────┼───────────┼────────────┼───────────┼──────┘
       │           │            │           │
       └───────────┴──────┬─────┴───────────┘
                          │ tRPC
                          ▼
┌─────────────────────────────────────────────────┐
│           Next.js API Layer (Server)            │
│                                                 │
│  ┌───────────┐ ┌──────────┐ ┌───────────────┐ │
│  │ Session   │ │ Question │ │  Feedback     │ │
│  │ Routes    │ │ Engine   │ │  Routes       │ │
│  └─────┬─────┘ └────┬─────┘ └──────┬────────┘ │
│        │            │               │           │
│  ┌─────▼────────────▼───────────────▼────────┐ │
│  │              Drizzle ORM                   │ │
│  └─────────────────┬─────────────────────────┘ │
│                    │                            │
└────────────────────┼────────────────────────────┘
                     │
          ┌──────────┼──────────┐
          ▼          ▼          ▼
   ┌──────────┐ ┌────────┐ ┌────────────┐
   │PostgreSQL│ │Claude  │ │ Supabase   │
   │(Supabase)│ │  API   │ │  Storage   │
   └──────────┘ └────────┘ └────────────┘
```

### 9.3 Key Technical Decisions

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Framework | Next.js (App Router) | Full-stack in one framework, React ecosystem, Vercel deployment |
| Styling | Tailwind CSS | Utility-first, print-friendly, fast iteration |
| API Layer | tRPC (Version B) | End-to-end type safety, reduces boilerplate |
| Database | PostgreSQL | Relational data fits well, strong ecosystem, Supabase provides hosting + auth |
| ORM | Drizzle | Lightweight, type-safe, SQL-like syntax, good migration story |
| AI | Claude API (Anthropic SDK) | Best reasoning quality for question generation, structured output support |
| Auth | Supabase Auth | Integrated with database, supports email + SSO, role-based access |
| Deployment | Vercel + Supabase | Managed, scalable, minimal DevOps burden |

### 9.4 Security Considerations

- **API key management.** Anthropic API key stored server-side only (environment variable). Never exposed to the client.
- **Rate limiting.** Version A: 10 requests per IP per hour. Version B: per-user rate limiting based on role.
- **Input validation.** All user inputs sanitized server-side before being injected into Claude prompts. Prevent prompt injection by structuring Claude calls with clear system/user prompt separation.
- **Data privacy.** No PII collected in Version A. Version B: email and name stored with encryption at rest. No plant-specific data stored beyond session context (which is ephemeral in Version A, user-controlled in Version B).
- **Authentication.** Version A: none required. Version B: Supabase Auth with email + password, optional SSO integration for enterprise clients.

---

## 10. Integration Points

### 10.1 BAITEKS Ecosystem

| Product | Integration | Priority |
|---------|------------|----------|
| **LIAM** | Question generation uses LIAM capability profile. Quick Wins Library can ingest LIAM interaction logs. | High — primary demo target |
| **P6 Intelligence** | Question generation uses P6I capability profile. Scheduling-specific question templates. | High — primary demo target |
| **BAITEKS Portal** | SSO, user management, site configuration shared with BAITEKS customer portal. | Medium — Version B |

### 10.2 External Systems

| System | Integration Type | Purpose |
|--------|-----------------|---------|
| **SAP PM / Maximo / CMMS** | Read-only data reference | Populate question context with real equipment tags, work order counts, failure history references |
| **Primavera P6** | Read-only data reference | Scheduling context for Operations and Planning roles |
| **Microsoft 365 / Google Workspace** | Calendar, email | Session scheduling, invitation management, feedback reminders |
| **PDF** | Export | Printable question sheets, session reports, facilitator guides |

### 10.3 Future Integrations

- **LMS (Learning Management System):** Track AI training completion alongside existing safety and compliance training.
- **Power BI / Tableau:** Export adoption metrics for corporate dashboard integration.
- **Slack / Teams:** Champion check-in reminders, Quick Win notifications.

---

## 11. Metrics & Success Criteria

### 11.1 Spark Session Metrics

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Session attendance rate | >90% of invited participants attend | Headcount vs. invite list |
| Average question score | >3.5 / 5.0 across all questions | Feedback form scores |
| "Would you use this?" — Yes rate | >60% | Feedback form |
| Champion volunteers per session | ≥1 | Feedback form |
| Wow-moment identification | ≥2 per session | Facilitator notes |

### 11.2 Embed Phase Metrics (Weeks 1–4)

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Weekly active users | >50% of Spark participants | Login/interaction tracking |
| Questions asked per user per week | ≥3 | System logs |
| Quick Wins Library entries | ≥5 per site per week | Library submission count |
| Champion check-in completion | 100% weekly | Champion self-report |
| Participant-generated questions | ≥1 per user by Week 3 | Library submissions |

### 11.3 Own Phase Metrics (Month 2+)

| Metric | Target | Measurement Method |
|--------|--------|-------------------|
| Weekly active users | >60% of trained users | Login/interaction tracking |
| Self-reported time saved | >30 min/user/week | Monthly survey |
| Job plans generated with AI | >20% of total job plans | CMMS cross-reference |
| New user onboarding by champion | ≥1 new user per quarter | System tracking |
| Feature requests submitted | ≥2 per site per quarter | Feedback channel |

### 11.4 Business Impact Metrics (Quarterly)

| Metric | Calculation | Target |
|--------|------------|--------|
| Planning efficiency improvement | Time per job plan: before vs. after | >15% reduction |
| Backlog reduction | Open work orders: before vs. after | >10% reduction |
| Unplanned downtime reduction | Attributed to AI-identified failure patterns | >5% reduction |
| Adoption ROI | (Time saved × loaded labor rate) / subscription cost | >3:1 within 6 months |

---

## 12. Deployment & Rollout Strategy

### 12.1 Version A Rollout (MVP)

**Timeline:** 2–3 weeks from development start to production.

| Week | Milestone |
|------|-----------|
| Week 1 | Core UI, Claude API integration, question generation working end-to-end |
| Week 2 | Print/PDF output, quality filtering, role taxonomy complete |
| Week 3 | Testing with 3 internal role simulations, deployment to Vercel, client demo |

**Launch criteria:**
- Question generation produces valid output for all 7 canonical roles
- Print output is clean, legible, and fits on one page
- API response time < 10 seconds for 95th percentile
- Basic input validation prevents empty/malicious submissions

### 12.2 Version B Rollout

**Timeline:** 6–8 weeks from Version A completion.

| Phase | Duration | Scope |
|-------|----------|-------|
| Phase 1 | 2 weeks | Auth, database, session management, feedback forms |
| Phase 2 | 2 weeks | Admin dashboard, adoption metrics, Quick Wins Library |
| Phase 3 | 2 weeks | Multi-site support, facilitator tools, participant packets |
| Phase 4 | 2 weeks | Integration testing, client pilot, documentation |

### 12.3 Client Deployment Playbook

For each new client site:

1. **Pre-engagement (1 week before).** Site Admin creates the site in the platform. Configures industry, systems, and equipment context. Identifies role groups and session schedule.

2. **Question generation (2–3 days before).** Facilitator generates and reviews question sets for each role group. Prints participant packets.

3. **Spark sessions (1–2 days).** Run one session per role group. 6–12 participants per session. Capture feedback immediately.

4. **Embed phase (4 weeks).** Champion assigned. Weekly check-ins. Quick Wins Library populated. Second question set generated at Week 2.

5. **Own transition (Month 2).** Handoff to site champion. Quarterly reviews scheduled. Success metrics baseline established.

6. **Ongoing support.** BAITEKS monitors adoption metrics remotely. Quarterly business review. Feature requests fed into product roadmap.

---

## 13. Appendices

### Appendix A: Facilitator Session Script

**Before the session:**
- Arrive 15 minutes early. Ensure the AI tool is loaded, responsive, and connected to relevant data.
- Print question sheets. One per participant plus 2 spares.
- Test 2–3 questions yourself to verify the tool is responding correctly today.

**Opening (2 minutes):**
> "Thanks for being here. Today we're going to test an AI tool that's designed to help with [your specific role]. You each have a question sheet with questions tailored to your job. We're going to ask these questions one at a time and see how the AI responds. Your job is to be the expert — judge whether the answers are useful, accurate, and relevant. Some answers will be great. Some might be off. Both are useful feedback."

**Question round (30 minutes):**
> "Let's start with [most senior/respected person]. [Name], would you pick one of the questions from the Easy Wins section and read it out?"

After each question:
> "[Name], how would you score that? 1 is useless, 5 is exactly what you needed."

If the AI gives a great answer:
> "Nice. [Name], would that save you time in your daily work?"

If the AI gives a poor answer:
> "Good to know. That's the kind of feedback that helps us improve the tool. [Name], what would the right answer have been?"

**Round table (15 minutes):**
> "Let's open it up. Three questions: What surprised you? What would you use tomorrow? What did it get wrong?"

**Close (5 minutes):**
> "Fill out the feedback form — it's three questions, takes one minute. If you're interested in being an AI Champion for your team, check the box. We'll follow up next week. Thanks for your time."

### Appendix B: Champion Orientation Checklist

- [ ] Understands the 3-stage adoption framework (Spark → Embed → Own)
- [ ] Can log into the AI tool independently
- [ ] Has asked at least 10 questions and can demonstrate the tool to a peer
- [ ] Has access to the Quick Wins Library and knows how to add entries
- [ ] Knows the weekly check-in process (who to ask, what to ask, where to log it)
- [ ] Has the facilitator's contact info for escalation
- [ ] Understands they are a volunteer, not an IT support role

### Appendix C: Feedback Form Template

**Post-Session Feedback (3 questions)**

1. Would you use this AI tool in your daily work?
   - [ ] Yes, definitely
   - [ ] Maybe, with improvements
   - [ ] No

2. What was the most useful thing the AI did during today's session?
   _____________________________________________________________

3. Would you be willing to be an AI Champion for your team?
   - [ ] Yes
   - [ ] No

### Appendix D: Quick Wins Library Entry Template

| Field | Content |
|-------|---------|
| **Date** | 2026-03-06 |
| **Role** | Maintenance Planner |
| **Site** | Plant A |
| **Question Asked** | "What are the top 3 failure modes for centrifugal pumps in H2SO4 service?" |
| **AI Response Summary** | Listed mechanical seal failure, bearing degradation, and impeller erosion with failure frequencies and recommended PM actions. |
| **Why It Was Useful** | "I was about to plan a PM for P-201A and wasn't sure what to include. This gave me the scope in 15 seconds instead of 30 minutes searching the OEM manual." |
| **Time Saved** | 30 minutes |
| **Submitted By** | [Name] |

### Appendix E: ROI Calculation Model

**Inputs:**
- Number of trained users (N)
- Average loaded labor rate (R) — typically $75–$120/hr for skilled trades
- Average time saved per user per week (T) — conservatively 30 min
- Subscription cost per site per year (C)

**Calculation:**
```
Annual time saved = N × T × 50 weeks
Annual cost saved = Annual time saved × R
ROI = Annual cost saved / C

Example:
  N = 20 users
  T = 0.5 hours/week
  R = $90/hour
  C = $50,000/year

  Annual time saved = 20 × 0.5 × 50 = 500 hours
  Annual cost saved = 500 × $90 = $45,000
  ROI = $45,000 / $50,000 = 0.9:1 (on time savings alone)

  Note: This excludes value from avoided failures, improved
  planning quality, and reduced unplanned downtime — which
  typically 2-3x the time-savings value.
```

### Appendix F: Glossary

| Term | Definition |
|------|-----------|
| **AI Champion** | A volunteer peer who serves as the primary point of contact for AI tool usage within their role group. Not IT support — a domain expert who happens to be comfortable with the tool. |
| **Adoption Stage** | One of three phases: Spark (first exposure), Embed (habit formation), Own (self-sustaining usage). |
| **Canonical Role** | One of the 7 predefined roles in the system's taxonomy: Maintenance Planner, Reliability Engineer, Maintenance Supervisor, Operations Personnel, Maintenance Engineer, HSE, Procurement. |
| **Easy Win** | A question designed to produce a confident, correct AI response. Used to build trust at the start of a demo session. |
| **Core Value** | A question that demonstrates the AI's unique analytical or generative capabilities — the "wow moment" candidate. |
| **Stretch** | A challenging question that may exceed the AI's current capabilities. Used to honestly test and set expectations. |
| **Quick Wins Library** | A shared repository of successful AI interactions, documented with the question, response, and business value. Used to maintain momentum and onboard new users. |
| **Question Set** | The 10–15 tailored questions generated for a specific role, tool, and industry combination. |
| **Relevance Gap** | The distance between a generic AI demo and what a worker actually needs. The primary failure mode the Accelerator is designed to close. |
| **Spark Session** | A 60-minute structured demo session where workers test the AI tool using their personalized question sheets. |
| **MOC** | Management of Change — a formal process required in process industries before modifying equipment, procedures, or systems. |
| **CMMS** | Computerized Maintenance Management System — the primary software platform for managing maintenance work (e.g., SAP PM, Maximo, Magellan). |
| **P&ID** | Piping and Instrumentation Diagram — engineering drawing showing process equipment and interconnections. |
| **OEM** | Original Equipment Manufacturer — the company that built the equipment. OEM manuals are primary reference documents for maintenance. |
| **Loaded labor rate** | The full cost of an employee hour, including wages, benefits, overhead, and administrative costs. Typically 1.5–2x the base hourly wage. |

---

*End of document. Version 1.0 — 2026-03-06.*
