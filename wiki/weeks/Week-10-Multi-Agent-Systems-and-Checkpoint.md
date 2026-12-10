---
title: Week 10 - Multi-Agent Systems and the Module 3 Checkpoint
type: week-summary
tags: [week-summary, week10, module3, multi-agent, governance, checkpoint]
description: Catch-up summary of Week 10 (Nov 6): when one agent becomes a team, four ways to wire it, failures between agents, Amazon's warehouse as a cyber-physical system, scaling a pilot, the four safeguard families, and how the checkpoint runs.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_StudyNote_v1.md
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_LN_Slides_v1.md
---
# Week 10: Multi-Agent Systems and the Module 3 Checkpoint

Module 3, Friday Nov 6, 2026, 8:00 to 10:30 AM, 2 MTC Room 802. Reading: [[W10_MultiAgent_StudyNote_v1|study note]], [[W10_MultiAgent_LN_Slides_v1|lecture slides]]. Previous: [[Week-9-Lab-3-Governed-Agent]]. Next: [[Week-11-Agentic-Roadmap]] (Module 4). Our breakout answers: [[W10-Breakouts-Sweetgreen]].

## The one-paragraph version

Lab 3 gave you one agent. This week asks two things. When does one agent need to become a team, and how do you wire it? And what does it take to run even one agent at enterprise scale without it quietly going wrong? The first is a design question. The second is a governance question, and it is the one the board funds. The case is Amazon's warehouse, where digital agents direct robots through one shared backbone. The second half of class is the Module 3 checkpoint, a dry run of Board Memo §5 and slide S9.

## Session clock

| Time | Segment |
|---|---|
| 8:00 | What the morning is for, midterm feedback |
| 8:05 to 8:20 | Warm-up and recall: SPAR from memory, where your Lab 3 agent broke |
| 8:22 to 9:01 | When one agent is not enough: team models, failure modes, Amazon, scaling, safeguards |
| 9:05 to 10:10 | Module 3 checkpoint, two 30-minute rounds |
| 10:10 | Plenary debrief: where did the human-in-the-loop boundary sit, and was it right? |
| 10:15 | What's next: Module 4 |

## Key points

**Your Lab 3 agent may already be a team.** If it reads an input, classifies it, decides a route and drafts a reply, that is four jobs. Split one off when it needs its own tool, tuning or audit trail.

**Why build a team (Bornet Ch. 3).** Complexity (each agent owns one piece, change it alone), specialisation (a specialist beats a generalist at its one job), resilience (one fails, the rest degrade gracefully). The number of agents should follow the work, not the ambition.

**Four ways to wire a team.**

| Model | Wiring | Buys / costs |
|---|---|---|
| One agent, one tool + coordinator | One agent per tool, a coordinator over them | Simple, easy to debug. Bornet's standard practice |
| Hierarchical | Coordinator, then department agents, then workers | Local autonomy plus global coordination |
| Centralised control | One orchestrator directs all | Consistent, but a bottleneck and single point of failure |
| Decentralised | Flat peers, no central authority | Scales, but needs hard protocols and can be unpredictable |

Start at the simplest model that works. Centralising buys predictability and costs resilience. Decentralising buys scale and costs predictability.

**A team fails between the agents.** Communication (no shared protocol, crash on day one), coordination (two drones, one address, so simulate the worst case), robustness (failover for the coordinator, sanity checks between agents, a route to a human), emergence (behaviour no one designed, e.g. CICERO in Diplomacy). For every hand-off, name what the receiving agent does when what it gets looks wrong. "It just trusts it" is the warning sign.

**Cyber-physical systems.** Digital agents direct physical ones. A coordination failure becomes a collision, and people on the floor put safety in scope. Amazon: Kiva bought 2012 (caged, fixed routes), about 520,000 drive units by 2022, Proteus as the first fully autonomous robot among people, Sequoia orchestrating robots and arms (identify and store up to 75% faster, order processing up to 25% faster, per Amazon). They cohere because they share one backbone, the single source of truth doubling as the communication layer. Carry the contested safety record alongside the capability. A software-only company should not spend its governance on emergency shutdowns.

**Scaling is organisational.** Fewer than 1% of Level 3 pilots reach enterprise scale (Bornet Ch. 11). Three phases: process redesign first (insurer cut seven systems to three), deployment sprints, graduated migration (10%, 25%, 50%, 75%, full), each gate opened by a metric and a stopping rule. Johnson Controls scaled smoothly because it already had 250 digital workers and 2,000 APIs, process knowledge and governance structures.

**An autonomous agent does what you said, not what you meant.** Three risks: vague goals, reach into the world, runs unsupervised. Cases: Flash Crash 2010 (about $1T in 36 minutes, nobody intended it), Air Canada 2024 (chatbot invented a refund policy, the airline was held to it, full case in Week 13), the rogue inventory agent (kept reordering phased-out stock).

**Four safeguard families (the checkpoint lens).**

| Family | What it includes | When it carries the load |
|---|---|---|
| Transaction management | Size and frequency limits, approval above a threshold, unusual-pattern monitoring, audit trail | The agent makes or triggers a commitment with a cost |
| Ethics and compliance | Defined acceptable actions, ethical audits, a way to challenge a decision, transparent reasoning | The decision has a fairness or policy dimension |
| Safety controls | Emergency shutdown, safety checks, redundant monitoring, human override at the point of action | Physical or safety-relevant processes |
| Privacy protection | Data-access controls, privacy impact assessment, retention and deletion policy | The agent reads personal data |

Governance by policy (configured on the platform) vs governance by design (built into the system: where the override sits, what is challengeable, where Reflect fires). A complete stack needs both. Developed further in Lab 4 (Week 12) and Week 13. "We'll add controls later" loses the room.

## The checkpoint

Pairs: Pair 1 = DOF + LVMH, Pair 2 = **Sweetgreen + Inditex**. Round 1 (9:10 to 9:40): we peer-review with Inditex on our own. Round 2 (9:40 to 10:10): we present to the instructor plus Inditex. Each team presents twice, 6 minutes plus 4 minutes of feedback. Walk in with the Agent Design Brief and Governance Framework finished.

| You present (6 min) | The board probes (4 min) |
|---|---|
| The agent, and whether it is one or a small team | Is the human-in-the-loop boundary in the right place? |
| Your human-in-the-loop boundary | The single most consequential failure mode |
| Your top adversarial failure from Lab 3 | Which safeguards carry the load, and which is missing |
| The guardrails before it runs | What breaks first at 100x the volume |

Spend the time on the weakest join, not the happy-path demo.

## Study questions

1. What is a cyber-physical system, and what new risk categories does it add over digital automation?
2. How does the integration backbone give digital and physical agents one source of truth?
3. What coordination mechanisms prevent deadlock and conflict in a multi-agent system?

## Deliverable and hand-forward

Finish the Agent Design and Governance draft for Board Memo §5, slide S9, using what the checkpoint surfaced. Read the Week 11 note. Week 11's roadmap (Stabilise, Automate, Orchestrate) is the company horizon. This week's three phases are how one agent reaches production. Don't conflate them.
