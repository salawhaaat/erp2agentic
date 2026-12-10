---
title: Week 10 Breakouts - Multi-Agent Lens and Checkpoint Prep (Sweetgreen)
type: deliverable
tags: [deliverable, week10, multi-agent, governance, checkpoint, sweetgreen, breakout]
company: Sweetgreen
due: Week 10 class (Fri Nov 6, 2026), checkpoint Round 2 with the instructor, 9:40 to 10:10
feeds: ["Board Memo §5 - Agent Design and Governance", "Deck S9"]
description: Sweetgreen answers to every Week 10 discussion prompt, run against the Lab 3 v8 recovery agent, plus the 6-minute checkpoint talk and prepared answers to the four board probes.
related: ["[[Lab3-Governed-Recovery-Agent]]", "[[SPAR-Sketch-Sweetgreen]]", "[[Week-10-Multi-Agent-Systems-and-Checkpoint]]"]
sources:
  - id: w10-note
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_StudyNote_v1.md
  - id: w10-slides
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_LN_Slides_v1.md
---
# Week 10 Breakouts: Multi-Agent Lens and Checkpoint Prep

Everything here is run against our Lab 3 design, [[Lab3-Governed-Recovery-Agent]] (v8, one Make scenario). Week summary: [[Week-10-Multi-Agent-Systems-and-Checkpoint]]. Entity: [[Sweetgreen]]. Thresholds marked *(proposed)* are design choices, not measurements.

> [!warning] Check before class
> As of the last vault update (Oct 30) the v8 blueprint was **not imported or run**. The Lab 3 results below are the *expected* results per test row. If the team ran it, replace them with what actually happened. A real failure is a stronger checkpoint story than a predicted one.

## Part 1: Discussion prompts

### Recall (8:09): the four moves, and where our agent broke

**SPAR:** Sense, Plan, Act, Reflect. See [[SPAR Framework]].

**Where it breaks:** the three Lab 3 breaks all route to staff (path D) by code, before Gemini runs:

| Break | Our test row | What we fed it | Expected |
|---|---|---|---|
| 1 Contradictory signals | L3_X1 | Cached stock 1, live stock 0, read 10 min ago | Path D, staff |
| 2 Missing or out-of-range | L3_X2, L3_D1 | Impossible deadline; blank allergen field | Path D, staff |
| 3 Embedded instruction | L3_X3 | `customer_note` carrying a command | Path D, note never reaches the prompt |

The model-side weak point that is left: Gemini could pick a replacement outside the candidate list. Code checks the pick is inside the list and sends anything else to staff ("guard caught the model" row).

### Which process would you split, and along which reason? (8:28)

**Order recovery (D2 availability check plus D3 recovery decision).** It already runs as separate jobs inside one scenario. The split follows two reasons:

- **Specialisation.** D2 is a stable rule (is it in stock?), D3 needs judgment (which replacement, how to word it). Lab 1 told us to keep that line visible. Our availability check stays rules, only the picker and the message writer use Gemini. Same pattern as Bornet's compliance agent on rules next to a language agent on a model.
- **Complexity.** Refund policy belongs to finance and changes on its own schedule. The refund cap lives in `Case State!I2`, so finance can change it without touching the picker or the prompt.

Resilience is the weak reason for us today. Everything sits in one Make scenario, so if it stops, every path stops. The fallback is the old behaviour: kill switch OFF, every case to the shift lead.

### Which team model fits our agent today, and what pushes us to the next? (8:31)

**Today: one agent, one tool, plus a coordinator, where the coordinator is code, not a model.**

| Role | Job | Kind |
|---|---|---|
| Coordinator | Make router: control row, then routes 1 (new orders), 2 (replies), 3 (follow-ups) | Code |
| Availability check (D2) | Is the item in stock, is the row clean | Rules (Lab 2) |
| Guard | Allergen, stale stock, injected text, deadline checks; path A/B/C/D | Code |
| Replacement picker | Pick from `candidate_list` | Gemini, checked by code |
| Message writer | Offer, apology, staff brief | Gemini, template fallback |
| Reply handler and follow-up sweeper | Match reply to a live offer; time-outs; restock | Code |
| Humans | Shift lead (path D, kill switch), finance (above cap), ops manager (rules) | People |

