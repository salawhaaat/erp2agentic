---
title: Stopping Rule
type: concept
tags: [concept, agents, governance, kill-switch, week10, week11, week12]
description: The condition that stops or pauses an agent or a phase, the kill switch that enforces it, and the human restart. Includes the Sweetgreen rule of three staff rejections in 24 hours.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w11/W11_AgenticRoadmap_StudyNote_v1.md
  - id: guest-talk
    resource: raw/data/markdown/course-weeks/w11/W11_IndustryPartner_Maione_SelfEvolvingEnterprise.md
  - id: lab4-brief
    resource: raw/data/markdown/course-weeks/w12/W12_Lab4_Govern_LabBrief_v1.md
  - id: lab4-slides
    resource: raw/data/markdown/course-weeks/w12/W12_Lab4_Govern_Slides_v1.md
  - id: team-lab4-deck
    resource: wiki/project/week12/Lab4-Presentation-Sweetgreen.md
---
# Stopping Rule

A stopping rule is the condition that tells the team to stop, hold or roll back. It is the measurable sign that an agent, a slice of traffic or a roadmap phase is not working, so the team does not keep climbing. A [[Readiness Gate]] has a stopping signal; a stopping rule is that signal written as an action.

## Where it comes from in the course

- **Graduated migration.** An agent scales by routing a widening slice of real volume through it (for example 10%, 25%, 50%, 75%, then full). Each slice is gated by a metric and a stopping rule. The study note calls this a controlled experiment with a rollback.
- **Glossary definition.** A stopping signal is "the measurable sign that a phase is not working, the trigger to hold or roll back rather than climb further."
- **Governance by design.** Lab 4 classes a team-defined threshold or escalation rule as governance by design. A platform-provided circuit breaker that the team configures is governance by policy. See [[Governance by Policy vs Design]].

## Kill switch and restart

The kill switch is the mechanism that stops an agent. The stopping rule is the condition that triggers it. The Lab 4 recall slide lists the Lab 3 guardrails and kill switch as part of the governance the team already built.

Three points from the sources:

- **Irreversible or regulated work.** Romana Maione's adaptive governance puts regulated or irreversible decisions in tier 3, with an audit trail, a kill switch and a human who decides or approves. See [[Self-Evolving Enterprise]].
- **Human restart.** After a stop, the cause is preserved and the work routed to staff. The fix is made and retested before a human restarts the agent. The Lab 4 deck says current pause routes exist (data review and pause), and the proposed control is a human-approved restart.
- **Retiring is not failure.** Maione's operating rhythm treats retiring an automation as a success signal, not a failure.

## Sweetgreen stopping rule

The team's rule for the recovery agent ([[Lab4-Presentation-Sweetgreen]], slide S9):

> Three staff rejections in 24 hours pause the agent. A shift lead reviews the cause and authorises restart. Track the rejection rate for declining quality.

Other stop triggers the team set for the Automate to Orchestrate gate (slide S11): any unsafe change, missing consent or repeated action stops the pilot. An order approved on uncertain stock, or a decision not logged, sends the affected orders to staff at the Stabilise to Automate gate. See [[Readiness Gate]] for owners.

The deck's transaction limits sit alongside the rule: a $15 refund cap, recorded consent, and one action per case.

## Policy or design

The rule is team-defined and maintained, so it is governance by design. A kill switch that the platform provides and the team configures is governance by policy. The deck states that no configured platform guardrail is evidenced yet, so the rejection rule is the team's own control.
