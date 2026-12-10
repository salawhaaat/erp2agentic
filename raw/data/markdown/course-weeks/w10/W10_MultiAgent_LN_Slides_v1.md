---
title: Week 10 Lecture Slides (Multi-Agent Systems + Module 3 Checkpoint)
type: study-note
tags: [course-week, w10, slides]
sources:
  - id: pdf-original
    resource: raw/data/pdf/course-weeks/w10/W10_MultiAgent_LN_Slides_v1.pdf
---
# W10_MultiAgent_LN_Slides_v1

Some slides are diagram-only (four team models, backbone as shared score, scaling gates, three risks and four safeguards); their text is not in this conversion. See the PDF.

```text
N Y U         |    T A N D O N

 MODULE 3          ·   INTELLIGENT AUTOMATION + AI AGENTS

Multi-Agent Systems + Module 3
Checkpoint
 One agent was Lab 3. This morning, a team of them — and the checkpoint that tests yours.

 Friday, November 6, 2026          ·    8:00–10:30 AM        ·   2 MTC Room 802
 IE-GY 9113B — Systems Integration: From ERP to Agentic AI   ·   Prof. Emanuele Cimica

N Y U   T A N D O N                                                                      W10_MultiAgent_Slides_v1 · 2026-11-01
TODAY                                                                                                                      8:00

What this morning is for

  Warm-up + recall                     8:05       Rebuild the spine — the agent you built, and the ladder it climbs.

                                                  Teams of agents: how you wire them, how they fail, the warehouse where they
  When one agent isn't enough          8:22
                                                  move boxes, and the safeguards that keep them in bounds.

  Module 3 Checkpoint                  9:05       Your dry run for the board — present your agent design and governance (70 min).

  What's next                          10:15      Module 4 — from one governed agent to a company-wide roadmap.

 What you walk out with: a sharpened Agent Design + Governance draft — Board Memo §5, slide S9 — rehearsed against the
 board.
MIDTERM FEEDBACK                                                                                                                                   8:02

You spoke, I listened
12 of 18 responded. Thank you — it's shaping the rest of the term.

    What's working (keeping it)                                                        What I'm actioning now

     • Industry panels and guests                                                      • Shorter, bulleted announcements
     • The study notes                                                                 • Leaner slides — main ideas, discussion fills the rest
     • Hands-on labs                                                                   • A live tool demo, and more from our guests on what
                                                                                         they actually built
     • Group work and peer presentations
                                                                                       • Study notes in a more human voice, with more
     • The build-on-itself structure                                                     original-source readings
                                                                                       • On-time starts — the first minutes set up everything

Also heard, and weighing for how the course evolves: weekly study-note quizzes · more technical depth and tool-selection guidance · a hackathon-style challenge
· the shape and length of the team project.

N Y U   T A N D O N
BEFORE WE START

Pilot a Level-3 agent. How many reach enterprise scale?

<1                                                   fewer than one in a hundred
                                                     reach production

A working build and an enterprise-grade one are not the same thing. Today is what stands between them.

Bornet, Malik & Wirtz (2025), Ch. 11.
RECALL · YOUR TURN                                                                                         8:09

You built one agent. What was it made of?

  You designed SPAR in Week 8.                                    You built it in Lab 3.

                                                                  Where did your agent break under an adversarial
  Name the four moves, in order, from memory.
                                                                  input?

 Hands up. We rebuild the loop from your answers, then ask what happens when there's more than one.
RECALL · REVEAL                                                                                          8:13

One agent is a loop — now one voice in a choir

         SENSE                             PLAN                                 ACT               REFLECT

    perceive · gather data          reason · weigh options               execute · tools & APIs   evaluate · learn

                                  ↺ runs again — each pass should be better than the last

 This week's two questions: when do you need a team — and what keeps even one safe at scale?
THE WEEK'S HOOK                                                                                                           8:17

Your Lab 3 agent may already be a team in disguise

One agent — but already four jobs in sequence:

          reads an                           classifies                        decides a                          drafts a
      unstructured input                         it                              route                             reply

 One job needs its own tool or audit trail → you split it. So the real question isn't when to build a team — it's whether you
 already have one.
THE QUESTION THIS MORNING                                                                   8:20

When is one agent not enough —
and what keeps a team of them safe at
scale?
A design question, and a governance question. The second is the one your board will fund.
RECONNECT · THE LADDER                                                                                                      8:22

You top Level 3 and lean toward 4–5
                                                                                     YOU ARE HERE

                                                                                                                   L4–5
                                                                                                               Autonomous
                                                                                             L3                + Multi-Agent

                                                                                         Agentic
                                                                         L2             Workflows

                                                                       Intelligent
                                        L1                            Automation

               L0                   Rule-Based

      humans do everything         RPA · fixed rules                    ML / NLP     goal-driven, in bounds   coordinate · run alone
              Manual

  integrate         automate   make intelligent        make agentic

 Module 2 → L1 · Week 7 → L2 · Weeks 8–9 → L3. Coordinating agents and running one unsupervised is the reach toward 4–5
 — and its governance.
RECONNECT · THE THREADS                                                                                            8:25

Customer still leads Module 3

            Customer                                 Operations &                             Cash Management
                                                     Supply Chain

   where agents land first — high             this week's warehouse case lives
                                                                                           throughput and the audit trail
       volume, visible wins                                 here

 This week's case lives in Operations & Supply Chain. Tag your own agent's thread — it usually lands on Customer, where
 Module 3 heads.
WHEN ONE ISN'T ENOUGH                                                                                                            8:28

A team of agents is an orchestra, not a soloist

    Complexity                                               Specialisation                           Resilience

    Each agent owns one piece —                              A specialist beats a generalist at its   One fails, the rest carry on —
    change it without touching the rest.                     one job. (Stanford AI Lab)               degrades gracefully.

Bornet, Malik & Wirtz (2025), Ch. 3 — multi-agent systems.

                              Which process in your company would you split across agents — and along which reason:
      DISCUSS
                              complexity, specialisation, or resilience?
HOW YOU WIRE A TEAM                                                                               8:31

Four ways to organise the team — start simple

  DISCUSS    Which model fits your Lab 3 agent today — and what would push you to the next one?
THE NEW FAILURE MODES                                                                                                  8:35

A team fails in the spaces between the agents

  Communication                                                    Coordination

  No shared protocol → crash on day one.                           Two drones, one address. Simulate the worst case.

  Robustness                                                       Emergence

  Failover · sanity checks · a route to a human.                   Coordination no one designed — a governance problem.

   DISCUSS           Which of the four would hit your design first — and which hand-off is riskiest?
EMERGENCE · A STORY WORTH RESPECTING                                                                                                 8:38

A team can invent behaviour no one programmed

    Emergent teamwork                                                             CICERO plays Diplomacy

    Agents learning together coordinated on their own —                           Meta's agent: top 10% at Diplomacy — allied with
    no controller, behaviour nobody wrote.                                        humans who never knew it was AI.

Bornet (2025), Ch. 3 — Chen et al. (2023); Meta Fundamental AI Research (2022).

  Emergence is powerful — and a governance problem. A system that can invent coordination can invent behaviour you did not
  intend.
STORY · THE CASE                                                                                                                    8:41

Amazon's warehouse: digital agents directing physical
ones

             2012                                       520,000                    Proteus                            Sequoia
           Kiva acquired                                                        first fully autonomous —
                                                        drive units by 2022                                       orchestrates robots + arms
        (caged, fixed routes)                                                      works among people

                         Sequoia: Amazon reports identify-and-store up to 75% faster, order processing up to 25% faster.

GeekWire (June 2022); Amazon newsroom (October 2023).

  This is a cyber-physical system. Digital agents forecast and route; robots lift and carry. When they disagree, it's not a double-
  booked record — it's a collision.
STORY · YOU DECIDE                                                                                               8:44

You're funding this warehouse. What do you ask first?

                     Robots and people now share the floor.
    Before you approve it — what is the one failure you'd demand a stopping rule
                                        for?

 Hold your answer. The safeguard families coming up are the board's standard answer — check whether yours is among them.
WHY IT COHERES                                                                              8:47

The backbone is the agents' shared score

  DISCUSS    In your company, what is the single source of truth your agents would share?
FROM A WORKING BUILD TO AN ENTERPRISE ONE                                                                               8:51

Scaling is organisational, not just technical

Bornet (2025), Ch. 11 — each gate opens on a metric and a stopping rule.

                              For your own agent's rollout: which gate — 10, 25, 50, 75% — would you stop at, and what signal
      DISCUSS
                              triggers the pause?
WHO SCALES · THE ADVANTAGE OF EXPERIENCE                                                                                 8:55

The firms that scale already had the muscles

Johnson Controls: Level 2 → 3 smoothly — not better tech, but 250 digital workers and 2,000 APIs already running.

                 Infrastructure                              Process knowledge                         Organisation

                                                          they knew where human judgment      the structures to govern the change
     a ready-made backbone to build on
                                                                     mattered                                existed

Bornet (2025), Ch. 11 — Johnson Controls International.

  Scaling is less about the agent than what surrounds it. Everything Modules 1 and 2 built.
WHEN AGENTS GO ROGUE                                                                                                 8:58

Each did its job — and missed the world around it

    Flash Crash (2010)                            Air Canada (2024)                        The rogue inventory agent

    Algorithms traded in a loop — ~$1T            Chatbot invented a refund policy. A      Kept reordering phased-out stock —
    gone in 36 min. No actor intended it.         tribunal held the airline to it.         knew its rule, not the context.

Bornet (2025), Ch. 11.

      DISCUSS            Which of these three failure patterns is your agent most exposed to?
THE GOVERNANCE LENS                                                                                                    9:01

Three risks, four safeguards

 These four are the lens for the checkpoint. A board funds the stopping rule as much as the capability — “we'll add controls
 later” is the answer that loses the room.
 MODULE 3 CHECKPOINT            ·   9:05–10:15

Present your agent — to the board
 A paired review of your Agent Design Brief + Governance Framework draft, defended. A dry run for the
 Agent Design & Governance section (S8–S9) of your Week 14 board deck.

N Y U   T A N D O N
CHECKPOINT · SETUP                                                                                                       9:05

How the next 70 minutes run

  Pairs                                 Pair 1 = DOF + LVMH · Pair 2 = Sweetgreen + Inditex

  Open your drafts                      Agent Design Brief + Governance Framework — finished, not in progress

  Two rounds, you swap                  I sit with one pair each round; the other pair runs the same review on its own

                                        6 min present + 4 min feedback — a dry run for your Agent Design & Governance section,
  Per team                              not the full board deck

 Walk in ready. The 10 minutes per team go on finding the gaps in a finished design — come with it already built.
CHECKPOINT · ROTATION MAP                                                                                                          9:06

Who's with the instructor, who's peer-reviewing

                   ROUND 1 · 9:10–9:40                                                   ROUND 2 · 9:40–10:10

  Pair 1 · DOF + LVMH                                                Pair 1 · DOF + LVMH

  WITH INSTRUCTOR — DOF presents to the board (instructor +          PEER REVIEW — DOF & LVMH present to each other as a mock
  LVMH), then LVMH to (instructor + DOF).                            board, on their own.

  Pair 2 · Sweetgreen + Inditex                                      Pair 2 · Sweetgreen + Inditex

  PEER REVIEW — Sweetgreen & Inditex present to each other as        WITH INSTRUCTOR — Sweetgreen presents to the board
  a mock board, on their own.                                        (instructor + Inditex), then Inditex to (instructor + Sweetgreen).

 Every team presents twice. Once to the instructor-board, once to a peer-board — both at the same 6 + 4 timing.
CHECKPOINT · THE 8 MINUTES                                                                                              9:08

What you present — and what the board probes

  You present (6 min)                                                The board probes (4 min)

  · the agent, and whether it's one or a small team                  · is the human-in-the-loop boundary in the right place?

  · your human-in-the-loop boundary — where a person                 · what's the single most consequential failure mode?
  stays
                                                                     · which safeguards carry the load — and which is
  · your top adversarial failure from Lab 3                          missing?

  · the guardrails you'd put in before it runs                       · what breaks first at 100× the volume?

 The probes are the safeguard lens, on your agent. Transaction limits · ethics & challenge · safety & human override · privacy
 — plus governance by policy vs. by design.
 ROUND 1              ·   9:10–9:40    ·   30 MIN

Instructor with Pair 1

    WITH INSTRUCTOR                                            PEER REVIEW (ON YOUR OWN)

    DOF + LVMH                                                 Sweetgreen + Inditex

    DOF → board (6 + 4)                                        Sweetgreen → mock board (6 + 4)
    LVMH → board (6 + 4)                                       Inditex → mock board (6 + 4)

 6 min present + 4 min feedback × 2 teams = 20 min · ~10 min buffer

N Y U   T A N D O N
 ROUND 2              ·   9:40–10:10       ·   30 MIN

Swap — instructor with Pair 2

    PEER REVIEW (ON YOUR OWN)                                        WITH INSTRUCTOR

    DOF + LVMH                                                       Sweetgreen + Inditex

    DOF → mock board (6 + 4)                                         Sweetgreen → board (6 + 4)
    LVMH → mock board (6 + 4)                                        Inditex → board (6 + 4)

 Same 6 + 4 timing — a dry run for your S8–S9 section in December.

N Y U   T A N D O N
CHECKPOINT · PLENARY DEBRIEF                                                                                     10:10

One pattern across the room

  The cross-cutting question                                      Carry it to §5

  Across all four agents: where did the human-in-the-loop         The feedback you just took sharpens Board Memo §5
  boundary sit — and was it right for the stakes?                 (Agent Design & Governance) — storyboard slide S9.

 Then we hand forward. You've designed and governed one agent. Module 4 turns that into a company-wide transformation
 plan.
 WHAT'S NEXT          ·   MODULE 4   ·   10:15

From one agent to an enterprise plan
 Week 11 opens Module 4 — Agentic AI Disruption + Strategic Roadmap. Named here, taught next
 week.

N Y U   T A N D O N
WHAT'S NEXT · WEEK 11 (PREVIEW)                                                                                    10:18

The scaling path you saw becomes a roadmap

  This week — how one agent scales                                 Next week — how a company transforms

  Process redesign → deployment sprints → graduated                Stabilise → Automate → Orchestrate. The board-level
  migration. The operational path to production.                   roadmap that funds the whole journey.

 They rhyme — don't conflate them. One is how a single agent reaches production; the other is what the company does over its
 horizon.
WRAP · BEFORE NEXT WEEK                                                                                                10:23

Before Week 11

                                your Agent Design + Governance draft → Board Memo §5, slide S9 (if the checkpoint surfaced
  Finish                        gaps)

  Read                          the Week 11 note — Agentic AI Disruption + Strategic Roadmap

 You closed Module 3 today. You can build a team, see where they fail, and say what keeps one safe at scale.
 WEEK 10         ·    MULTI-AGENT SYSTEMS + CHECKPOINT

You designed one agent.
Now you can run — and govern — a team.

 Next · Week 11: Agentic AI Disruption + Strategic Roadmap

N Y U   T A N D O N
```
