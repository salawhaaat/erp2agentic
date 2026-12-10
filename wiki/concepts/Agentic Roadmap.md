---
title: Agentic Roadmap
type: concept
tags: [concept, roadmap, cash, module4, week11, week12]
description: The company-level three-phase roadmap (Stabilise, Automate, Orchestrate), with the value, cost and risk each phase must carry, and the Sweetgreen version from the Lab 4 team deck.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w11/W11_AgenticRoadmap_StudyNote_v1.md
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w11/W11_AgenticRoadmap_Slides_v2.md
  - id: lab4-brief
    resource: raw/data/markdown/course-weeks/w12/W12_Lab4_Govern_LabBrief_v1.md
  - id: team-lab4-deck
    resource: wiki/project/week12/Lab4-Presentation-Sweetgreen.md
---
# Agentic Roadmap

The company-level plan from Week 11 for moving from a fragmented backbone to an agentic enterprise. It runs in three phases: **Stabilise**, **Automate**, **Orchestrate**. The same three phases are the company-level version of the course arc (integrate, automate, make intelligent, make agentic). Each phase is the precondition for the next, so a company cannot orchestrate agents over a backbone it never stabilised. This is the [[Obliterate Then Automate]] rule applied one level up.

A roadmap is defended in cash. Each phase needs a value stated as cash conversion speed, working-capital efficiency or revenue growth, a cost that includes adoption, and a top risk. Each transition between phases then gets a [[Readiness Gate]] and a [[Stopping Rule]].

## The three phases

| Phase | What the company does | Value (in cash) | Cost (incl. adoption) | Top risk |
|---|---|---|---|---|
| Stabilise | Makes the backbone a reliable single source of truth; control and decision points mapped | Working capital released as rework and reconciliation fall | Foundational, a leadership call funded centrally | Under-investing here, then automating on an unstable backbone |
| Automate | Layers rules-based, then cognitive automation on the stabilised backbone | Cash conversion speeds up as cycle times compress | ROI-driven; each automation carries its own return, and adoption is costed, not just the tool | A "graveyard of broken bots" if scaling is treated as technical rather than organisational |
| Orchestrate | Coordinated agents run whole processes | Revenue growth from a reinvented model the old one could not earn | Part ROI-driven, part early-stage, managed like a venture bet; squeeze the old to fund it | Autonomy outrunning governance |

The Week 11 slides carry the same three columns (value, cost, risk) under the phase names. Fewer than 1% of companies piloting autonomous agents deploy them at scale (Bornet et al. 2025, Ch. 11, as cited in the study note), which is why the top-risk column matters.

## Value in cash

The course sets three cash levers, and a roadmap value column should use one of them:

- **Cash conversion speed:** how much faster cash moves through the business when an agent compresses a cycle.
- **Working-capital efficiency:** how much less cash is trapped in inventory, receivables or rework.
- **Revenue growth:** new revenue the reinvented model earns that the old one could not.

A value column that reads "cost savings" for every phase has not made the board case. The study note's example: "the agent matches invoices, so we cut two roles" is a cost case. "Order-to-cash drops from forty to thirty days" is a cash case, and usually the larger number.

## Horizons

The shape is fixed, the distance is not. Where a company starts sets how long the climb takes. The Week 11 slides show four archetypes on the same three phases: global CPG on SAP about 24 to 36 months, mid-market manufacturer on NetSuite about 18 to 30 months, 50-person services firm on HubSpot about 12 to 24 months, Series-B startup on Stripe about 9 to 18 months.

> [!info]- Investment types by phase (portfolio lens)
> Westerman's portfolio lens, as the study note maps it onto the phases. Naming which kind each initiative is tells the board how to judge it.
>
> - **Foundational:** table stakes without which nothing else scales. Funded centrally by leadership. Most Stabilise work is here. Judging it by unit ROI is how good transformations get starved.
> - **ROI-driven:** project-based, with a clear line to a return. Most Automate work.
> - **Maintenance:** keeps the lights on.
> - **Early-stage innovation:** speculative bets managed like a venture portfolio, where losers are killed early. Part of Orchestrate.
>
> Source: study note, Week 11, citing Westerman et al. (2014), Ch. 10.

## Two cautions

- **Orchestrate is a phase, not a finish line.** The lasting advantage is the operating model that keeps absorbing new technology, not any single agent. See [[Self-Evolving Enterprise]].
- **The roadmap is not a licence to freeze today's business.** The company runs the model it has well while it builds the one it is becoming.

## Sweetgreen version

The team's Lab 4 deck ([[Lab4-Presentation-Sweetgreen]]) sets an 18-month, three-phase roadmap for [[Sweetgreen]] stockout recovery. Its cash targets are refunds avoided per month against a modelled baseline. All figures are preliminary, synthetic-order estimates from the deck (slide S10).

| Phase | Months | Main initiative | Cash target | Budget | Key risk |
|---|---|---|---|---|---|
| Stabilise | 1 to 3 | Connect current inventory to order IDs; establish a baseline | Validate the modelled $440/month refund baseline before estimating improvement | $2,000 | Stale or conflicting stock data |
| Automate | 4 to 9 | Automate stock checks; record consent before changes | $110/month fewer refunds (25% below baseline) | $4,000 | Unsafe changes or missing consent |
| Orchestrate | 10 to 18 | Coordinate inventory checks, recovery and follow-up through one case record | $220/month fewer refunds in total (50%); retained orders measured separately | $6,000 | Duplicate actions or overloaded review queues |

- Total budget $12,000. Phase 3 targets include the Phase 2 benefit.
- Baseline: $20 of refunds across 30 synthetic sample orders, scaled to 660 monthly orders, gives $440/month.
- The $12,000 allowance has no validated return at this scale. Retained-order revenue is a separate, unvalidated sensitivity (10 orders x $15, $150 gross) and should not be added to the refund figures without care to avoid double counting.
- Against the course test: the Automate and Orchestrate targets are refunds avoided, a cash item. The deck does not yet split out conversion speed or working-capital effects separately.

Gate criteria and stop signals for the two transitions are in [[Readiness Gate]].
