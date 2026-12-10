---
title: Multi-Agent Safeguards
type: concept
tags: [concept, agents, governance, safeguards, week10, module3]
description: The four standing safeguard families for an autonomous agent (transaction management, ethics and compliance, safety controls, privacy protection), when each carries the load, and how the Sweetgreen recovery agent applies them.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_StudyNote_v1.md
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_LN_Slides_v1.md
---
# Multi-Agent Safeguards

Bornet et al. (2025, Ch. 11): an autonomous agent needs a standing set of safeguards, not one-off checks. Bornet's framework has four families. The course adopts it whole as the governance spine of Board Memo §5. Introduced in [[Week-10-Multi-Agent-Systems-and-Checkpoint]].

## Why an autonomous agent needs them

Three properties make a Level 3 agent powerful and dangerous in the same way. It acts on high-level, often vague goals. It reaches into the world (databases, email, orders, physical systems). It runs without supervision, long after the conditions that justified it have changed. Each property is a governance exposure. Bornet's cases show agents that did their job and missed the world around it: the 2010 Flash Crash, Air Canada's chatbot promising a fare policy the airline did not have, and an inventory agent that kept reordering phased-out stock.

## The four families

| Family | What it includes | When it carries the load |
|---|---|---|
| Transaction management | Size and frequency limits, approval above a threshold, unusual-pattern monitoring, audit trail | The agent makes or triggers a commitment with a cost |
| Ethics and compliance | Defined acceptable actions, ethical audits, a way to challenge a decision, transparent reasoning | The decision has a fairness or policy dimension |
| Safety controls | Emergency shutdown, safety checks, redundant monitoring, human override at the point of action | Physical or safety-relevant processes |
| Privacy protection | Data-access controls, privacy impact assessment, retention and deletion policy | The agent reads personal data |

The exercise is not to apply all four to every agent. It is to say, for your agent, which families carry the load and why.

**Platform or design.** Some safeguards are configured on the platform the agent runs on, such as transaction limits, access controls and a vendor's built-in guardrails. Others are built into the system: where a human override sits, which decisions must be challengeable, where Reflect must fire. The first is [[Governance by Policy vs Design|governance by policy]], the second governance by design. A complete stack needs both, and the hardest parts to buy off the shelf are the ones you design.

## How the Sweetgreen recovery agent applies them

Source: the team's breakout answers, [[W10-Breakouts-Sweetgreen]]. The design is run against the Lab 3 recovery agent, so these are design claims. The breakouts note that the Lab 3 test results were expected, not yet measured. Thresholds marked *(proposed)* are design choices.

| Family | Carries the load? | What we have | What is missing |
|---|---|---|---|
| Transaction management | Yes, the main one | Refund cap of $15 (`Case State!I2`), `PENDING_FINANCE` above it, refunds queued not executed, an audit row per case | Per-customer frequency limit, daily total, alert on unusual refund volume *(proposed)* |
| Safety controls | Yes, food safety | Allergen cases always go to a person, kill switch, auto-trip on rejects, restart by a person | Physical risk in the kitchen is out of scope by design: the agent writes a row for the kitchen and never drives the line |
| Ethics and compliance | Partly | A customer can decline and get a refund; reasoning is logged with the rejected option | Who decides swap or refund for repeat customers; a written list of what the agent may never offer |
| Privacy protection | Partly | `customer_note` never goes into a prompt | Retention and deletion for free-text customer responses and model logs; what order data is sent to the model |

**Policy vs design in our build.** Policy: the refund cap and the model settings. Design: where the allergen stop sits, the code check on the model's pick, and the case status lock. The team's point is that the controls it had to design are the ones that carry the load.

**Where the stack is thinnest.** The breakouts flag the join from the model's wording to the customer. The model could word a promise (a refund, a time) that finance has not approved. The proposed guardrail: amounts and times come from fields, and code rejects a draft that states a value not in the offer.

## Related

- [[Multi-Agent System]]: the team models and the failures between agents that these safeguards sit on top of.
- [[Sweetgreen]]: the capstone company.
- [[SPAR Framework]]: the Reflect step, which the between-agent checks extend.
