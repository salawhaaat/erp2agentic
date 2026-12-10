---
title: Readiness Gate
type: concept
tags: [concept, roadmap, governance, week11, week12]
description: The control on each roadmap transition: the readiness criteria to advance, the stopping signal to hold or roll back, and the owner who decides, with the course definition and the two Sweetgreen gates.
sources:
  - id: lab4-brief
    resource: raw/data/markdown/course-weeks/w12/W12_Lab4_Govern_LabBrief_v1.md
  - id: lab4-slides
    resource: raw/data/markdown/course-weeks/w12/W12_Lab4_Govern_Slides_v1.md
  - id: study-note
    resource: raw/data/markdown/course-weeks/w11/W11_AgenticRoadmap_StudyNote_v1.md
  - id: team-lab4-deck
    resource: wiki/project/week12/Lab4-Presentation-Sweetgreen.md
---
# Readiness Gate

A readiness gate is the control on a transition in the [[Agentic Roadmap]]. It sets the criteria that must be true before the company moves from one phase to the next. Each step up raises the company's autonomy, so each step needs a control before it is taken.

## Course definition

The Week 12 lab brief and glossary define the gate as three parts:

1. **Readiness criteria:** what must be true to advance.
2. **Stopping signal:** the measurable sign that says hold or roll back. See [[Stopping Rule]].
3. **Decision owner:** who makes the call.

The brief's pitfall: "We'll move when ready" is not a gate. A gate needs a criterion, a stop signal and a named owner.

Readiness in the Week 11 study note is organisational as well as technical. Moving between phases means checking three things: a backbone stable enough, an automation capability scaled enough, and a [[Center of Excellence]] and champion network mature enough to carry the next layer. Assessing readiness means assessing the organisation, not just the backbone.

Gates are where the course's governance lands on the roadmap. The brief asks students to place controls already built (Lab 3 guardrails, the Week 10 safeguard lens) as gates, not to build new ones. Whether each control is policy or design follows [[Governance by Policy vs Design]]: a configured platform control is policy, a rule the team's own framework defines is design.

The course gives the definition and the three-part structure. It does not give a worked set of criteria or named owners for each transition, so those are the team's own (below).

## Sweetgreen version

The team's Lab 4 deck ([[Lab4-Presentation-Sweetgreen]], slide S11) sets two gates for [[Sweetgreen]]. The deck marks the criteria and owners as proposed, not completed tests.

**Gate 1: Stabilise to Automate**

- **Readiness criteria:** 100 pilot decisions reconcile to source records; stale, missing and conflicting data tests route to review; a freshness limit is approved.
- **Stopping signal:** an order wrongly approved on uncertain stock, or a decision not logged. Affected orders go to staff.
- **Decision owner:** integration and operations leads approve.

**Gate 2: Automate to Orchestrate**

- **Readiness criteria:** a four-week pilot verifies consent, stock rechecks and one action per case; end-to-end tests pass; staff can manage review volume.
- **Stopping signal:** any unsafe change, missing consent or repeated action stops the pilot. Three staff rejections in 24 hours also pause the agent (see [[Stopping Rule]]).
- **Decision owner:** the operations sponsor approves expansion; the shift lead pauses and restarts; finance approves payment checks.

The deck notes that no configured platform guardrail is evidenced yet, and that a numerical queue limit still needs defining. The earlier first-pass gates in [[Week-12-Lab-4-Govern]] are superseded by these.
