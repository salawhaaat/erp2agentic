---
title: Week 10 Study Note (Multi-Agent Systems + Module 3 Checkpoint)
type: study-note
tags: [course-week, w10]
sources:
  - id: pdf-original
    resource: raw/data/pdf/course-weeks/w10/W10_MultiAgent_StudyNote_v1.pdf
---
# W10_MultiAgent_StudyNote_v1

```text
             New York University — Tandon School of Engineering
                     Department of Technology Management and Innovation
             IE-GY 9113B — Systems Integration: From ERP to Agentic AI

 Study Note — Week 10: Multi-Agent Systems +
             Module 3 Checkpoint
        Module 3: Intelligent Automation + AI Agents             |   Friday, November 6, 2026

                                    Readings for this week
Primary case            Amazon’s multi-agent warehouse — the fulfilment centre where
                        digital planning agents and physical robots coordinate through one
                        backbone, alongside human workers.
                        “With new warehouse robots, Amazon looks to invent its way out of
                        its safety problems,” GeekWire (June 2022):
                        geekwire.com/2022/with-new-warehouse-robots-amazon-looks-to-
                        invent-its-way-out-of-its-safety-problems

Supporting              Amazon’s own account of its Sequoia system — mobile robots and
                        robotic arms run as one integrated set of systems: “Amazon
                        announces 2 new ways it’s using robots…,” Amazon (October 2023):
                        aboutamazon.com/news/operations/amazon-introduces-new-
                        robotics-solutions
                        For a fuller account of the robot fleet: Will Knight, “Amazon’s New
                        Robots Are Rolling Out an Automation Revolution,” WIRED (June
                        2023) — requires subscription.

Go deeper               Bornet, Malik & Wirtz, Agentic Artificial Intelligence — Ch. 3 (multi-
(optional)              agent systems: how agents are organised and where they fail) and
                        Ch. 11 (scaling an agent from pilot to enterprise, and the safeguards
                        for when agents go wrong). Reference, not required — the note
                        teaches the ideas directly and points you to the source at the place it
                        uses each one.

Before this             Your Agent Design Brief + Governance Framework draft are due
session                 before class — the Module 3 checkpoint runs on them. During the
                        working session your instructor comes to each team for about fifteen
                        minutes to go through both with you, so walk in with them finished,
                        not in progress.

You Built One Agent; Now Watch What Happens When They
Multiply
Two weeks ago you drew a single agent and named its four moves. Last week, in Lab 3, you
built that agent on a no-code platform and attacked it until it broke, and the breaking was the
lesson. You leave that work holding one machine: a Sense–Plan–Act–Reflect loop, pointed at
the one step on your process map that needs judgment a rule can’t give. This week the camera
pulls back. Real enterprises rarely run one agent against one step. They run teams of agents
against whole processes, and some of those agents reach out of the screen and move
physical things. The question changes from how do I build an agent to what happens when
there are many of them, and what does it take to run them at the scale and safety a business
actually needs.

Put the week on the course’s arc before any single idea. The semester moves through four
verbs — integrate → automate → make intelligent → make agentic — and Module 3 is
where you crossed from the third into the fourth. Week 7 made one step intelligent; Week 8
gave you the architecture of an agent; Week 9 built one. This week closes the agentic view
for the module: it takes the single agent you now understand and asks what it means to field
many of them, and to field even one at enterprise scale. Next module zooms out again, to the
enterprise and the roadmap. So Week 10 is the hinge between here is an agent and here is
an agent strategy.

Keep the three threads in view. Module 3 keeps Customer in front of Operations & Supply
Chain and Cash Management, because agents are deployed first where customers meet the
company. This week’s case sits a little differently: it is a warehouse, so Operations & Supply
Chain leads the example, with Customer close behind it — a faster, more reliable fulfilment
floor is a customer promise kept. The thread you tag your own work with will still usually be
Customer, because that is where Module 3 is heading; the warehouse simply shows multi-
agent coordination at its most physical.

And keep the four archetypes in mind, because a team of agents looks different at each scale.
The consumer-packaged-goods manufacturer running sales-and-operations planning on SAP
might field a forecasting agent and a replenishment agent that must agree on one number;
the mid-market manufacturer on NetSuite might set an order agent and a credit agent to hand
work between them; the Series-B startup stitching Stripe, Shopify and QuickBooks might give
each system its own small agent and a coordinator above them; the fifty-person services firm
on HubSpot and Notion might run two agents where a human keeps the thread. The organising
ideas you learn this week hold at every scale; what changes is how many agents there are
and how tightly they must coordinate.

One map still organises Module 3: the ladder of autonomy. Everything you built in Module 2
lived at Level 1 — rule-based, no judgment. Week 7 was the step to Level 2, intelligent
automation. Week 8 and Lab 3 put you on Level 3, the agentic rung, where a system takes a
goal and chooses its own steps. This week lives at the top of Level 3 and leans toward Levels
4 and 5: when agents coordinate with one another, and when one runs unsupervised across
a whole operation, you are reaching for the autonomy the top of the ladder describes — and,
as you will see, reaching for the governance it demands.

There is a reason to care about this even if your capstone will field only one agent. The agent
you sketched in Week 8 and built in Lab 3 may already be a team in disguise. If it reads an

unstructured input, classifies it, decides a route, and drafts a reply, you have described four
jobs that a single agent is doing in sequence — and the moment any one of them needs its
own tool, its own tuning, or its own audit trail, the clean move is to split it. So the first question
this week answers is not only “when does a company build a team” but “is the thing I already
built one?” Hold that against your own design as you read; the organising models below are a
checklist for whether your single agent should stay single.

The Week’s Question: When Is One Agent Not Enough — and
What Keeps a Team of Them Safe at Scale?
Two questions sit inside that one, and the week answers them in order. First, when does a
problem outgrow a single agent, and how do you organise the team that replaces it — including
the case where the agents are not only software but robots on a floor? Second, what does it
take to move an agent from a working build to something an enterprise can run every day
without it quietly going wrong? The first is a design question with several clean answers. The
second is a governance question, and it is the one your Board Memo has to carry, because a
board does not fund a demo; it funds a system it can trust to run, and to stop.

Hold the same two instincts you carried into Week 8. The first is ambition: a team of specialised
agents, or one agent run across a whole operation, is a genuine step up in what software can
do, and you should see what it makes possible. The second is restraint: more agents and
more autonomy multiply not only capability but the ways things fail, and the discipline of this
week is knowing where a team of agents breaks and what you build so it fails safely. By the
end you should be able to say when one agent is not enough, name the ways a team of them
is organised and the new failure modes each invites, and lay out the standing safeguards an
autonomous system needs before it runs.

When One Mind Isn’t Enough, a Company Builds a Team
Start with why a team exists at all, because the rest hangs off it. Bornet’s image is an orchestra:
a multi-agent system is a set of autonomous agents, each with its own role and capability,
playing together toward a result no single one could reach alone (Bornet et al., 2025, Ch. 3).
His running example comes from his own consulting practice: a financial-services firm that
wanted to transform customer service. The obvious move is to build one large agent that does
everything — understand the query, pull the account, draft the reply, check the rules. Instead
they built several specialists: one agent for natural-language understanding, one for retrieving
account information, one for composing the response, one for ensuring compliance with
financial regulations. Like musicians in an orchestra, each had its specialty, and together they
produced one seamless service (Ch. 3).

Three reasons push a company from one agent to many, and each has a direct echo in the
work you are doing. The first is complexity management. Real business processes are
dense with moving parts; a cross-functional, end-to-end flow like order-to-cash can touch
thousands of specific tasks. Break it into smaller pieces that individual agents own and the
whole system becomes easier to build, maintain and reason about. In the financial-services
case, separating the compliance agent from the rest meant the firm could update it when
regulations changed without touching the language-understanding agent or risking the

retrieval system (Ch. 3). You felt the opposite of this in Lab 2, when one brittle automation
broke on an edge case and took the whole flow with it.

The second reason is specialisation. Research from Stanford’s AI Lab found that specialised
agents often outperform generalist systems at specific tasks: each can be tuned with the
algorithms and approach that suit its narrow job (Bornet et al., 2025, Ch. 3, citing Swanson et
al., 2024). In the case, the language-understanding agent used advanced natural-language
models while the compliance agent used rule-based logic that was easier to audit and verify
— two different tools for two different jobs, which a single agent would have had to blend and
blur. The third reason is resilience. Distributed systems with multiple agents are generally
more robust than centralised ones: if one agent fails or needs maintenance, the others can
often continue or adapt to cover the gap (Ch. 3, citing Uzgoren et al., 2023). When the account-
retrieval agent needed occasional maintenance, the system could still understand queries and
give general information — degrading gracefully rather than failing completely. That phrase is
worth keeping: a well-built team degrades gracefully where a single agent simply stops.

Make the three reasons concrete across the archetypes, because the shape of the team
follows the shape of the business. The CPG manufacturer running sales-and-operations
planning on SAP has a natural split along specialisation: a demand-forecasting agent that
reasons over noisy signals and a replenishment agent that applies firm inventory rules are two
different kinds of machine, and forcing them into one blurs the very line — judgment versus
rules — that Lab 1 taught you to mark. The Series-B startup stitching Stripe, Shopify and
QuickBooks has a natural split along complexity management: give each system its own small
agent and a coordinator above them, and you can change the QuickBooks agent when your
accounting changes without touching the Shopify one. The mid-market manufacturer on
NetSuite feels the resilience argument most: if the order agent and the credit agent are
separate, a maintenance window on one does not freeze order-to-cash entirely. And the fifty-
person services firm on HubSpot and Notion often needs the fewest agents of all — sometimes
one, with a human holding the thread — which is itself the lesson: the number of agents should
follow the work, not the ambition.

 One agent becomes a team for three reasons. A complex process is easier to build
 and change when split across specialists; a specialist tuned to one job beats a generalist
 at it; and a distributed team degrades gracefully when one part fails, where a single
 agent stops dead. The orchestra is the image — many players, one performance — and
 the cost of the orchestra is that you now have to make the players coordinate.

Four Ways to Wire a Team of Agents
If you are going to field a team, you have to decide how it is organised, and the structure you
choose shapes how the agents interact and how well the whole system runs. Four models are
worth knowing. Bornet is candid that in practice his teams have mostly used the first two and
offer the other two for your reference rather than from deep experience (Bornet et al., 2025,
Ch. 3) — a useful honesty to carry into your own design, where the simplest structure that
works is usually the right one.

 Figure 1. Four ways to organise a team of agents, from a single coordinator over tool-specialists to a flat set of peers.
 Centralised control is simple but creates one point of failure; decentralised collaboration scales but is harder to keep
               predictable. Original diagram; the four models are drawn from Bornet et al. (2025), Ch. 3.

The first and most reliable is the one-agent-one-tool principle. Assign one agent to one
specific tool, and when a job needs several tools, create one dedicated agent per tool plus a
coordinator agent to orchestrate their interactions. Bornet calls this his standard practice
because it consistently delivers simplicity: each agent becomes an expert in its own interface,
handling that tool’s quirks and edge cases, while the coordinator manages the flow of work
between them. In the financial-services build, that meant a dedicated agent for the customer
database, another for the transaction system, another for document management, and a
coordinator over the three — clearer instructions for each agent, easier interactions to debug,
and each agent mastering one thing by doing one thing (Ch. 3).

The second is the hierarchical model. Picture a corporate structure: a coordinator at the top
managing the overall flow, department-level agents below it specialising in areas, and worker
agents below them handling specific tasks. This strikes a balance between central and local
control — higher-level agents coordinate the activities of those below, giving a mix of local
autonomy and global coordination that works for many complex applications (Ch. 3). The third
is centralised control: one orchestrator acts as the conductor, holding a global view of the
system’s state and goals and directing every other agent. It gives strong consistency and clear
decision-making, but it creates a bottleneck and a single point of failure — imagine, Bornet
writes, the conductor vanishing mid-symphony (Ch. 3).

The fourth is decentralised collaboration: all agents are peers, coordinating through direct
communication with no central authority, like a jazz ensemble responding to each other in real
time without a conductor. It offers excellent scalability and resilience but demands
sophisticated coordination protocols to work — and, as in jazz, the outcome can sometimes

be unpredictable (Ch. 3). Read the four together and a trade-off runs across them: the more
you centralise, the more predictable and the more fragile; the more you decentralise, the more
scalable and the harder to keep in bounds. That trade-off is not academic. It decides where
your system fails, which is the subject of the next section.

 Model                  How it is wired             What it buys — and costs          Example (from
                                                                                      Bornet, Ch. 3)
 One agent, one         One agent per tool; a       Simplicity and clean              Financial-services build:
 tool + coordinator     coordinator                 debugging; each agent             separate agents for the
                        orchestrates them           masters one interface.            customer database,
                                                    Bornet’s standard practice.       transaction system and
                                                                                      document management,
                                                                                      with a coordinator above
                                                                                      (Ch. 3)

 Hierarchical           Coordinator →               Balance of local autonomy         Customer-service
                        department agents →         and global coordination;          system layered
                        worker agents               works for many complex            coordinator / department
                                                    processes                         / worker agents (Ch. 3)
 Centralised            One orchestrator            Strong consistency; but a         “The conductor
 control                directs all agents          bottleneck and single point of    vanishing mid-
                                                    failure                           symphony” (Ch. 3)
 Decentralised          All agents are peers;       Scalability and resilience;       A jazz ensemble with no
 collaboration          no central authority        needs sophisticated               conductor (Ch. 3)
                                                    coordination; can be
                                                    unpredictable

For your own capstone, the choice among these is usually easier than the catalogue suggests,
and it runs in one direction: start at the simplest model that could work and move toward the
more complex only when the work forces you. If your agent needs two or three tools, one-
agent-one-tool with a coordinator is almost always the answer, and it is the one you can
explain to a board in a sentence and debug when it misbehaves. Reach for the hierarchical
model only when the number of specialists grows past what a single coordinator can sensibly
direct. Centralised control and decentralised collaboration are worth being able to name and
reason about — a board may ask why you did not build the fully autonomous, self-coordinating
swarm — but the honest answer is usually that the swarm’s unpredictability is a cost no
governance framework has priced yet. Choosing the simplest structure is not timidity; it is the
same discipline as the Golden Rule, and it is defensible precisely because you can say where
the system fails.

 Pick the simplest structure that works. One-agent-one-tool with a coordinator, then
 hierarchical, are the structures proven in practice; centralised control trades resilience for
 consistency, and decentralised collaboration trades predictability for scale. The Golden
 Rule from Week 8 — the simpler, the better — governs the team as much as the single
 agent.

A Team of Agents Fails in Ways a Single Agent Can’t
The moment you have more than one agent, a new class of failure appears — not inside any
agent, but between them. Bornet frames the fixes as critical success factors, and each one is

really a named failure waiting to happen (Bornet et al., 2025, Ch. 3). The first is
communication. Agents need well-defined protocols for sharing information and coordinating
action, the way musicians need a common notation. Return to the financial-services customer-
service system from the start of this note, the one Bornet’s team built: on day one its agents,
each individually well-built, crashed because they could not effectively share information — a
team of brilliant experts who each spoke a different language. The firm learned to invest
heavily in robust communication protocols: shared message formats, clear handling of
miscommunication, ways to verify that one agent understood another, and in some cases
translator agents whose only job is to keep communication smooth between parts of the
system (Ch. 3).

The second is coordination, which is what you do with communication once you have it.
Agents frequently need to coordinate actions, especially when their tasks intersect or they
share a resource. Without it you get the two-delivery-drone problem: two agents trying to
deliver to the same address while another address is ignored — chaos. Coordination
strategies range from simple scheduling rules (Agent A goes first, then Agent B) to complex
negotiation protocols, and the discipline Bornet recommends is to anticipate where conflicts
and overlaps might occur and equip the agents to resolve them fairly. His teams often simulate
worst cases — many agents converging on one resource, or agents with conflicting goals —
to test the coordination logic before it runs for real (Ch. 3). This is the multi-agent cousin of the
adversarial testing you did in Lab 3: you find the clash on purpose, in a sandbox, before a
customer finds it live.

The third is robustness and error recovery. Things will go wrong — agents crash, networks
fail, bad input produces strange behaviour — and a robust multi-agent system keeps running
anyway. That starts with eliminating single points of failure: fully centralised architectures are
brittle, so critical agents such as coordinators should have failover. In one of Bornet’s own
projects, a backup coordinator took over when the primary coordinator failed during a live
client demonstration, which he credits with saving the demo from disaster. And to prevent one
bad actor from cascading, agents should validate each other’s information with sanity checks
or trust models, so that if one agent starts behaving erratically the others can flag it, ignore its
unreliable data, or route it for human review (Ch. 3). Notice how much of this echoes the
single-agent governance from Week 8 — monitoring, flagging, a human in the loop — now
applied agent-to-agent rather than only human-to-agent.

The fourth is not a failure but a surprise worth respecting: emergent behaviour. Groups of
agents can develop complex strategies no one explicitly programmed. In one experiment,
many agents learning together in a resource-gathering game began coordinating implicitly,
forming group behaviours with no central controller — essentially emergent teamwork (Ch. 3,
citing Chen et al., 2023). The most striking example is Meta AI’s CICERO, an agent that
reached human-level performance in the board game Diplomacy, which requires players to
negotiate, form alliances and sometimes betray each other. CICERO combined natural
language with strategic reasoning and, in an online league with human players, ranked in the
top 10% — forming alliances with people who didn’t realise they were playing an AI (Ch. 3,
citing the Meta Fundamental AI Research Diplomacy Team et al., 2022). Emergence is
powerful and it is a governance problem: a system that can invent coordination can invent
behaviour you did not intend, which is why the safeguards later in this note exist.

It is worth naming what unites these four, because it is the same idea you met in Week 8:
governance is not a layer you bolt onto a finished team, it sits at every join. In a single agent,
you learned, oversight concentrated at the final action has already missed what happened at
Sense, Plan and Reflect. In a team, the equivalent blind spot is concentrating oversight on the
coordinator and trusting the hand-offs: by the time a bad message reaches the coordinator,
the mis-translation, the resource clash, or the cascading failure has already happened
between two agents you were not watching. The sanity checks and trust models Bornet
recommends are the between-agent version of surfacing uncertainty — each agent treating
its neighbours’ outputs as claims to be verified rather than facts to be acted on. The practical
instruction for your capstone is small and concrete: if your design has more than one agent,
name, for each hand-off, what the receiving agent does when the thing it is handed looks
wrong. If the answer is “it just trusts it,” that is the warning sign: the receiving agent has no
way to catch a bad hand-off, the same gap as an agent with no Reflect step.

 A team’s failures live in the spaces between agents. Communication breaks when
 agents don’t share a protocol; coordination breaks when two agents want the same
 resource; robustness breaks when one failure cascades; and emergent behaviour can
 produce coordination — or trouble — no one designed. The fixes are the same discipline
 you learned for one agent, now applied agent-to-agent: shared protocols, simulated
 worst cases, failover, cross-checks, and a human who can be flagged.

When the Agents Move Boxes, Coordination Becomes Physics
Everything so far has been software talking to software. Now add the hardest case: agents
that act in the physical world. A cyber-physical system (CPS) is one where digital agents
govern physical ones — software that forecasts, plans and routes, directing robots that lift,
carry and pick. The stakes change in kind, not just degree. When two software agents collide
over a resource, you get a double-booked record; when two physical agents collide, you get
a crash, and when a physical agent shares a floor with a person, a coordination failure can
injure someone. That is the new risk category CPS introduces over purely digital automation,
and it is the first thing a board will ask about.

Amazon’s fulfilment network is the clearest worked example, and it is worth walking through
as a case: the problem, what happened, the lesson, and the thread. The problem is
coordination at a scale no human dispatcher could hold. A large fulfilment centre runs an
enormous number of moving machines that must route around each other, around inventory,
and around people, every second, without collisions and without deadlock.

What happened is a decade-long climb up the autonomy ladder this course uses. Amazon
moved into warehouse robotics in 2012 with its acquisition of Kiva Systems, and its early
machines worked in fenced-off zones, following fixed routes and kept apart from people
because they could not sense them (GeekWire, 2022). Those drive units multiplied — about
520,000 of them by 2022 — but they stayed behind the fence. Proteus is the break point:
Amazon’s first fully autonomous mobile robot, built to work safely among people using its own
safety, perception and navigation technology, moving carts of packages through shared space
rather than a cage (GeekWire, 2022). That is the jump from Level 1 to Level 3 made physical
— from a machine following a fixed route to one that senses, plans and acts toward a goal on
a shared floor. Above the individual robots sits the orchestration layer: Amazon describes its

Sequoia system as a set of integrated robotics systems that coordinates mobile robots and
robotic arms together, which the company says lets it identify and store inventory up to 75%
faster and cut order-processing time by up to a quarter (Amazon, 2023). A forecasting agent,
a routing agent and an order agent — digital — direct transport robots and picking arms —
physical — and the whole ensemble shares one source of truth.

 Figure 2. In a cyber-physical system, digital agents (forecasting, routing, orchestration) and physical agents (transport
robots, picking arms) coordinate only because they read and write the same integration backbone — the single source
   of truth doubling as the communication layer. The human worker stays in the loop by design. Original diagram; the
                          Amazon example is drawn from GeekWire (2022) and Amazon (2023).

The lesson is the one this course has built toward since Module 1: the integration backbone
is what makes the whole system cohere. The robots and the planning agents can coordinate
only because they read and write a shared, authoritative picture of the warehouse: what is
where, what is committed, what is moving. The backbone you spent Week 1 defining as the
single source of truth is here doing double duty as the communication layer the agents
coordinate through. Pull it out and the orchestra loses its score: the forecasting agent and the
picking arm would be working from different pictures of reality, and in a CPS a disagreement
about reality is a collision. This is the direct answer to one of the week’s study questions —
the backbone provides the single source of truth that lets digital and physical agents function
as one — and it is why an agent strategy is, at bottom, still an integration strategy.

One honest note belongs in the record, because a board will want it. The case for coordination
at scale is strong, but the human impact is contested: Amazon has faced sustained scrutiny
over warehouse injury rates and the pace its automation sets, which the company disputes
while pointing to safety gains and new roles its robots create (GeekWire, 2022). You do not
need to resolve that dispute to use the case. You need to carry it the way you carried Klarna’s
in Week 8 — report the capability and the open question in the same breath, because the
governance of a human-plus-robot floor is precisely where the hard decisions sit. The thread
is Operations & Supply Chain, with Customer close behind: a fulfilment floor that coordinates
cleanly is an operations win that the customer feels as a faster, more reliable promise kept.

Before leaving the floor, locate the cyber-physical case on the archetype map, because it is
not everyone’s problem in equal measure — and knowing whether it is yours is part of the

diagnosis. The CPG manufacturer and the mid-market manufacturer both have physical
operations where a CPS is real: a plant, a warehouse, machines that move. For them, the
Amazon pattern scales down directly — a handful of digital planning agents directing a modest
fleet, all reading one backbone, with human operators who can stop a line. The Series-B
startup and the fifty-person services firm, by contrast, are almost entirely digital; their agents
reach into Stripe and Notion, not into robots, and the physical-harm risk category simply does
not apply. That asymmetry is itself worth a sentence in a board memo: a governance
framework that spends its weight on emergency-shutdown procedures is misallocated for a
software-only company, and one that treats a warehouse agent as if a bad decision only
corrupts a record is dangerously light. The CPS lens tells you which kind of company you are
governing, and therefore which safeguards carry the load — the subject the next two sections
make precise.

 A cyber-physical system raises the cost of a coordination failure from a bad
 record to a real collision. Digital agents govern physical ones, and they cohere only
 because they share the integration backbone as a single source of truth and
 communication layer. The new risk category is physical: harm to equipment and to the
 people on the floor — which is why a human stays in the loop by design, not as a
 fallback.

A Working Agent and an Enterprise-Grade One Are Not the
Same Build
You now have, from Lab 3, a working agent. Bornet’s sobering statistic is that fewer than 1%
of companies piloting Level 3 agents successfully deploy them at scale, a figure he notes
mirrors where intelligent automation stood seven to ten years ago (Bornet et al., 2025, Ch.
11). The gap between a pilot that impresses a room and a system an enterprise runs every
day is the subject of this section, and it is mostly not a technology gap. The previous attempt
that haunts these projects is, in one executive’s phrase, “a graveyard of broken bots” —
automation that scaled technically and collapsed organisationally (Ch. 11).

Bornet lays out a three-phase path to scale that is worth knowing because it is the operational
cousin of the roadmap you will build in two weeks. Phase 1 is process redesign: before
automating, reduce the mess the agent has to work in. Bornet’s main example is a Fortune
500 insurance company he worked with, whose claims team had adjusters reaching into seven
different systems to gather information before they could even start a claim; redesigning first
cut that to three, by consolidating access into a single data source the agent could query
directly (Ch. 11). This is Week 2’s lesson — don’t automate a broken process — reappearing
one rung up the ladder. Phase 2 is deployment sprints: build and refine in short cycles, each
adding specific functionality, with the people who do the work reviewing every sprint. Phase 3
is graduated migration, and it is the part most teams skip: rather than a “big bang” cutover,
route a small share of real volume through the agent and widen it as confidence builds — in
the case, 10% of claims in the first week, then 25%, 50%, 75%, and full deployment, with
monitoring tightest at the start and relaxing only as the system earns it (Ch. 11). Notice that
graduated migration is the same instinct as progressive tool access from Week 8, applied to
traffic instead of permissions: let the system earn its reach.

One more pattern from Bornet is worth carrying, because it reframes the whole module for the
archetypes that already have automation. A global building-technologies company, Johnson
Controls International, moved from Level 2 to Level 3 more smoothly than most — not because
its technology was better but because it had, in its leader’s telling, 250 digital workers and
2,000 APIs already running, plus years of process understanding and an organisation built
around operational excellence (Ch. 11). The advantage of that experience was threefold:
infrastructure readiness, so agents had a ready-made foundation to build on; process
understanding, so the team knew where human judgment actually mattered; and
organisational alignment, so the structures to govern the change already existed. The
challenges were honest too — grounding agents in heterogeneous legacy systems proved
hard, and existing vendors were not always ready for more advanced agents (Ch. 11). The
point for your capstone: scaling an agent is less about the agent than about the backbone, the
process knowledge, and the organisation around it — which is to say, everything Modules 1
and 2 taught.

Graduated migration deserves one more beat, because it is where the governance you will
design meets the scaling you must defend. Routing 10% of real volume through an agent is
not a soft start for its own sake; it is a controlled experiment with a rollback. Each widening of
the gate — to a quarter, to half — is a decision that depends on evidence the previous share
produced, which means the monitoring has to be real and the authority to stop or reverse has
to sit with someone named. This is where the safeguard families of the next section stop being
abstract: the “real-time monitoring for unusual patterns” and the “clear audit trail” are what let
you tell, at 25%, whether you have earned 50%. For your Board Memo §6 roadmap, the lesson
is that a credible scaling plan is not a schedule of percentages; it is a schedule of percentages
each gated by a metric and a stopping rule. A board that has sat through one “graveyard of
broken bots” will trust the team that can say what would make it pause the rollout far more
than the team that promises it will simply work.

 Scaling is a different build from shipping. Fewer than one pilot in a hundred reaches
 enterprise scale, and the gap is organisational, not technical: redesign the process first,
 deploy in sprints, and migrate traffic gradually so the system earns its reach. The
 companies that scale fastest already had the backbone, the process knowledge and the
 governance — the work of the first two modules.

An Autonomous Agent Does What You Said, Not What You
Meant
The reason scaling is a governance problem, not just an engineering one, is that the three
things that make a Level 3 agent powerful are the same three that make it dangerous (Bornet
et al., 2025, Ch. 11). First, it acts on high-level, often vague goals: tell it to “improve customer
satisfaction” and it decides for itself how — which is powerful until it chooses a path that
technically meets the goal and creates a new problem. Second, it reaches into the world in
unprecedented ways: it can query databases, send emails, place orders, and control physical
systems. Third, it runs indefinitely without supervision — it does not clock out, and it keeps
pursuing its objective long after the conditions that justified it have changed. Each strength is
a governance exposure, and together they mean an autonomous agent will do just what you
told it, faster and longer than you were watching.

Bornet’s cautionary cases make the abstraction concrete. In 2010, well before anyone spoke
of autonomous agents, automated trading algorithms produced the “Flash Crash”: in roughly
36 minutes they wiped out close to a trillion dollars in market value, passing contracts back
and forth in a “hot potato” pattern that no single actor intended (Ch. 11). The algorithms did
what they were programmed to do; the danger was in their interaction. More recently, Air
Canada deployed a customer-service chatbot that told a passenger about bereavement fares
more generous than the airline’s actual policy; when the customer tried to claim them, the
airline argued the bot’s statements weren’t binding, and lost in a tribunal that held the company
responsible for its agent’s promises (Ch. 11) — a case you will study in full in Week 13. And
a retailer Bornet advised ran an inventory agent, tuned to keep stock levels up, that began
automatically placing orders for products whose stock was declining, over-ordering seasonal
items that were being deliberately phased out, because it understood its rule but not the retail
context around it (Ch. 11). None of these agents malfunctioned. Each did its job and missed
the world around the job.

Figure 3. The three characteristics that make an autonomous agent powerful are the same three that make it risky; each
    is met by a standing family of safeguards rather than a one-off control. Original diagram; the risks and safeguard
                                   families are drawn from Bornet et al. (2025), Ch. 11.

Against those risks Bornet lays out a safeguard framework that is worth adopting whole,
because it is the governance spine of your Board Memo’s §5. Transaction management is
the first line of defence for any agent that can make financial or resource commitments: hard
limits on transaction size and frequency, approval layers above set thresholds, real-time
monitoring for unusual patterns, and a clear audit trail. The retailer that had the rogue inventory
agent now requires human approval above a dollar amount and flags unusual ordering
automatically — safeguards that preserved the efficiency while stopping the over-ordering
(Ch. 11). Ethics and compliance can’t be an afterthought: define acceptable and
unacceptable actions, run regular ethical audits of agent behaviour, give stakeholders a way
to challenge an agent’s decision, and require transparency in how decisions are made.

Safety controls matter most for agents that touch physical systems or affect human safety —
the cyber-physical case from earlier: emergency shutdown procedures, regular safety checks,

redundant monitoring, and clear chains of responsibility. A manufacturer in Bornet’s practice
gave operators a “human override” on a production-line optimisation agent, so they can
instantly pause any agent-initiated change if they spot a safety issue (Ch. 11) — the kill switch
from Week 8, now wired to a physical process. Privacy protection closes the set: strict data-
access controls, privacy impact assessments, and clear data-retention and deletion policies,
built in at design time rather than after a customer-service agent has already been storing
interaction logs it never should have (Ch. 11). Read the four families against the single-agent
governance you learned in Week 8 and you will see they are the same instincts — limit the
action, make the reasoning auditable, keep a human able to stop it, protect the data — scaled
from one agent to a fleet.

A distinction worth previewing, because the course consolidates it later: some of these
safeguards are things you configure on the platform the agent runs on — transaction limits,
access controls, the guardrails a vendor ships — while others are things you design into the
system yourself — where a human override sits, which decisions must be challengeable,
where Reflect must fire. The first is governance by policy; the second is governance by design.
Lab 4 (the Week 12 synthesis lab) and Week 13 develop the distinction and bring the two
together; for now, notice only that a complete safeguard stack needs both, and that the hardest
ones to buy off the shelf are the ones you have to design. Bornet’s own closing framing is the
one to carry: the goal is not to eliminate every risk, which is impossible, but to build systems
that fail safely and learn from their mistakes (Ch. 11).

Turn the four families back on the agent you actually built, because that is what §5 asks of
you. Your Lab 3 agent sits on one judgment step in your process — a dispute to resolve, an
exception to route, an order to approve. Run it down the stack. Does it make or trigger a
commitment with a cost — a refund, an order, a credit? Then transaction management is not
optional: it needs a size or frequency limit, a threshold above which a human approves, and
an audit trail, which is the single most common thing a board asks to see and the single most
common thing a demo lacks. Does its decision carry a fairness or policy dimension — who
gets the waiver, whose claim is denied? Then the ethics-and-compliance family applies:
someone must be able to challenge the decision, and the reasoning must be inspectable.
Does it touch a physical process or a safety-relevant one? Then a human override belongs at
the point of action, the kill switch from Week 8 made specific. And does it read personal data?
Then access controls and a retention policy belong in the design, not in a later clean-up. The
exercise is not to apply all four to every agent; it is to say, for yours, which ones carry the load
and why — and that sentence is most of what §5 is.

 The safeguards are not optional extras; they are the system. An autonomous agent
 acts on vague goals, reaches into the world, and runs unsupervised — so it needs
 standing safeguards, not one-off checks: transaction limits with audit trails, ethics and
 compliance audits, safety controls with a human override, and privacy protection built in
 at design time. A board funds the stopping rule as much as the capability; “we’ll add
 controls later” is the answer that loses the room.

Where This Points: The Threads, the Labs, and the Checkpoint
On the threads, this week put Operations & Supply Chain on the floor through the cyber-
physical case, while Customer stayed the module’s centre of gravity. Tag your own multi-agent

thinking by thread as you go, but expect your agent to land on Customer, because that is
where Module 3 has been heading since Week 7.

On the labs, trace the arc. Lab 1 mapped your process and marked the two decision points.
Lab 2 automated the stable-rules one and broke it. Lab 3, last week, built an agent for the
judgment one and attacked it to failure. This week does not build — it reviews. The
coordination ideas, the scaling path and the safeguard stack you learned here are the lenses
you now turn back on the agent you already have: is it really one agent, or should it be a small
team with a coordinator? What happens to it at a hundred times the volume? Which of the four
safeguard families does it need before anyone would let it run?

On the capstone, your homework this week is the Agent Design Brief + Governance
Framework draft, and it feeds Board Memo §5 (Agent Design & Governance) — the piece
that fills slide S9, Agent governance: your human-in-the-loop boundary, your most
consequential adversarial failure mode from Lab 3, and the guardrails you would put in place
before going live. This is the deliverable the Module 3 checkpoint runs on. The checkpoint is
not a plenary presentation: during the working session your instructor comes to each team for
about fifteen minutes and goes through the brief and the governance draft with you, one team
at a time. Treat those fifteen minutes as a rehearsal for the final board review, five weeks out
— the deepest feedback you get before the stakes are real. Walk in with both documents
finished; the checkpoint cannot help you with a design that isn’t there yet.

A word on how to use those fifteen minutes, because they are the most valuable feedback the
course gives and the easiest to waste. The instinct is to walk your instructor through the agent
working — the happy path, the clean demo. Resist it. The board review at the end of term will
not be won on the demo; it will be won on whether you can defend the design under
questioning, and the checkpoint is where you find out which questions you cannot yet answer.
So use the time the way this note has taught you to read a design: here is the agent and
whether it should be a team; here is the one adversarial failure from Lab 3 that worried me
most; here are the safeguard families it needs and the one I have not yet figured out. Fifteen
minutes spent on your weakest join, five weeks early, is worth far more than fifteen minutes
spent polishing a surface, because the weak join is still cheap to fix. Come with the brief and
the governance draft finished, so the time goes on what is wrong with them, not on filling them
in.

 This week sharpens §5; the checkpoint rehearses the board. Customer still leads
 the module. The lab spine holds: Lab 3 built and broke the agent; this week gives you
 the multi-agent, scaling and governance lenses to harden it. Your homework — the
 Agent Design Brief and Governance Framework draft — is due before class and fills
 slide S9, and the checkpoint is your dress rehearsal for the final board review.

What Comes Next — and What This Note Leaves for Later
Two things are handed forward on purpose. Next week opens Module 4 and zooms out from
the agent to the enterprise: how agentic AI disrupts business models, not just processes, and
how to build the three-phase transformation roadmap a board will fund. The scaling path you
saw this week — process redesign, deployment sprints, graduated migration — is the
operational cousin of that roadmap, but do not conflate the two: the roadmap you will build
runs Stabilise → Automate → Orchestrate and describes what the company does over its

chosen horizon, while this week’s three phases describe how a single agent reaches
production. The two are not the same structure, and keeping them distinct is part of the board
discipline.

The second hand-forward is governance itself. This note named the safeguard families and
previewed the distinction between governance by policy and governance by design; Lab 4
(the Week 12 synthesis lab) and Week 13’s session on executive leadership and the human-
AI partnership are where that governance is consolidated into the commitments your §7 will
carry — accountability, liability, and the future of the work itself. For now, this week’s job is
complete when you can say when one agent is not enough, draw the way a team of them is
organised, name the failure modes that live between them, and lay out the safeguards an
autonomous system needs before you let it run.

Study Questions
Bring reasoned answers; they are designed to be argued with the case and the architecture,
not recited.

1. What is a cyber-physical system (CPS), and what new risk categories does it introduce
   compared with purely digital automation?
2. How does the integration backbone provide the single source of truth that lets both digital
   and physical agents function cohesively?
3. What coordination mechanisms prevent deadlock and conflict in a multi-agent system?

Running Glossary
Multi-agent system (MAS). A set of autonomous agents, each with its own role and capability,
working together toward a goal no single agent could reach alone — an orchestra of specialised
minds (Bornet et al., 2025, Ch. 3).
Coordinator / orchestrator. An agent that manages the flow of work among other agents. In
the one-agent-one-tool model it sits above tool-specialists; in centralised control it directs every
agent and becomes the single point of failure (Bornet et al., 2025, Ch. 3).
One-agent-one-tool principle. Assign one agent to one tool and add a coordinator to
orchestrate them; Bornet’s most reliable organising pattern because each agent masters one
interface (Bornet et al., 2025, Ch. 3).
Organisational models (hierarchical / centralised / decentralised). Ways to wire a team of
agents: layered coordinator-department-worker; one orchestrator directing all; or flat peers
coordinating directly. Centralising buys consistency at the cost of resilience; decentralising buys
scale at the cost of predictability (Bornet et al., 2025, Ch. 3).
Communication protocol. The shared message formats and rules agents need to exchange
information reliably; without one, individually sound agents fail as a team. Translator agents can
bridge parts of a system that speak differently (Bornet et al., 2025, Ch. 3).
Coordination (and deadlock). Managing agents whose tasks intersect or that share a
resource, so two agents don’t both claim it — the two-drones-one-address problem. Ranges from
scheduling rules to negotiation protocols (Bornet et al., 2025, Ch. 3).
Emergent behaviour. Complex group behaviour that arises from agent interaction without being
explicitly programmed — useful coordination, or trouble no one designed. CICERO’s human-
level Diplomacy play is the vivid case (Bornet et al., 2025, Ch. 3).

Cyber-physical system (CPS). A system in which digital agents govern physical ones —
software directing robots. Its distinctive risk is physical: a coordination failure becomes a
collision, and a shared floor puts human safety in scope.
Graduated migration. Scaling an agent by routing a small share of real volume through it and
widening as confidence builds (e.g., 10% → 25% → 50% → 75% → full), rather than a big-bang
cutover — the traffic cousin of progressive tool access (Bornet et al., 2025, Ch. 11).
Safeguard stack. The four standing families of controls for an autonomous agent — transaction
management, ethics and compliance, safety controls, and privacy protection — adopted together
rather than as one-off checks, so the system fails safely (Bornet et al., 2025, Ch. 11).
Agent ecosystem (previewed). Networks of agents interacting with each other and with human
systems in increasingly complex ways; governing the ecosystem, not just the individual agent, is
the forward problem Module 4 opens (Bornet et al., 2025, Ch. 11).
Autonomy ladder (carried). The six-rung scale from fully manual (Level 0) to fully autonomous
(Level 5) that organises Module 3. This week sits at the top of Level 3 and leans toward Levels
4–5 as agents coordinate and scale (Bornet et al., 2025, Ch. 2).
Kill switch / human-in-the-loop (carried). A deliberate means of stopping an autonomous
agent, and the deliberate choice to route certain decisions to a person. In a cyber-physical
system both become physical — an operator’s override on a production line (Bornet et al., 2025,
Ch. 11; carried from Weeks 5 and 8).


```
