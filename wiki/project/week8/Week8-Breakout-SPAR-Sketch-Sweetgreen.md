---
title: Week 8 Breakout - Sweetgreen SPAR Sketch (team Drive version)
type: team-source
tags: [team-drive, week8, breakout, spar, agent-design, sweetgreen]
description: Text transcription of the team's Drive copy of the Week 8 SPAR breakout, with the Decided block (Make, fast and slow circuit breakers) and the Board Memo §5 paragraph.
sources:
  - id: drive-w8
    resource: "Google Drive: IE-GY 9113B Team 4 / Week 8 Breakout - Sweetgreen SPAR Sketch.docx"
  - id: binary
    resource: wiki/project/week8/Week8-Breakout-SPAR-Sketch-Sweetgreen.docx
---
# Week 8 breakout: Sweetgreen SPAR sketch (Drive copy)

Sprint 1 and Sprint 2 text is the same as the vault's [[SPAR-Sketch-Sweetgreen]] (agent definition, tools, must-not-touch list, Reflect, stop conditions); read that note for it. What the Drive copy adds or words differently:

## Decided

- **Builder:** Make. Alternatives noted: Zapier Central (bigger ecosystem, not needed) and Flowise (self-hosted, needs setup, possibly faculty approval).
- **Breaker, two ways to switch the agent off.** Fast: three shift-lead overrides in a row stop it, because something is clearly broken. Slow: if the share of hard cases the shift lead overrides keeps creeping up over days, stop it, because the agent is quietly getting worse. Exact numbers to be set in Lab 3.
- **Value tag:** Customer primary, Cash Management secondary through fewer goodwill refunds. Savings stay modeled exposure.

## Board Memo §5: Agent Design and Governance (text as drafted)

D3 recovery is the one step where a rule runs out, so the team proposes a recommender, not a decider. For an order the availability check flags, the agent weighs customer urgency, prep time, queue impact and constraints, then writes a ranked pick, a one-line reason and a draft message for the shift lead. Two tools (read the order row, write a recommendation row), built in Make for continuity with Lab 2. It cannot send messages, issue refunds or write to the order system; customer consent stays human. Daily comparison of every pick against the shift lead's override and outcome, split by case difficulty, catches drift toward "always cheapest" or "always cancel". It escalates on a diet flag, missing field, close call or embedded instruction. Two stop signals: a circuit breaker after three overrides in a row, and a rolling override rate on hard cases. The shift lead can pull it per case and the ops manager per store. Value lands mainly on Customers, secondarily on Cash Management. Savings are modeled exposure ($44 across six of thirty synthetic orders), not a promise. Full version: [[SPAR-Sketch-Sweetgreen-Full]].
