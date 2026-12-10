---
title: Week 7 Breakout - Judgment Step, Value, Human Boundary (Sweetgreen, team version)
type: team-source
tags: [team-drive, week7, breakout, judgment-step, human-boundary, sweetgreen]
description: Text transcription of the team's Week 7 breakout: D3 is the one judgment step, why rules fail there, value by thread, sandbox numbers and the human boundary.
sources:
  - id: drive-w7
    resource: "Google Drive: IE-GY 9113B Team 4 / Week 7 Breakout - Judgment Step, Value, Human Boundary - Sweetgreen.docx"
  - id: binary
    resource: wiki/project/week7/Week7-Breakout-Judgment-Step-Sweetgreen.docx
---
# Week 7 breakout: Sweetgreen

Text transcription (binary alongside). Course context: [[Week-7-RPA-to-Intelligent-Automation]]; feeds [[SPAR-Sketch-Sweetgreen]] and [[Lab3-Governed-Recovery-Agent]]. Only the Drive copy of this breakout is in the vault.

## Part 1: Where the rule runs out

Every decision point on the map was tagged.

- **D1, Order accepted?** Stable rules but incomplete. Payment is clear; other reasons to reject are not written down.
- **D2, Can the order be made as specified?** Stable rules. The RPA candidate for Lab 2: automate the freshness check and send every mismatch to a person.
- **Quality check, does the meal match the order?** Rules on paper, but the input is a real meal, not screen data. Not a bot candidate.
- **D3, Which recovery route is agreed?** Judgment. The AI candidate for Lab 3. It is the one judgment step.

Why rules fail at D3: no single rule gives the right recovery. It depends on customer urgency, prep time, queue load and what the customer will accept; two good staff could pick different fixes for the same order. Fitting ML family: supervised learning trained on past recovery decisions that managers labeled, plus NLP to read customer messages for urgency. The model suggests; the manager decides.

## Part 2: Value and the human boundary

- **Value by thread:** Customer first (fewer cancelled orders, faster fixes when a meal cannot be made); Cash second (less money lost to refunds). Only a model that reads every exception can learn which fix works in which situation; a sample will not show that.
- **Sandbox numbers (modeled, not verified):** 6 of 30 orders hit the mismatch; about 60 extra staff minutes and $20 in refunds; orders about 18.7 minutes late on average.
- **Human boundary:** the assistant suggests, a person decides, the customer agrees. No substitution without consent. Allergy cases always go to a person. Large or irreversible refunds need manager sign-off.
- **Accountability:** the manager who approves the fix. Log the model's suggestion and reasons for later audit.

## Part 3: Close-out (2 minutes, no slides)

Step, why rules fail, value by thread, where the human stays. Board Memo §5 (Agent Design), slide S8. Lab 3 target: the D3 recovery assistant.
