---
title: Sweetgreen Lab 4 Presentation (team deck, Nov 20)
type: team-source
tags: [team-drive, lab4, week12, governance, roadmap, sweetgreen]
description: Text transcription of the team's 11-slide Lab 4 Govern deck: problem, Lab 2 results, agent authority, safeguards, 18-month three-phase roadmap with cash targets, and the two readiness gates.
sources:
  - id: drive-lab4
    resource: "Google Drive: IE-GY 9113B Team 4 / Lab4 / Sweetgreen_Lab4_Presentation.pptx (dated 20 November 2026)"
  - id: binary
    resource: wiki/project/week12/Sweetgreen_Lab4_Presentation.pptx
---
# Lab 4 presentation: Stockout recovery and customer consent

Text transcription of the team deck, `Sweetgreen_Lab4_Presentation.pptx` (binary alongside). Slide text first, then the speaker notes where they carry figures. All operating figures are synthetic; no new operational tests were run. Context: [[Week-12-Lab-4-Govern]], [[Lab2-Automation-Sweetgreen]], [[Lab3-Governed-Recovery-Agent]], [[W10-Breakouts-Sweetgreen]], [[Sweetgreen]].

Notes on S1: present S8 and S9 for the six-minute checkpoint; S3 to S7 are background for questions.

## S2 Main argument (executive summary draft)

Sweetgreen can improve stockout recovery by connecting reliable inventory data with customer-approved alternatives, helping retain orders and reduce refunds. The approach links the process diagnosis to automated availability checks, agent-assisted recovery and a phased rollout. First priority is a reliable integration backbone; broader automation depends on end-to-end testing and a supported financial case.

## S3 Process context and backbone (Memo §2)

Scope is order to pickup. Order and payment records define the purchase; kitchen availability decides whether it can be fulfilled; agreed alternatives must update the order and payment records. Reliable handoffs need shared order IDs, consistent item details and current kitchen availability data. The workflow is a functional hypothesis, not a verified description of Sweetgreen's internal applications, and needs validation with restaurant staff.

## S4 The fulfillment problem (Memo §2)

- Lab 1 sample: 6 problem orders out of 30.
- Estimated impact: $24 staff time plus $20 refunds (total $44).
- Average delay: 18.7 min per problem order (112 late-ready order-minutes over six exceptions).
- Notes: 60 modeled recovery minutes at $0.40/minute = $24. The sample is seeded, not a population estimate. Waste from partial preparation is not counted because the availability check precedes preparation.

## S5 Diagnosis and control points (Memo §3)

Key findings: (1) order recovery is the greatest process friction; (2) D2 availability suits rules-based automation; (3) D3 recovery needs judgment and consent. Condensed map: D1 accepted? (CP1 order spec), D2 feasible? (availability), then prepare and quality check, pickup (CP4 complete). On "No": hold (CP2 issue log), D3 recovery with customer choice (CP3 change; consent, recheck D2). Cancel goes to CP5 cancellation/payment state plus CP6 refund/void record. The remediation-loop cost is unmeasured.

## S6 Availability-check automation (Memo §4)

Tested in Make: approve only when all items match, stock is available, data age is 0 to 60 min, and the order is new with no open issue; otherwise route to staff or data review. Still needed: live stock and duplicate checks, routing failed checks to staff recovery or data repair, keeping recovery decisions and special requests under human review, an audit-sheet row per routing decision. The 60-minute limit is illustrative. Notes (run THREE_OUTCOMES_01, rule three-outcomes-v3, 6 Oct 2026): seven unique orders (H1, H2 normal; B1 unavailable, B2 blocked re-entry, B3 missing availability, B4 stale source, B5 unmatched item); five Make modules (Search Rows, Router, three Google Sheets Add a Row); AutoActions rows 25 to 31 give H1/H2 APPROVE, B1/B2 STAFF_REVIEW, B3/B4/B5 DATA_REVIEW; 30 log rows are repeats of seven orders; naive rules approved four problem cases and dropped B3. Full detail: [[Sweetgreen_Lab2_Postmortem]], [[Sweetgreen_Lab2_Live_Evidence]].

## S7 Automation results and limits (Memo §4)

