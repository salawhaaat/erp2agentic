---
title: Week 11 Study Note (Agentic Roadmap)
type: study-note
tags: [course-week, w11]
sources:
  - id: pdf-original
    resource: raw/data/pdf/course-weeks/w11/W11_AgenticRoadmap_StudyNote_v1.pdf
---
# W11_AgenticRoadmap_StudyNote_v1

```text
                    New York University — Tandon School of Engineering
                          Department of Technology Management and Innovation
                      IE-GY 9113B — Systems Integration: From ERP to Agentic AI

Study Note — Week 11: Agentic AI Disruption + Strategic
                     Roadmap
                       Module 4: The Agentic Enterprise · Friday, November 13, 2026

                                           Readings for this week

  Perspective       This week is forward-looking and carries no single empirical primary case; it teaches
                    from the strategy and transformation literature directly, and reads these perspectives
                    on a shift that is still unfolding.
                    Retail banking and the agentic customer relationship: autonomous agents acting for
                    customers could move deposits to the best available yield continuously and without
                    being asked, dissolving the inertia banks have relied on. Treat the headline profit-pool
                    figure as a consultancy projection, not a measured outcome. Open access: McKinsey,
                    “How gen AI agents threaten retail banks’ customer relationships” (April 2026):
                    mckinsey.com/…/how-gen-ai-agents-threaten-retail-banks-customer-relationships

  Go deeper         Supporting references: the shift from advising to doing — AWS’s $1B Forward
  (optional)        Deployed Engineering unit embeds engineers inside customers to deliver outcomes
                    rather than advice (CNBC and Reuters, June 2026); and board framing on why most
                    enterprise AI investment stalls before it reaches the board’s number — BCG, “Five
                    Barriers CEOs Must Overcome for AI Impact” (March 2026, open access): web-
                    assets.bcg.com/…/five-barriers-ceos-must-overcome-for-ai-impact.pdf
                    Anchor text: Westerman, Bonnet and McAfee, Leading Digital, Ch. 4 (reinventing the
                    business model), Ch. 5 (crafting the digital vision), Ch. 6 (engaging the organisation at
                    scale), and Ch. 10 (focusing investment); Iansiti and Lakhani, Competing in the Age of
                    AI, Ch. 6–7 (strategy for a new age and strategic collisions); Bornet, Malik and Wirtz,
                    Agentic Artificial Intelligence, Ch. 11 (scaling an agent from pilot to enterprise).
                    Reference, not required reading — the note teaches the ideas directly and points you
                    to the source at the place it uses each one.
                    Original source on AI agents, for the research behind the agents you built: Xi, Chen,
                    Guo et al., “The Rise and Potential of Large Language Model Based Agents: A
                    Survey,” arXiv:2309.07864 (2023): arxiv.org/abs/2309.07864
                    A counterweight to disruption forecasts, for why this note treats consultancy
                    projections as projections: Acemoglu, “The Simple Macroeconomics of AI,” NBER
                    Working Paper 32487 (2024); Economic Policy 40(121), 2025:
                    nber.org/papers/w32487

  Before this       Come ready to apply this week’s ideas to your capstone company: know where its
  session           integration backbone stands today, and the one collision it faces — the rival operating
                    model that could move the profit. That is the raw material the session turns into your
                    roadmap, which you draft as homework afterward and carry into Week 12’s Lab 4.




IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                                   1
Where This Week Sits: From One Agent to a Company’s Whole
Transformation
For ten weeks you have been zooming in. Module 1 defined the integration backbone and taught
you to read it as the single source of truth. Module 2 built automation on top of it. Module 3 put
you inside a single agent, its Sense–Plan–Act–Reflect loop and its three keystones of Action,
Reasoning and Memory, and then, last week, showed you what happens when agents multiply
into a team and run at scale. This week the lens reverses. You stop asking how to build the
machine and start asking what the machine does to the business that owns it, and what plan a
board will fund to get that business from where it is to where agentic AI makes possible.

Put the week on the course’s arc before any single idea. The semester moves through four verbs
(integrate, automate, make intelligent, make agentic), and you have now travelled all four. Module
4 opens by zooming out to the enterprise and the economy: this is the week the single- and multi-
agent work of Module 3 becomes a company-wide transformation plan. The question is no longer
“is my agent safe to run?” but “what is the strategic case for building the agentic enterprise at all,
and in what order should a company get there?”

Keep the three threads in view, because the one that leads has changed. Module 3 kept Customer
in front of Operations & Supply Chain and Cash Management, because agents are deployed first
where customers meet the company. Module 4 closes the loop on the third thread. The board-
level argument for any AI investment has to show how it moves cash: how fast cash converts,
how efficiently working capital is used, how much revenue grows. Not cost reduction alone. So
Cash Management leads this week, with Customer close behind, because the disruption stories
that make the strategic case are customer stories at their root.

And keep the four archetypes in mind, because the roadmap looks different at each scale. The
consumer-packaged-goods manufacturer running sales-and-operations planning on SAP will
spend most of its horizon stabilising a backbone that already exists; the mid-market manufacturer
on NetSuite can move faster because its backbone is already unified; the Series-B startup
stitching Stripe, Shopify and QuickBooks might run the whole path in under a year because it has
little legacy to unwind; the fifty-person services firm on HubSpot and Notion may orchestrate two
or three agents and call that its agentic enterprise. The roadmap you will learn is one shape; the
horizon you set on it is yours to defend.

One map still organises the module: the ladder of autonomy, the six-rung scale from fully manual
to fully autonomous that you have climbed since Week 7. Last week you reached the top of Level
3 and leaned toward Levels 4 and 5, where agents coordinate and run unsupervised. This week
asks the strategic question that sits above the whole ladder: when a company can run
autonomous, coordinated agents, what is it actually able to do that it could not do before, and is
that a better version of its old business or a different business altogether? That distinction is the
heart of the entire week.




IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                        2
The Week’s Question: When Is AI a New Business Rather Than a
Better Process — and What Roadmap Will a Board Fund?
Two questions sit inside that one, and the week answers them in order. The first is strategic: how
do you tell the difference between using agentic AI to optimise what you already do and using it
to change what you are? Most companies will tell you they are doing the second when they are
only doing the first, and the gap between those two is where industries are won and lost. The
second question is practical: once you can see the opportunity, what is the credible, fundable path
from today’s integration baseline to tomorrow’s agentic enterprise, the roadmap a board will
actually write a cheque against?

Hold two instincts in tension as you read, the same pair you have carried all semester. The first
is ambition: agentic AI can reinvent a business model, and the companies that see this early
capture value that latecomers never recover. The second is discipline: a board does not fund
excitement, it funds a plan with numbers, phased so that each stage earns the next, and defended
in the language of cash. By the end of this note you should be able to say what separates a
process optimisation from a business-model disruption, lay out the three-phase roadmap that
takes a company from baseline to agentic enterprise, and defend each phase with a rough
estimate of its value, its cost, and its risk.


A Better Process Keeps Your Business; a New One Replaces It
Start with the distinction the whole module turns on, because almost everyone gets it wrong in
the same direction. There are two things a company can do with a new technology, and they are
not the same thing done harder. It can optimise its existing model, running the same business
faster, cheaper, with fewer errors, or it can reinvent the model, changing what it sells, how it
makes money, or who it competes with. Everything you built in Modules 2 and 3 was, at the
company level, optimisation: RPA took cost out of a repetitive step, an agent took judgment-work
off a person. Valuable, but it leaves the business you had. This week is about the other thing.

Westerman and his co-authors draw the line cleanly in Leading Digital. A company creates value
from digital technology in three places (customer experience, operations, and the business model
itself), and the first two improve the business you have while the third can replace it (Westerman
et al., 2014, Ch. 4). Business-model reinvention, they argue, “sometimes involves radically shifting
what you sell, how you sell it, or how you make money from it.” It is the rarest and the riskiest of
the three, and the one executives most often avoid: in their survey, only seven percent said their
digital initiatives were helping launch new businesses. The reason to care anyway is blunt. “Not
paying attention is an even bigger risk,” because if you do not reinvent your model, someone
outside your industry will reinvent it for you.

Westerman names five shapes business-model reinvention takes, and they are worth keeping as
a checklist against your own capstone company. You can reinvent an industry, as Hailo and
Airbnb did by building a platform between two sides of a market that had never been connected
directly. You can substitute your own product when a digital format replaces it, the choice Kodak
refused and Fujifilm made. You can create a new digital business beside your old one, as Nike
did with the connected Nike+ platform. You can reconfigure how value is delivered, as Volvo did
by moving from selling cars through dealers to serving drivers directly through connected-car

IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                     3
services. Or you can rethink the value proposition itself, as the insurer Tokio Marine did by selling
one-day cover for a borrowed car through a phone, insurance priced to a moment rather than a
year (Westerman et al., 2014, Ch. 4). Agentic AI is an engine for all five, because an autonomous
agent can deliver a service continuously, at a unit cost that collapses the economics the old model
assumed.

The collision, and where the profit goes
Iansiti and Lakhani give the same phenomenon its sharper, more frightening name: the collision.
A collision happens “when a firm with a digital operating model targets an application” traditionally
served by a conventional firm (Iansiti & Lakhani, 2020, Ch. 7). The two serve the same customer
need, but they are built on fundamentally different economics. The digital firm scales, learns and
widens its scope without the organisational constraints that cap the traditional one, and so the
collision does not end in a tie. It transforms the industry and moves the profit. The authors warn
that the digital model looks harmless for a long time. It delivers little value at first, which is exactly
why incumbents dismiss it, and then it crosses a threshold and overwhelms them.

Their worked case is the one every strategy student should be able to tell cold, because it is the
pattern this week is really about. Nokia, in 2007, was the quintessential product company: a
marvel of design and manufacturing, pouring eight to fifteen percent of revenue into research,
inventor of most of the features we still use on phones. And within five years of a Forbes cover
asking whether anyone could catch it, it had collapsed, sold to Microsoft for less than a tenth of
its 2007 value (Iansiti & Lakhani, 2020, Ch. 7). It did not lose because its phones were worse. It
lost because Apple and Google were not really selling phones; they were running a single,
consistent software platform that attracted an ecosystem of developers, and the value of that
ecosystem compounded with every app while Nokia’s fragmented product line gathered no such
momentum. The profit in the industry migrated from the hardware Nokia made to the software
layer it could not build, and Nokia, which saw the threat, answered it by making more phones
faster inside the operating model that was already losing.


 Case walkthrough — Nokia and the collision (Iansiti & Lakhani, 2020, Ch. 7)

 The problem                A dominant product company meets rivals who serve the same customer need
                            (a phone in your pocket) through a completely different operating model — one
                            consistent software platform instead of a portfolio of tailored hardware.
 What happened              Apple’s iOS and Google’s Android attracted ecosystems of app developers
                            whose value compounded with scale. Nokia’s fragmented product line
                            gathered no such network. Profit migrated from the hardware layer to the
                            concentrated software layer, and Nokia fell from dominance to irrelevance in
                            under five years.
 The lesson                 A collision is not a better product beating a worse one; it is a different model
                            making the old one’s advantages irrelevant. Optimising the model you have,
                            faster and cheaper hardware, is no defence against a rival reinventing the
                            model. You have to see which layer the profit is moving to.
 The thread                 The business model itself — and, for your capstone, Cash: the profit pool is
                            what moves.


IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                                  4
The pattern is not confined to phones. Iansiti and Lakhani open the same chapter with the travel
industry, where Airbnb and Booking collided with Marriott and Hilton. Airbnb owns almost no
property; it sits on an integrated data platform that matches travellers to a community of hosts,
accumulating network and learning effects while the hotel chains carry the organisational weight
of owning and staffing buildings. In barely a decade Airbnb assembled more lodging capacity than
Marriott built in a century, and the profit in the industry began migrating toward the software layer
that does the matching (Iansiti & Lakhani, 2020, Ch. 7). The hotels did not lose a service battle;
they met an operating model whose economics theirs could not match, and Marriott’s merger with
Starwood was an attempt to rearchitect fast enough to survive it.

The reason this matters for an agentic-AI week, and not just a history of phones and hotels, is
that the same collision is now arriving in services where agents, not apps, are the new operating
model. Consider the perspective McKinsey offers on retail banking: autonomous agents acting on
a customer’s behalf could move deposits to whichever institution offers the best yield,
continuously and without being asked, dissolving the inertia that banks have quietly relied on for
a century. The point is structural. An agent that shops the whole market on a customer’s behalf
is a digital operating model colliding with a traditional one, and a bank reading it as a reason to
improve its app has already lost the argument. The same shape is visible in how the technology
is sold: AWS’s move to embed engineers inside customers to deliver outcomes rather than
advice, announced in 2026 and reported by CNBC and Reuters, is the consulting industry’s own
collision: the advisory model meeting a model that just does the work.



  Optimisation keeps the business you have; reinvention replaces it. A process
  optimisation makes your existing model faster or cheaper; a business-model disruption
  changes what you sell, how you earn, or who you compete with. A collision occurs when a
  rival serves the same need through a different operating model whose value compounds
  with scale, and the profit migrates to the layer the incumbent cannot build. Nokia saw the
  threat and answered it inside the losing model. The first strategic act of this week is telling
  the two apart in your own company.




Advantage Moves from What You Own to What You Learn
If a collision can overturn a dominant firm, the obvious question is where the new advantage
comes from, because it plainly is not the thing the incumbent was good at. Iansiti and Lakhani’s
answer, in the chapter that sets up the collisions, is that the basis of competitive advantage has
moved. For most of the last century, strategy was about managing the resources a firm owned
(its plants, its distribution, its brand), and industry analysis was the tool. In an economy run by
networks and data, they argue, “strategy is shifting to the art of managing the firm’s networks and
leveraging the data that flows through them” (Iansiti & Lakhani, 2020, Ch. 6). Advantage moves
from what you own to what you connect to and what you learn.



IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                       5
Two forces drive this, and keeping them distinct is the whole of the chapter. Network effects
describe value that grows as more participants connect: a marketplace is more useful to each
buyer when it has more sellers. Learning effects describe value that grows as more data flows
through the same connections: an algorithm trained on more interactions makes better
predictions, which attract more use, which produce more data. The two compound. A business
with strong network and learning effects does not show the diminishing returns a traditional
business shows as it grows; its value can rise more steeply the larger it gets. The syllabus gives
that pattern its name for this week: the compounding automation advantage. An agentic enterprise
that learns from every transaction it runs is accumulating a learning effect, and the gap between
it and a slower rival widens rather than closes.

The strategist’s job, then, is not only to create value but to capture it, and Iansiti and Lakhani are
careful that these come apart. A business can create enormous value and keep little of it, bled
away by three forces: multihoming, when customers use you and your rival interchangeably;
disintermediation, when the two sides you connected learn to deal directly and cut you out; and
the absence of network bridging, when you fail to carry your advantage from one network into
another. Their running example is sobering precisely because it is not a triumph: Uber creates
real value, but its network is clustered city by city, both sides multihome freely across apps, and
so its core business struggles to capture the value it creates (Iansiti & Lakhani, 2020, Ch. 6). The
lesson for your capstone is that “we will have better data” is not a strategy until you can say why
that data compounds and why a competitor cannot simply assemble the same.

Make the compounding concrete against an archetype, because this is where the idea stops being
abstract. The consumer-packaged-goods manufacturer running sales-and-operations planning
on SAP has a demand-forecasting agent that learns from every cycle it runs — every promotion,
every stock-out, every correction an experienced planner makes. Each cycle sharpens the next
forecast, which tightens inventory, which frees cash, and the data that drives it is specific to this
company’s products and channels in a way a competitor cannot simply buy. A learning effect is
doing strategic work here: the gap between this manufacturer and a rival still planning in
spreadsheets does not close as both grow; it widens, because one is compounding and the other
is not. The same logic runs the other way as a warning. If the agent’s advantage rests on data
any vendor could supply to anyone, there is no compounding and no lasting advantage, only a
faster version of a commodity.

 Force                     Strengthens advantage when…                          Example
 Network effects           value to each user rises as more users or            Airbnb’s global room network vs. a
                           agents connect to the same backbone                  single hotel chain (Ch. 7)
 Learning effects          every transaction the agent runs sharpens the        Google search improving with each
                           next — data compounds with scale                     query (Ch. 6)
 Multihoming               customers can switch to a rival at no cost, so       riders and drivers using several ride-
 (weakens)                 captured value leaks away                            hailing apps at once (Ch. 6)
 Disintermediation         the two sides you connected learn to deal            freelance marketplaces losing repeat
 (weakens)                 directly and cut you out                             clients once trust is built (Ch. 6)
 Network bridging          you carry data and users from one network            Alibaba bridging commerce data into
                           into an adjacent one                                 financial services via Ant (Ch. 6)
 The forces that strengthen or weaken an agentic enterprise’s advantage, after Iansiti & Lakhani (2020, Ch. 6). Each
                                   row is a question to ask of your own company.


IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                                            6
  In an agentic economy, advantage compounds from data, not assets. Strategy has
  shifted from managing what a firm owns to managing the networks it connects to and the
  data it learns from. Network effects and learning effects compound, so a business built on
  them can show rising rather than diminishing returns to scale, the compounding automation
  advantage. But created value is not captured value: multihoming and disintermediation
  bleed it away. “We’ll have better data” becomes a strategy only when you can say why that
  data compounds and why a rival cannot copy it.




    Figure 1. Optimising the model you have yields diminishing returns; reinventing it with agentic AI can yield
compounding returns that overtake the old model and keep climbing. The crossover is the collision point incumbents
                tend to notice too late. The value curves follow Iansiti & Lakhani (2020, Ch. 6–7).


A Company Doesn’t Leap to Agentic; It Climbs There in Three Phases
Seeing the opportunity is the strategy; getting there is the roadmap, and this is where most
transformations die. Bornet’s sobering figure from the scaling literature is that fewer than one
percent of companies piloting autonomous agents successfully deploy them at scale, a failure
rate that mirrors where intelligent automation stood seven to ten years ago (Bornet et al., 2025,
Ch. 11). The graveyard these projects fall into has a name one of his executives gave it: “a
graveyard of broken bots,” automation that worked in the demo and collapsed in the organisation.
The gap between a pilot that impresses a room and a system a company runs every day is mostly
not a technology gap, and a roadmap that ignores that is a roadmap into the graveyard.

The roadmap this course teaches runs in three phases: Stabilise, then Automate, then
Orchestrate. It is the company-level restatement of the arc you have travelled all semester.
Stabilise is the integrate verb made into a plan: get the integration backbone reliable enough that

IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                                    7
automation has firm ground: one source of truth, clean data, the control and decision points
mapped. Automate is the automate and make-intelligent verbs: layer rules-based and then
cognitive automation onto that stabilised backbone, the work of Modules 2 and 3. Orchestrate is
the make-agentic verb at company scale: coordinated agents running whole processes, the
enterprise you saw in miniature in last week’s warehouse. The phases are not three projects run
in sequence so much as three states a company passes through, each one the precondition for
the next. You cannot orchestrate agents over a backbone that is not stable, for the same reason
you were told in Week 2 not to automate a broken process; the lesson simply reappears one rung
higher. Two cautions keep the roadmap honest. Orchestrate is a phase, not a finish line: once
agents run whole processes, the operating model’s enduring job is to keep absorbing each new
wave of technology as it arrives, which is why the lasting advantage is the operating model itself
rather than any single agent inside it. And the phases are not a licence to freeze today’s business
while you build tomorrow’s; a company runs the model it has well while it builds the one it is
becoming, exploiting what already works through Stabilise and Automate while exploring what is
next through Orchestrate.

The single most important discipline of the week is a vocabulary discipline. You now hold three
different three-part structures, and a board will lose confidence in a team that blurs them. The
company roadmap runs Stabilise, then Automate, then Orchestrate, and it describes what the
company does over the horizon it sets, in months or years. The project method runs diagnose,
then design, then implement, and it describes how your team has worked across the semester,
the milestones of your own capstone. The agent-scaling path from last week runs process
redesign, then deployment sprints, then graduated migration, and it describes how a single agent
reaches production, in weeks. They look alike because each is a disciplined way of not doing
everything at once. But they work at three different scopes, and they are never interchangeable.
Keep them apart on the page and in the room.




 Figure 2. Three three-part structures that recur in this course, kept strictly distinct by scope: the company roadmap
 (what the company does), the project method (how your team works), and the agent-scaling path (how one agent
                 reaches production). Blurring them is the fastest way to lose a board’s confidence.


IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                                            8
Why One Company’s Climb Is Longer Than Another’s
The mechanics of taking any one agent to production — redesign the process first, build in short
sprints, then migrate real traffic in widening slices with a stopping rule — are last week’s lesson,
and they live inside each phase of the roadmap rather than beside it. What this week adds is the
question those mechanics do not answer: how long is the climb, and why is it longer for some
companies than for others? The answer is readiness. A company that has already stabilised its
backbone and scaled automation starts at the edge of the Orchestrate phase; a company whose
backbone is still a tangle of spreadsheets starts at the beginning of Stabilise, with the longest
climb ahead. This is why the four archetypes set different horizons on the same three-phase
shape. The shape is fixed; the distance along it is not. A roadmap that cannot say honestly where
its company is starting from is one a board will not fund, because it cannot cost the climb it is
hiding.



  Stabilise, Automate, Orchestrate — one shape, different horizons. Every company
  climbs the same three phases, each the precondition for the next; how long the climb takes
  depends on where it starts. Keep this company roadmap separate from your team’s
  diagnose-design-implement method and from the single-agent scaling path. A board trusts
  the team that does not blur the three.




A Board Funds a Number, Not a Vision
A roadmap with three phases and a horizon is still only half of what a board needs. The other half
is the number: what each phase costs, what it returns, and what it risks. Westerman’s chapter on
focusing investment is the most practical guide here, and its first instruction is the one teams most
often skip. “Don’t build your business case solely as a series of technology investments. You will
miss a big part of the costs” (Westerman et al., 2014, Ch. 10). The expensive part of an agentic
transformation is rarely the model licence; it is the adoption: the process redesign, the skill-
building, the change management, the governance you learned to design in Module 3. A roadmap
that costs only the technology is a roadmap that will blow its budget in the first phase.

Westerman offers a portfolio lens that maps cleanly onto your three phases. He sorts digital
investments into four kinds: foundational investments, the table stakes without which nothing else
scales, usually too distributed in benefit to be justified by one unit and so funded centrally by
leadership decision; ROI-driven investments, project-based with a clear line to a return;
maintenance investments, which keep the lights on; and early-stage innovation investments,
speculative bets managed like a venture portfolio, where you kill losers early (Westerman et al.,
2014, Ch. 10). Most of your Stabilise phase is foundational, a leadership call rather than a unit-
level business case, because a clean backbone benefits everything and pays back nowhere in
particular. Your Automate phase is mostly ROI-driven, each automation carrying its own return.
Your Orchestrate phase is part ROI-driven and part early-stage, because some agentic bets are
too uncertain for a standard ROI line and belong in a venture frame. Naming which kind each



IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                       9
initiative is tells a board how to judge it, and judging a foundational investment by a unit ROI is
how good transformations get starved.

Westerman’s last practical lever is the one that funds the journey when there is no new budget:
squeeze the old to fund the new. Cost taken out by automating a step in the Automate phase is
cost that can fund the agentic bet in the Orchestrate phase. The phases earn each other not just
technically but financially: each one should release enough value to help pay for the next, which
is exactly the argument that turns a board from sceptical to committed.

Measuring value in cash, not cost
Now the thread that leads Module 4 does its work. Westerman insists that benefits be framed in
business outcomes, “more customer value, higher revenue, or a better cost position,” then
translated into the metrics that drive them (Westerman et al., 2014, Ch. 10). For this course that
framing is specific and non-negotiable: the value of an agentic investment is measured in cash,
in the three levers the module closes on, not in cost reduction alone, which is the lazy default and
the one a board has heard a hundred times. Cash conversion speed: how much faster does cash
move through the business when an agent compresses a cycle? Working-capital efficiency: how
much less cash is trapped in inventory, receivables, or rework when agents coordinate the flow?
Revenue growth: what new revenue does the reinvented model earn that the old one could not?
Customer experience and new markets belong on this list too, but as drivers rather than as the
destination: a better experience and a wider market show up, in the end, as faster cash or new
revenue, which is why the board reads them in cash. A roadmap whose value column reads “$3M
in cost savings” for every phase has failed before it reaches the board; it has answered a question
the board stopped asking a decade ago. A roadmap whose value column shows a cycle
compressing, working capital releasing, and a new revenue line opening has made the board-
level case.

Translate the three levers into one archetype so the move is unmistakable. Take the mid-market
manufacturer on NetSuite running order-to-cash. A cost-only case says: an agent handles invoice
matching, so we cut two roles. A cash case says something a board leans forward for: the agent
compresses the order-to-cash cycle from, say, forty days toward thirty, and every day shaved is
a day’s sales no longer tied up in receivables; cash that was trapped in the cycle is now available
to the business. That is the working-capital-efficiency and conversion-speed levers stated in the
one currency a board allocates in. The cost saving is real and worth naming, but it is the smaller
number; the cash released by a faster cycle is usually the larger one, and it is the number that
reframes an AI project from an IT expense into a treasury decision. Your homework’s value
column should carry that translation for each phase, with the figures drawn from your own
company’s cycle, not borrowed from anyone else’s.




IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                     10
 Phase          What the company        Value (in cash)          Cost (incl. adoption)     Key risk
                does
 Stabilise      Make the backbone       Working capital          Foundational — a          Under-investing here —
                a reliable single       released as rework       leadership call, funded   automating on an
                source of truth; map    and reconciliation       centrally                 unstable backbone (the
                control and decision    fall                                               Week 2 lesson)
                points
 Automate       Layer rules-based       Cash conversion          ROI-driven — each         A “graveyard of broken
                then cognitive          speeds up as cycle       automation carries its    bots” if scaling is treated
                automation on the       times compress           own return; cost the      as technical, not
                stabilised backbone                              adoption, not just the    organisational
                                                                 tool
 Orchestrate    Coordinate agents to    Revenue growth           Part ROI-driven, part     Autonomy outrunning
                run whole processes     from a reinvented        early-stage —             governance — the
                — the agentic           model the old one        managed like a            safeguard families from
                enterprise              could not deliver        venture bet; squeeze      Week 10 must be funded,
                                                                 the old to fund it        not deferred
 The three-phase roadmap as a board sees it — each phase defended on value, cost, and risk, with value stated in
 cash. The exemplars are illustrative of the shape, not figures to copy; your own numbers come from your capstone
                                                      company.




  Figure 3. The three-phase roadmap restates the course arc as a company transformation plan, with value rising
  across the horizon the company sets, each phase defended on value, cost and risk, and value measured in cash
                                         rather than cost reduction alone.




IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                                            11
  A board funds a phased number, not a vision. Build the investment case on business
  outcomes, and cost the adoption (redesign, skills, change, governance), not just the
  technology. Sort each initiative into foundational, ROI-driven, or early-stage, so a board
  judges it the right way: most Stabilise work is foundational, most Automate work is ROI-
  driven, Orchestrate is part venture bet. Squeeze the old to fund the new, so each phase
  helps pay for the next. Measure value in cash — conversion speed, working-capital
  efficiency, revenue — because that is the only language in which an AI investment reaches
  the board’s number.




The Roadmap Is a People Plan Wearing a Technology Plan’s Clothes
If the business case is half of what a board needs, the other hidden half is the admission that the
roadmap will not run itself. Bornet’s own finding was that the gap between a pilot and a scaled
system is organisational, not technical, and Johnson Controls moved fast chiefly because it
already had the organisational alignment the change required: the people, the governance
structures, the operational-excellence culture (Bornet et al., 2025, Ch. 11). Westerman makes the
same point the centre of a whole chapter: “a company’s strategic vision is only as good as the
people behind it” (Westerman et al., 2014, Ch. 6). Transformation, unlike incremental change,
cannot be achieved by a few people working on their own; it needs the engagement of many,
committed first by leaders, then by champions, then by a critical mass.

His case is Pernod Ricard, a highly decentralised global drinks company that ran its
transformation in exactly the phased shape your roadmap describes. The first phase connected
the organisation, wiring nineteen thousand employees onto a shared platform so that good
practice in one market could reach another. Only then did the second phase, which the company
itself called a “digital acceleration roadmap,” build on that foundation, and it was co-created with
a network of digital champions who drove the change locally rather than having it mandated from
the centre (Westerman et al., 2014, Ch. 6). The deputy CEO’s line is the one to carry into your
own thinking: “You don’t do digital because it’s fashionable. You do digital because it has a real
impact on business performance.” The champions were not a communications exercise; they
were how the roadmap actually moved.

A thread from earlier in the course is also paid off here. The organisational muscle that the
Orchestrate phase runs on is the thing you designed in Week 5: the Center of Excellence. The
CoE you built to govern scaled RPA is the same structure that governs scaled agents. It is the
home for shared standards, for the champions who carry the change, and for the governance-by-
policy and governance-by-design distinction you will consolidate in the weeks ahead. When your
roadmap reaches the Orchestrate phase and a board asks “who runs this?”, the honest and
confident answer is the operating model you have been building since Module 2. The
organisational readiness a company needs to move from one phase to the next, the readiness
the syllabus asks you to assess, is precisely this: a backbone stable enough, an automation
capability scaled enough, and a CoE and champion network mature enough to carry the next
layer. A roadmap that assumes the technology is the hard part has mislabelled the risk.



IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                     12
  The hardest part of the roadmap is the organisation, not the technology. Scaling is
  organisational, not technical: the companies that move fastest already have the people, the
  governance, and the culture in place. Transformation needs engagement, leaders, then
  champions, then a critical mass, as Pernod Ricard’s phased, champion-led roadmap shows.
  The organisational muscle the Orchestrate phase runs on is the Center of Excellence you
  designed in Week 5. Assessing readiness to move between phases means assessing the
  organisation, not just the backbone.




The Executive’s Job Shifts from Building the System to Governing Its
Goals
Everything so far produces the roadmap, which fills Section 6 of your board memo. This final
concept produces its opening page, the executive summary, and names the shift in the leader’s
job that the whole module has been circling. When a company can run autonomous agents that
pursue goals on their own, the executive’s role moves from specifying how the work is done to
governing what the system is told to want. You saw the stakes of getting that wrong all through
Module 3: an agent does exactly what you tell it, faster and longer than you are watching, so the
consequential decision is no longer the implementation but the goal. At the enterprise level the
shift is the same, scaled up. A board no longer approves a technology; it approves a set of
objectives it is willing to let autonomous systems pursue. The board’s real work is no longer
approving systems; it is deciding what those systems are allowed to want. We develop the ethics,
accountability and liability of that shift in full in Week 13, in the session on executive leadership
and the human-AI partnership; for now, hold it as the frame for your summary.

To write that summary, borrow Westerman’s discipline for crafting a vision. A transformative
vision, he argues, needs both intent and outcome: “intent is a picture of what needs to change”
and “outcome is a measurable benefit” (Westerman et al., 2014, Ch. 5). His case is Pages Jaunes,
the French directories company whose CEO reframed what the business was. It did not sell thick
paper books; it connected small firms to local customers. He then set a single hard outcome: shift
from under thirty percent digital revenue to over seventy-five percent within five years. The intent
told everyone what the company was becoming; the outcome told them when they had arrived
and let them stop debating how far and how fast. Westerman adds a test for which of your assets
to build the vision on. Are they valuable, rare, hard to imitate, and hard to substitute? A vision built
on an asset a rival can copy is a vision a rival will copy.

Your executive summary is a Pages Jaunes vision for your capstone company, one page, written
last but seeded now. It says what the company has (its backbone, its strategic assets, where it
sits on the four archetypes), what it needs (the collision it faces, the model it must reinvent), and
the three-phase path from one to the other, closing on the ask. The intent is the agentic enterprise
you are describing; the outcome is the cash the roadmap moves. If you can state both in plain
language a board would repeat back to you, you have the seed of Section 1.



IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                        13
  Lead by governing goals, and summarise with intent and outcome. Agentic AI moves
  the executive’s job from specifying how work is done to governing what autonomous
  systems are told to want: the board approves objectives, not implementations. Write the
  executive summary as a transformative vision with both intent (what the company is
  becoming) and outcome (the measurable cash benefit), built on assets that are valuable,
  rare, and hard to copy. That one page, written last but seeded this week, is the seed of
  board-memo Section 1.




Where This Points: The Threads, the Labs, and the Capstone
On the threads, this week put Cash Management in the lead, because Module 4 closes the loop
the course opened in Week 1: the board-level case for any AI investment is made in cash
(conversion speed, working-capital efficiency, revenue), not in cost reduction alone. Customer
stayed close behind, because the disruption stories that make the strategic case are customer
stories at root, and Operations ran underneath both, because that is where the cash is actually
released. Tag your own roadmap by the thread each phase most moves, and expect the value
column to speak in cash.

On the labs, trace the arc one last time. Lab 1 diagnosed your process and marked its decision
points; Lab 2 automated the stable-rules one and broke it; Lab 3 built an agent for the judgment
one and attacked it to failure. Next week — Week 12’s Lab 4, “Govern What You Built” — does
not build; it synthesises, laying your three lab artifacts side by side into one governance brief and
an Intelligent Enterprise Blueprint. This week is the strategic bridge into that synthesis: the
roadmap you draft here is the spine the blueprint hangs on, and the governance you consolidate
in Lab 4 is what keeps the Orchestrate phase fundable rather than reckless.

On the capstone, your homework after this session is a first draft of your three-phase roadmap
(Stabilise, Automate, Orchestrate) with rough value, cost, and risk for each phase, and the value
tied to cash rather than cost reduction alone. It feeds board-memo Section 6 (the Three-Phase
Roadmap) and seeds Section 1 (the Executive Summary), and it fills the roadmap slides of your
final board deck, the phase sequence and the value-cost-risk per phase, plus the executive-
summary slide you will write last. You carry this draft into Week 12’s Lab 4, where the module’s
governance synthesis builds on it. Drafting it now is where you discover which phase you cannot
yet defend with a number, and that is a cheaper discovery here than in front of the board in
December.



  This week drafts Section 6 and seeds Section 1. Cash leads Module 4; your roadmap’s
  value is measured in cash. The lab spine holds: Labs 1–3 built and broke the pieces, Lab 4
  synthesises them, and this week is the strategic bridge. Your homework, a first-draft three-
  phase roadmap with rough value, cost, and risk per phase, tied to cash, feeds board-memo
  Section 6, seeds the Executive Summary in Section 1, and fills the roadmap and executive-
  summary slides of your final deck.


IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                      14
What Comes Next — and What This Note Leaves for Later
Two things are handed forward on purpose. The first is the executive’s job of governing
autonomous systems, which this note named but did not open. In Week 13, the session on
executive leadership and the human-AI partnership is where that becomes concrete:
accountability and liability when an autonomous agent acts, explainability, and the future of the
work itself: which roles AI augments, which it displaces, which judgment stays uniquely human,
and how a company builds human capability alongside the machines. That is the material of
board-memo Section 7, and it is taught in full there, not here.

The second is the final presentation. The roadmap you drafted this week, the agent design you
hardened through the Module 3 checkpoint, and the governance you will synthesise in Lab 4
converge into a single board-style argument: here is the problem, here is the design that closes
it, and here is the phased, costed roadmap to fund. This week’s job is complete when you can tell
a process optimisation from a business-model disruption in your own company, lay out the
Stabilise-Automate-Orchestrate roadmap that takes it from baseline to agentic enterprise, and
defend each phase with a rough value, cost, and risk stated in the language of cash.


Study Questions
Bring reasoned answers; they are designed to be argued with the cases and the roadmap, not
recited.

1. What is the difference between a process optimisation and a business-model disruption, and
   how would you tell, in your own capstone company, which one an agentic-AI investment
   actually is? Use the Nokia collision to sharpen the distinction.
2. Outline the three phases of the strategic roadmap (Stabilise, Automate, Orchestrate) and
   describe the organisational readiness a company must assess before it moves from one
   phase to the next. Why is that readiness organisational rather than technical?
3. How must executive leadership shift when a company runs autonomous agents, from
   implementing technology to governing the goals those systems pursue, and what does that
   shift demand of the board that funds the roadmap?


Running Glossary
Process optimisation vs. business-model disruption. Optimisation makes your existing
model faster or cheaper (customer experience, operations); disruption changes what you sell,
how you earn, or who you compete with (the model itself). The strategic act of Module 4 is
telling them apart (Westerman et al., 2014, Ch. 4).
Collision. What happens when a firm with a digital operating model targets a need traditionally
served by a conventional firm. Because their economics differ, the collision transforms the
industry and migrates the profit — as iOS and Android did to Nokia (Iansiti & Lakhani, 2020, Ch.
7).


IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                  15
Network effects / learning effects. Network effects: value rises as more participants connect.
Learning effects: value rises as more data flows through those connections and sharpens the
algorithms. The two compound (Iansiti & Lakhani, 2020, Ch. 6).
Compounding automation advantage. The widening gap an agentic enterprise opens over
slower rivals because every transaction it runs feeds a learning effect, producing rising rather
than diminishing returns to scale (Iansiti & Lakhani, 2020, Ch. 6; course framing).
Multihoming / disintermediation. Two forces that bleed captured value away: multihoming,
when customers use you and a rival interchangeably; disintermediation, when the sides you
connected deal directly and cut you out (Iansiti & Lakhani, 2020, Ch. 6).
Three-phase roadmap (Stabilise → Automate → Orchestrate). What the company does
over its chosen horizon: stabilise the backbone, automate on it, orchestrate agents across it —
the course arc (integrate → automate → make intelligent → make agentic) restated as a
transformation plan. Board-memo §6 (course framework).
Project method (diagnose → design → implement). How your team works across the
semester — the capstone milestones. Distinct in scope from the company roadmap and from
the agent-scaling path; never interchangeable (course framework).
Agent-scaling path (process redesign → deployment sprints → graduated migration).
How a single agent reaches production inside a phase: redesign the process, build in sprints,
migrate traffic gradually. The mechanics the roadmap borrows, not the roadmap itself (Bornet et
al., 2025, Ch. 11).
Graduated migration. Scaling an agent by routing a widening slice of real volume through it
(e.g., 10% → 25% → 50% → 75% → full), each slice gated by a metric and a stopping rule — a
controlled experiment with a rollback (Bornet et al., 2025, Ch. 11; introduced in Week 10).
Value measured in cash. The board-level test for an AI investment: cash conversion speed,
working-capital efficiency, and revenue growth — not cost reduction alone. The lever Module 4
closes on (course framing).
Digital investment types. Foundational (table stakes, funded centrally by leadership call),
ROI-driven (clear return, project-based), maintenance (keeps the lights on), early-stage
innovation (speculative, managed like a venture bet). Naming which a phase is tells a board
how to judge it (Westerman et al., 2014, Ch. 10).
Intent and outcome. The two halves of a transformative vision: intent is a picture of what
needs to change; outcome is a measurable benefit. The structure of the executive summary
(Westerman et al., 2014, Ch. 5).
Center of Excellence. The operating model, built for scaled RPA in Week 5, that governs
scaled agents — shared standards, champions, governance-by-policy and governance-by-
design. The organisational muscle the Orchestrate phase runs on (Weeks 5 and 10).




IE-GY 9113B · Study Note — Week 11: Agentic AI Disruption + Strategic Roadmap                      16
```
