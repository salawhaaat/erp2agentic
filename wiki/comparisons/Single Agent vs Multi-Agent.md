---
title: Single Agent vs Multi-Agent
type: comparison
tags: [comparison, agents, multi-agent, week10, module3]
description: Side-by-side of one agent against a team of agents, from the Week 10 material, plus the row for the Sweetgreen recovery design and why it chose one agent per tool with a code coordinator.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_StudyNote_v1.md
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_LN_Slides_v1.md
---
# Single Agent vs Multi-Agent

When one agent is enough, and what changes when it becomes a team. Drawn from [[Week-10-Multi-Agent-Systems-and-Checkpoint]], with the team concepts in [[Multi-Agent System]] and the controls in [[Multi-Agent Safeguards]].

| Dimension | Single agent | Multi-agent team |
|---|---|---|
| What it is | One agent running Sense, Plan, Act, Reflect in one loop ([[SPAR Framework]]) | A set of autonomous agents, each with its own role, working toward a result none could reach alone (Bornet, Ch. 3) |
| When it fits | One judgment step with one or two tools | A process that is too complex for one agent, or where the work splits into jobs with different tools, tuning or audit trails |
| Why split | Not applicable | Complexity (change one piece alone), specialisation (a specialist beats a generalist), resilience (degrades gracefully instead of stopping) |
| Structure | Not applicable | One agent per tool plus a coordinator (Bornet's standard practice), hierarchical, centralised, or decentralised |
| Where it fails | Inside the loop: a missed step at Sense, Plan or Reflect | Between the agents: communication, coordination, robustness, emergent behaviour |
| Where oversight sits | At the final action, which has already missed what happened earlier | At every hand-off: name what the receiver does when its input looks wrong |
| Governance | One agent's safeguards: limits, audit trail, kill switch, data controls | The same four safeguard families, applied to each agent and to the joins between them |
| Scaling | Pilot first, then graduated migration (10%, 25%, 50%, 75%, full), each gate opened by a metric | Graduated migration still applies, plus shared protocols and one source of truth so the agents work from the same picture |
| Our Sweetgreen design (W10 breakouts) | Lab 3 built the recovery step this way, as one agent. The breakout answers split it into jobs (right) | One agent per job (availability check, guard, picker, message writer, reply handler, follow-up sweeper), with a code coordinator. The availability check, recovery and follow-up jobs read and write one case record (`Case State`), and a single case `status` field is proposed so no route acts on a closed case. Chosen because the coordinator is code and two jobs use a model, which keeps the design debuggable, and because the first failure to hit is coordination on shared stock and cases |

**Reading the table.** Start at the single agent. Split a job off only when it needs its own tool, tuning or audit trail. The Sweetgreen breakouts name the message writer as the next job to split out, because customer messages need their own audit trail. The coordinator in that design is code, not a model.

**Source note.** The Week 10 material does not describe Sweetgreen. The last row records the team's own breakout answers ([[W10-Breakouts-Sweetgreen]]). Those answers are design proposals, and the test results they cite were expected, not yet measured.
