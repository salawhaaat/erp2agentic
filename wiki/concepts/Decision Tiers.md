---
title: Decision Tiers
type: concept
tags: [concept, governance, human-in-the-loop, w13, sweetgreen]
description: The three tiers of decision authority (strategic, tactical, operational), who decides each, and how the Sweetgreen recovery agent maps onto them.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w13/W13_HumanAIPartnership_StudyNote_v1.md
    title: Week 13 study note
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w13/W13_HumanAIPartnership_Slides_v3.md
    title: Week 13 lecture slides
  - id: w13-summary
    resource: wiki/weeks/Week-13-Human-AI-Partnership.md
    title: Week 13 catch-up summary
  - id: final-deck
    resource: wiki/project/week14/Sweetgreen_Dec11_Final_Presentation.pptx
    title: Sweetgreen final deck (Dec 11)
---
# Decision Tiers

**Decision-control allocation** is the tiering of decisions by how much autonomy each one allows. Bornet et al. (2025, Ch. 10) sort decisions into three tiers, shown in the Week 13 study note as Figure 1 and mapped onto the autonomy ladder.[^study-note] The tier a decision sits in is a governance choice, not a technical one. It is the human-in-the-loop boundary first set in Lab 3, and it answers both "what stays human" and "who answers for the machine" ([[Week-13-Human-AI-Partnership]]).

| Tier | Who decides | What the agent does |
|---|---|---|
| Strategic | The human decides | Supports only. Infrequent and high-judgment. |
| Tactical | The human approves before anything executes | Recommends. |
| Operational | The agent, within defined limits | Runs routine, repetitive work and escalates anything unusual. |

Where a decision sits on the ladder decides how far it moves from a person toward a system. At Levels 1 and 2 a person is in the loop by default. At Levels 4 and 5 there is no human in the loop by default, so the company has to place one back on purpose.[^study-note]

## Applied to the Sweetgreen recovery agent

The three cases below are how the team's recovery agent sits on the tiers, per the Week 13 summary and the final deck.[^w13-summary][^final-deck]

| Case | Tier | Who decides |
|---|---|---|
| Customer picks a routine swap from verified options | Operational | The customer approves the swap. Code picks the path, and the agent runs within limits. Consent is saved before any order change. |
| Refund | Tactical | The agent only queues a `PENDING_FINANCE` row. Finance reviews refunds above $15. |
| Allergens, unclear information, unusual cases | Strategic | Staff only. The model never clears an allergen case. |

Two notes. The swap sits at the operational tier because the source places it there, even though the customer's own approval is the controlling step. The $15 threshold is the proposed refund cap in the final deck, so a board should read it as a planning limit, not a measured one.[^final-deck]

## Why the tier matters

The human-in-the-loop boundary goes around any decision that can create a commitment or a liability, because the company answers for what its agent commits it to ([[AI Liability]]). The choice of tier is governance by design, which the team owns and maintains ([[Governance by Policy vs Design]]).

[^study-note]: Week 13 study note, decision-control allocation and Figure 1.
[^w13-summary]: Week 13 catch-up summary, "What it means for our Sweetgreen capstone".
[^final-deck]: Sweetgreen final deck, S8 (decision authority) and S9 (refund cap and consent).