Original rule: four false approvals and one missing output. Revised workflow: 2 approvals, 2 staff, 3 data reviews; both routine orders passed and all seven have a recorded decision. Illustrative return: $726 baseline less $616 labor and $24 upkeep leaves $86/month of staff capacity; a $96 build gives 1.12-month payback. Inputs: 660 orders/month, 20% exceptions, 45 s manual check, 10 s routine, 15 s extra per exception, 10 min recovery retained, $24/hour, 4 build hours, 1 maintenance hour/month, $0 classroom license.

## S8 Recovery agent and decision authority (Memo §5)

- Current role: Gemini advises staff. Sense (order details, stock freshness, prior exceptions), Plan (recommend an option with reasoning), Act (record advice in the sheet or escalate), Reflect (review against staff feedback).
- Proposed authority: customers approve routine swaps; staff handle allergens, unclear information and unusual cases; finance reviews refunds above $15.
- Proposed coordination: Inventory verifies stock, Recovery recommends alternatives, Follow-up tracks replies, with a shared case record and escalation to staff.
- Caveat: the checkpoint reports seven routed cases and two AI advice cases, but the saved Test_Evidence_Log marks all four cases NOT RUN. This supports advice, not proven customer choice or payment execution.

## S9 Recovery safeguards and rollout risks (Memo §5)

The checkpoint flagged a draft saying "we had to swap it" before consent was confirmed. Proposed controls:

| Control | Content |
|---|---|
| Transaction limits | $15 refund cap, recorded consent, one action per case |
| Choice and explanation | Offer alternatives, explain why an option was excluded |
| Pause and override | Current: data-review and pause routes. Proposed: human-approved restart |
| Privacy | Limit shared order data, screen customer notes |

Stopping rule: three staff rejections in 24 hours pause the agent; a shift lead reviews the cause and authorizes restart; track the rejection rate for declining quality. Consent is a workflow control: record the choice and recheck stock before changing the order. Expansion also needs duplicate protection, offer expiry and manageable review queues. The adversarial evaluation is still NOT RUN; all target controls need implementation and retest evidence.

## S10 Three-phase roadmap and financial targets (Memo §6, proposed 18-month horizon)

| Phase | Main initiative | Cash target | Budget and key risk |
|---|---|---|---|
| Stabilise, months 1-3 | Connect current inventory to order IDs; establish a baseline | Validate the modeled $440/month refund baseline before estimating improvement | $2,000 estimate; stale or conflicting stock data |
| Automate, months 4-9 | Automate stock checks and record consent before changes | $110/month fewer refunds (25% below baseline) | $4,000 estimate; unsafe changes or missing consent |
| Orchestrate, months 10-18 | Coordinate inventory checks, recovery and follow-up through one case record | $220/month fewer refunds in total (50%); measure retained orders separately | $6,000 estimate; duplicate actions or overloaded review queues |

Budgets (total $12,000) and targets are preliminary; Phase 3 includes the Phase 2 benefit. Notes: $20 / 30 synthetic orders x 660 monthly orders = $440 baseline. The $12,000 allowance has no validated ROI at this scale. Retained-order revenue is a separate unvalidated sensitivity (10 x $15 = $150 gross revenue); avoid double counting.

## S11 Readiness gates and decision owners (Memo §6)

| Transition | Readiness criteria | Stopping signal | Decision owner |
|---|---|---|---|
| Stabilise to Automate | 100 pilot decisions reconcile to source records; stale, missing and conflicting data tests route to review; freshness limit approved | An order wrongly approved on uncertain stock, or a decision not logged; send affected orders to staff | Integration and operations leads approve |
| Automate to Orchestrate | Four-week pilot verifies consent, stock rechecks and one action per case; end-to-end tests pass; staff can manage review volume | Any unsafe change, missing consent or repeated action stops the pilot; three staff rejections in 24 hours also pause the agent | Operations sponsor approves expansion; shift lead pauses and restarts; finance approves payment checks |

Advancement requires evidence that the criteria are met; workflow checks and approval rules are governance-by-design. Notes: criteria and owners are proposed, not completed tests. Preserve incident IDs, route work to staff, fix the cause and retest before a human restart. No configured platform guardrail is evidenced. A numerical queue limit still needs defining.