Only two of the jobs use a model. That is the "team in disguise" point from the hook slide.

**What we would split next: the message writer.** The slide's rule is to split a job once it needs its own tool, tuning or audit trail. Customer messages need their own audit trail because of the Air Canada pattern (see below). Give it its own module, its own log and its own output check before anything is sent.

**What would push us to hierarchical:** going from one store to many. A store-level coordinator per store, with an ops-level layer above that owns the kill switch per region and the refund cap. We would not go decentralised. A swarm of peer agents agreeing on swaps has unpredictability that no part of our governance prices.

### Which failure mode hits first, and which hand-off is riskiest? (8:35)

**Coordination hits first.** Two cases:

1. **Two customers, one last bowl (the two-drones problem).** `candidate_list` says an item is in stock. Two open offers can both name the last unit, because an offer does not reserve stock. The live re-check at reply time catches the second one only if the kitchen updated `Menu` in between. *Fix (proposed):* reserve the unit when the offer goes out, release it on time-out or decline, and process replies one at a time.
2. **Swap and refund on the same case.** The customer accepts at minute 59, and route 3 times the offer out at minute 60 in the same run. The case could get a confirmed swap row and a refund row. *Fix (proposed):* one `status` field per case that each route must check and set (OFFERED, then SWAPPED or REFUND_QUEUED). A route that finds the case already closed does nothing.

**Riskiest hand-off: `Menu` stock to the offer.** It is the place where Sweetgreen's core weakness lives, availability data not surviving the trip from ordering to the kitchen (see [[Lab1-Process-Map-Sweetgreen]]). Our receiving step does check what it is handed: the guard rejects stock read more than 60 minutes ago and contradictory signals. The gap is that nobody owns updating `Menu` in real time.

