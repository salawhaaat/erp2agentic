---
title: Week 12 - Lab 4, Govern What You Built
type: week-summary
tags: [week-summary, week12, module4, lab4, governance, roadmap]
description: Catch-up summary of Week 12 Lab 4 (Nov 20): assemble the Lab 1 to 3 artifacts and the Week 11 roadmap into one board case, lock the roadmap in cash, put a governance gate on each phase change, and name the through-line.
sources:
  - id: lab-brief
    resource: raw/data/markdown/course-weeks/w12/W12_Lab4_Govern_LabBrief_v1.md
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w12/W12_Lab4_Govern_Slides_v1.md
---
# Week 12: Lab 4, Govern What You Built

Module 4, Friday Nov 20, 2026, 8:00 to 10:30 AM. Milestone 3, Implement: "How do we manage what we built?" Reading: [[W12_Lab4_Govern_LabBrief_v1|lab brief]], [[W12_Lab4_Govern_Slides_v1|lab slides]]. Previous: [[Week-11-Agentic-Roadmap]]. Next: [[Week-13-Human-AI-Partnership]]. No new platform; this is an assembly lab.

## The one-paragraph version

We have four separate pieces: the Lab 1 diagnosis, the Lab 2 automation, the Lab 3 governed agent and the Week 11 roadmap draft. Today checks whether they make one argument or four exhibits stapled together. Then the controls already built (Lab 3 guardrails, kill switch, Week 10 safeguards) move onto the roadmap as **gates**: what must be true before Sweetgreen moves from Stabilise to Automate, and from Automate to Orchestrate. Nothing new gets built. Nothing is graded today, but it's the spine of the Dec 11 presentation and the Dec 14 memo.

## What to bring

Lab 1 map and diagnosis ([[Lab1-Process-Map-Sweetgreen]]), Lab 2 automation and post-mortem ([[Lab2-Automation-Sweetgreen]], [[Lab2-D2-Scenario-Diagram]]), Lab 3 agent and evaluation ([[Lab3-Governed-Recovery-Agent]], [[W10-Breakouts-Sweetgreen]]), the Week 11 roadmap draft, the board deck through S9, and Miro or Lucidchart.

## Session clock

| Time | Block |
|---|---|
| 8:00 | Gate check and recall (no new teaching) |
| 8:15 | The four moves, self-paced |
| 9:10 | Team presentations for feedback (about 10 or 20 min each, format set on the day) |
| 9:50 | Industry partner Rajarshi Das, to 10:30 |

## The four moves

1. **Lay the spine.** Put each piece on its slide: Lab 1 on S5, Lab 2 on S6 to S7, Lab 3 on S8 to S9, roadmap on S10 to S11. You should then see the two holes: §7 (Human-AI Partnership, Week 13) and §1 (executive summary, written last).
2. **Finalize the roadmap** (Board Memo §6). For each of Stabilise, Automate, Orchestrate: one headline move, value in cash (conversion speed, working capital or revenue), one top risk.
3. **Govern the climb.** A gate on each phase change, because each step gives the system more autonomy. Every gate names three things:
   - **Readiness criterion:** what has to be true to move up.
   - **Stopping signal:** the measurable sign to hold or roll back.
   - **Owner:** who makes the call.
4. **Make it cohere.** Check the joints: does the diagnosis set up the automation, the automation the agent, and all three the roadmap? Fix the weakest seam, cut what doesn't earn a slide, and write the **through-line**: one sentence on what the company becomes and the cash it moves.

By 9:10, four things in place: through-line, roadmap, gates, weakest seam (and how you're fixing it).

## A first pass at Sweetgreen's gates

Proposal from our existing work, to check with the team in the lab.

| Gate | Readiness criterion | Stopping signal | Owner |
|---|---|---|---|
| Stabilise to Automate | Menu availability has one live source and a named owner; the D2 freshness gate holds every order when sources disagree ([[Discussion-Forum-1-Post]]) | Mismatch rate between live and cached stock stays above the agreed limit | Ops manager (by design) |
| Automate to Orchestrate | Lab 3 agent runs on a widening share of stockouts with allergen stop, in-stock pick check and refund cap all holding | Customer decline rate or staff reversal rate on path D rises past its threshold; any allergen case reaching the model | Shift lead per case, ops manager per store; kill-switch restart is human only |

Team version: the team's Nov 20 deck ([[Lab4-Presentation-Sweetgreen]]) set different gates, with numbers. Stabilise to Automate needs 100 pilot decisions that reconcile to source records, stale/missing/conflicting data routed to review and an approved freshness limit (owners: integration and operations leads). Automate to Orchestrate needs a four-week pilot with verified consent, stock rechecks and one action per case; stop on any unsafe change, missing consent, repeated action or three staff rejections in 24 hours (owners: operations sponsor, shift lead, finance). The table above is the earlier first pass.

Which parts are policy and which are design: the refund cap and model settings are configured values (policy); the allergen stop's position, the pick check and the case lock are our own rules (design).

## Common pitfalls

- Four exhibits, not one argument. Fix the joints before polishing.
- Re-running Lab 3. The controls exist; place them, don't invent new ones.
- Governance on its own slide. It belongs on the roadmap as its control column.
- Value written as "cost savings". Rewrite as cash.
- A gate with no owner or signal. "We'll move when ready" is not a gate.

## New terms

- **Readiness gate:** the control on a roadmap transition, the criteria that must be true before advancing.
- **Stopping signal:** the measurable sign a phase isn't working, the trigger to hold or roll back.
- **Through-line:** the one sentence the whole case makes. Seed of the executive summary.
- **Governance-by-policy:** a control the platform provides (filter, rate limit, built-in circuit breaker you configure).
- **Governance-by-design:** a control your own framework provides (escalation rule, review step, a threshold your team owns).

## What comes after

See [[Week-14-Final-Presentation]] for the final-day format, grading and readiness checklist. Over Thanksgiving: presentation draft by Nov 30, memo outline by Dec 1. Week 13 covers §7 (Human-AI Partnership, accountability, liability). Final presentations Dec 11, Executive Board Memo due Dec 14. Discussion Forum 3 post was due Nov 19, replies by Nov 23.

## Study questions

1. State the whole board case in one sentence. If you can't, which joint is weakest and why?
2. For the Stabilise-to-Automate gate, name the criterion, stopping signal and owner. Are any of them policy rather than design?
3. Which of the four artifacts is the weakest link, and what would fix it in the next three weeks?
4. A board member wants the value to read "cost savings". Rewrite one phase in cash and explain why the board reads it that way.
