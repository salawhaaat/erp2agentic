---
title: Sweetgreen
type: entity
tags: [entity, company, sweetgreen]
sources:
  - id: lab4
    resource: wiki/project/week12/Lab4-Presentation-Sweetgreen.md
    title: Lab 4 presentation transcription (Nov 20)
  - id: w13-summary
    resource: wiki/weeks/Week-13-Human-AI-Partnership.md
    title: Week 13 catch-up summary
  - id: final-deck
    resource: wiki/project/week14/Sweetgreen_Dec11_Final_Presentation.pptx
    title: Sweetgreen final deck (Dec 11)
---
# Sweetgreen

The capstone company for this course project. A fast-casual restaurant chain. Confirmed as the team's company in Week 2 (an earlier Week 1 exercise used AWS as a throwaway practice drill, not the real company — see [[Sweetgreen-Breakout-Provenance]]).

**Process studied:** Order-to-Cash — customer order, payment, kitchen, prep, verify and pack, pickup or delivery, then transaction complete.

**Stack (as confirmed in the backbone-context note):** Olo for digital ordering, PAR Brink for point of sale, Crunchtime for inventory. A stitched multi-vendor stack, not one unified ERP — closest in spirit to the [[Four Archetypes|mid-market/NetSuite archetype]], though not identical to it.

**Core thesis running through the capstone:** the backbone's weakest point is the handoff between digital ordering channels and kitchen execution (traditional line vs. Infinite Kitchen). Order accuracy and availability information don't reliably survive that handoff.

**Deliverables built on this company:**
- [[Backbone-Context-Note-Sweetgreen]] — Week 1/2 stack, key processes, archetype, primary thread
- [[Context-and-Diagnosis-Brief-Sweetgreen]] — Four Lenses read
- [[Lab1-Prework-Sweetgreen]] — reality brief gating the Lab 1 build
- [[Lab1-Process-Map-Sweetgreen]] — the annotated order-and-payment process map, control points, diagnostic points, friction chain
- [[RPA-Candidate-Scan-Sweetgreen]] — Week 4 automation-candidate scan
- [[Sweetgreen-Public-Research]] — sourced public evidence (filings, incidents, vendor data)

**Related entities:** none yet broken out separately — Olo, PAR Brink, and Crunchtime are referenced as part of the stack above rather than as their own pages, since none of them individually carries enough independent analysis yet to warrant one. Split one out if that changes.

## Capstone arc, Weeks 10 to 14

- **Lab 4 thesis (Nov 20 team deck):** connect reliable inventory data with customer-approved alternatives to retain orders and reduce refunds. Reliable inventory data comes first, and broader automation waits on end-to-end testing and a supported financial case.[^lab4]
- **Lab 4 roadmap, proposed 18 months:** Stabilise (months 1 to 3, $2,000), Automate (months 4 to 9, $4,000), Orchestrate (months 10 to 18, $6,000). Total $12,000, with the targets preliminary.[^lab4]
- **Gate 1, Stabilise to Automate:** 100 pilot decisions reconcile to source records, stale, missing and conflicting data route to review, and a freshness limit is approved. Integration and operations leads approve. Stopping signal: an order approved on uncertain stock, or a decision not logged.[^lab4]
- **Gate 2, Automate to Orchestrate:** a four-week pilot verifies consent, stock rechecks and one action per case, and end-to-end tests pass. Operations sponsor approves expansion, the shift lead pauses and restarts, and finance approves payment checks. Stopping signal: an unsafe, unconsented or repeated action, or three staff rejections in 24 hours.[^lab4]
- **Week 13:** Board Memo §7 (workforce transition, governance model, ethics) was set as homework, to feed slide S12.[^w13-summary]
- **Final ask (Dec 11 deck, S2 and S13):** a $2,000 validation cap for one location, covering 20 hours at $100 per hour. The remaining $10,000 stays conditional on test evidence.[^final-deck]
- **Scenario, not a forecast:** the Phase 3 case is $220 per month fewer refunds against a $440 per month baseline (50%). The deck says the current refund scenario does not justify the full $12,000 rollout, and the figures are scenario estimates, not Sweetgreen's actual volumes or costs.[^final-deck]
- **Evaluation gap:** the saved adversarial test log marks all four cases NOT RUN. The deck calls the advice-to-execution seam the team's weakest point (S9).[^final-deck]
- **Deck:** [[Sweetgreen_Dec11_Final_Presentation.pptx]] (13 slides, presented Dec 11, 2026). Format and grading: [[Board Memo and Storyboard]].

[^lab4]: Lab 4 presentation transcription, S2, S10 and S11.
[^w13-summary]: Week 13 catch-up summary, "Liability angle" and "What it means for our Sweetgreen capstone".
[^final-deck]: Sweetgreen final deck, S2, S9, S10 and S13.
