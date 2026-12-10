---
title: Multi-Agent System
type: concept
tags: [concept, agents, multi-agent, week10, module3]
description: A set of autonomous agents that together reach a result no one agent could, why a company builds one, the four ways to wire it, and the failures that live between the agents.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_StudyNote_v1.md
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_LN_Slides_v1.md
---
# Multi-Agent System

Bornet et al. (2025, Ch. 3): a multi-agent system (MAS) is a set of autonomous agents, each with its own role and capability, working together toward a result no single agent could reach alone. Bornet's image is an orchestra: many players, one performance. Introduced in [[Week-10-Multi-Agent-Systems-and-Checkpoint]], building on the single agent defined in [[SPAR Framework]].

## Why build a team

Three reasons push a company from one agent to many:

- **Complexity.** A process like order-to-cash touches thousands of tasks. Split it into pieces that individual agents own, and each piece is easier to build, change and reason about.
- **Specialisation.** A specialist tuned to one job beats a generalist at it. In Bornet's financial-services case, the language agent used advanced language models while the compliance agent used rule-based logic that was easier to audit.
- **Resilience.** A distributed team degrades gracefully when one part fails. A single agent simply stops.

The number of agents should follow the work, not the ambition. The fifty-person services firm in the course's archetype examples may need one agent, with a human holding the thread.

## Four ways to wire a team

Bornet says his teams have mostly used the first two. The other two are offered for reference.

| Model | Wiring | Buys / costs |
|---|---|---|
| One agent, one tool + coordinator | One agent per tool, a coordinator over them | Simple, easy to debug. Bornet's standard practice |
| Hierarchical | Coordinator, then department agents, then workers | Local autonomy plus global coordination |
| Centralised control | One orchestrator directs all | Consistent, but a bottleneck and a single point of failure |
| Decentralised collaboration | Flat peers, no central authority | Scales and is resilient, but needs sophisticated protocols and can be unpredictable |

The trade-off runs across all four. The more you centralise, the more predictable and fragile the system. The more you decentralise, the more scalable and the harder to keep in bounds. Start at the simplest model that works. Move toward the more complex only when the work forces it.

## Failures between the agents

Once there is more than one agent, a new class of failure appears, not inside any agent but between them. Bornet frames the fixes as critical success factors. Each one is also a named failure:

- **Communication.** Agents need shared protocols, the way musicians need a common notation. Individually sound agents can crash as a team if they cannot share information. Translator agents can bridge parts of a system that speak differently.
- **Coordination.** When agents share a resource or their tasks intersect, they need rules to resolve conflicts. The classic case is the two-drone problem: two agents go to one address while another is ignored. Teams simulate worst cases (many agents converging on one resource, conflicting goals) before running for real.
- **Robustness and error recovery.** Agents crash, networks fail, bad input produces strange behaviour. Critical agents such as coordinators need failover. Agents should sanity-check each other's output, so one erratic agent can be flagged, ignored or routed to a human.
- **Emergent behaviour.** Groups of agents can develop strategies no one programmed. Useful coordination and unintended behaviour both come from this. Meta AI's CICERO, which reached human-level performance in Diplomacy, is the vivid case.

**The test for every hand-off.** Name what the receiving agent does when the thing it is handed looks wrong. "It just trusts it" is the warning sign. Each agent should treat its neighbours' outputs as claims to verify, not facts to act on. This is the between-agent version of the Reflect step in a single agent.

## When the agents move physical things

A cyber-physical system (CPS) is one where digital agents govern physical ones: software that forecasts and routes, directing robots that lift, carry and pick. The risk changes in kind. A coordination failure between software agents produces a bad record. Between physical agents it produces a collision, and when a robot shares a floor with a person, it can injure someone. Physical-harm risk is the new category a CPS adds, and it puts human safety in scope.

The course's worked example is [[Amazon]]'s fulfilment network. Its agents cohere because they read and write one shared integration backbone, which doubles as the communication layer. Pull the backbone out and the agents work from different pictures of reality.

## Team failures in the Sweetgreen design

The Sweetgreen recovery agent is one agent, one tool plus a coordinator, and the coordinator is code, not a model. Only two of its jobs call a model. The team's breakout answers name the coordination failure as the first to hit: two open offers can name the same last unit, and a swap and a refund can both fire on one case. The proposed fixes are stock reservation and a single case `status` that every route checks. See [[Multi-Agent Safeguards]] for how the team applies the safeguard families, and [[Sweetgreen]] for the company.

## Related

- [[Single Agent vs Multi-Agent]]: the side-by-side comparison.
- [[Multi-Agent Safeguards]]: the four standing safeguard families.
- [[Governance by Policy vs Design]]: the split between platform controls and controls you build.
- [[Control Point]]: the process-side counterpart, where governance attaches to a committed fact.