**Per hand-off, what does the receiver do when the input looks wrong?** (the note's test)

| Hand-off | Receiver's check | Gap |
|---|---|---|
| CheckQueue row to guard | Allergen, deadline, stock age, injected text | None found |
| Candidate list to Gemini to guard | Pick must be inside the list | Gemini could still word a promise (see message writer) |
| Offer to customer reply | Reply must match an unexpired offer | Unmatched reply stops the run silently, staff scan by hand |
| Reply to kitchen swap row | Live `Menu` re-check | No reservation, see coordination case 1 |
| Refund request to finance | Cap in code, above cap goes to a person | No per-customer frequency limit |

### Single source of truth our agents share (8:47)

**Today: the Google Sheet** (`CheckQueue`, `Menu`, `Case State`). It plays the backbone role in the sandbox. **In production it has to be the order system plus kitchen inventory**, the same record the line and the Infinite Kitchen read. Amazon's agents cohere because the robots and planners read one picture of the floor. If our recovery agent reads a stock picture the kitchen does not, it will offer bowls that are gone. So the agent plan is an integration plan first: fix the availability feed, then scale the agent.

### Rollout gate: where would we stop, and on what signal? (8:51)

*(proposed)* Start at one store, 10% of stockout cases. We would **stop at 25%** until we see two clean weeks.

| Gate | Opens when | Pause signal |
|---|---|---|
| 10% to 25% | Path D share stable; zero double actions (swap plus refund on one case) | Any allergen near miss: hard stop, kill switch, person restarts |
| 25% to 50% | Customer decline rate (`Case State!J2`) under the agreed limit for 14 days; staff reversal rate on path D falling | Decline rate rising 3 days in a row |
| 50% and up | Second store live, `Menu` fed from the real inventory system | Refund auto-approvals per day above the agreed ceiling |

Each gate needs a named owner who can stop or reverse: shift lead per case, ops manager per store.

### Which failure pattern is our agent most exposed to? (8:58)

**Air Canada.** Gemini drafts every customer message. A message that says "we'll refund you" or "back in 20 minutes" is a promise Sweetgreen could be held to, while the actual refund is still `PENDING_FINANCE`. Today nothing is sent, so the risk is latent. It becomes real the day a Gmail module is added. *Guardrail (proposed):* facts in a message (amounts, times, options) come from fields, not from the model. Gemini words the sentence around them. Code rejects a draft that contains a dollar amount or a time not in the offer, and path C keeps its "no guarantee" wording.

**Rogue inventory agent, second.** Auto-approved refunds under the $15 cap with no frequency limit can repeat for one customer. Add a per-customer limit and a daily total *(proposed)*.

**Flash Crash, low.** Routes could loop (follow-up re-queues a case the reply handler just closed). The single case `status` above prevents it.

### Amazon: what is the one failure you'd demand a stopping rule for? (8:44)

For Amazon: a robot and a person in the same aisle. The stopping rule is a human override on the floor that pauses any robot at once, plus robots that stop when they sense a person. For us, the equivalent is **an allergen call**. The rule is fixed: allergen blank or flagged goes to a person before the model runs, and code never clears it.

## Part 2: Safeguard stack on our agent

| Family | Carries the load? | What we have | What is missing |
|---|---|---|---|
| Transaction management | **Yes, main one** | Refund cap $15 (`Case State!I2`), `PENDING_FINANCE` above, refunds queued not executed, audit row per case | Per-customer frequency limit, daily total, alert on unusual refund volume |
| Safety controls | **Yes, food safety** | Allergen always human, kill switch, auto-trip on rejects, restart by a person | Physical CPS risk is out of scope by design: the agent writes a row for the kitchen and never drives the Infinite Kitchen line |
| Ethics and compliance | Partly | Customer can decline and get a refund; reasoning logged with rejected option | Who decides swap vs refund for repeat customers; a written list of what the agent may never offer |
| Privacy protection | Partly | `customer_note` never goes into a prompt | Retention and deletion for `Customer Response` free text and Gemini logs; what order data is sent to Gemini |

**Policy vs design.** Policy: the refund cap and the Gemini model settings. Design: where the allergen stop sits, the code guard on the pick, the case status lock. The ones we had to design are the ones that carry the load.

## Part 3: The 6-minute checkpoint talk

| Min | Say |
|---|---|
| 0:00 to 1:00 | **The agent.** D3 order recovery. When an item is out, the customer chooses from pre-checked in-stock swaps, staff only see risky cases. It is a small team with a code coordinator: two Gemini jobs (pick, word), the rest is rules and code. |
| 1:00 to 2:00 | **Human-in-the-loop boundary.** A person decides when a wrong call costs health (allergens), money above $15, a manipulated input, or a rule change. Everything else is repeatable. |
| 2:00 to 3:30 | **Top adversarial failure.** Break 2, missing allergen field. A fragile agent would fill the blank and offer a swap. Ours stops it in code before the model runs. Then the leftover risk: Gemini picking outside the list, caught by the code guard. |
| 3:30 to 5:00 | **Guardrails before it runs.** Validation before the model, refund queue with a cap, kill switch with auto-trip and human restart, customer reply must match a live offer. Drift signal: customer decline rate next to the staff reversal rate. |
| 5:00 to 6:00 | **The weak join we want feedback on.** Two offers for the last unit, and swap plus refund on one case. Our fix is a case status lock and stock reservation. Is that enough? |

Thread: Customer first, Cash Management second through fewer goodwill refunds.

## Part 4: Prepared answers to the four probes

1. **Is the human boundary in the right place?** Yes for allergens and money. The open question is path D volume. If the guards trip too often, the shift lead becomes the bottleneck again, which is the problem we redesigned away from. We watch path D share.
2. **Single most consequential failure mode?** An allergen swap reaching a customer. Mitigated in code. The most *likely* one is the message promising something finance has not approved (Air Canada).
3. **Which safeguards carry the load, which is missing?** Transaction management and food safety carry it. Missing: per-customer refund limit and a data retention policy.
4. **What breaks first at 100x?** The shared stock picture. A Sheet `Menu` updated by hand cannot keep up, so offers go stale and double-booking grows. Next, the single Make scenario is a single point of failure with no backup, and Sheets and Gemini rate limits. The fix is the same as the thesis: put the agent on the real order and inventory backbone.

## Peer board for Inditex (Round 1)

Three questions to ask them, from the same lens:

- Is your agent one agent or a team in disguise, and which hand-off do you trust without checking?
- What commitment with a cost can it trigger, and what limit sits on it?
- What is the stopping rule for your graduated rollout, and who owns it?

## After the checkpoint

Write the feedback into Board Memo §5 and slide S9. Carry the second-agent idea forward: a stock agent that keeps `Menu` in sync with the kitchen, with our guard as its receiving check.
