---
title: Week 13 - Executive Leadership and Human-AI Partnership
type: week-summary
tags: [week-summary, week13, module4, human-ai-partnership, governance, liability, workforce]
description: Catch-up summary of Week 13 (Dec 4): complementary teaming, leading a hybrid team, the workforce transition, the two-layer governance model, Moffatt v. Air Canada, ethical commitments, and the Board Memo §7 homework plus the final quiz and Dec 11 presentation.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w13/W13_HumanAIPartnership_StudyNote_v1.md
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w13/W13_HumanAIPartnership_Slides_v3.md
---
# Week 13: Executive Leadership and Human-AI Partnership

Module 4, Friday Dec 4, 2026, 8:00 to 10:30 AM, 2 MTC Room 802. The last teaching session. Reading: [[W13_HumanAIPartnership_StudyNote_v1|study note]], [[W13_HumanAIPartnership_Slides_v3|lecture slides]]. Previous: [[Week-12-Lab-4-Govern]]. Next: [[Week-14-Final-Presentation]].

## The one-paragraph version

The roadmap from Week 11 and the gates from Lab 4 say what the company builds and in what order. This week adds the layer the roadmap cannot run without: the people who work beside the agents, and who answers when an agent is wrong. Two questions, one subject. What stays human? Who answers for the machine? The course's answer: a person stays in the loop where judgment, accountability and trust cannot be delegated. When an agent errs, the company is liable (Moffatt v. Air Canada). The homework turns this into Board Memo §7 and slide S12. It is the last section built from new material; only the executive summary (§1) is left, written after we present.

## Session clock

| Time | Block |
|---|---|
| 8:05 | Recall of the study note, with discussion prompts |
| 9:10 | Guest: Pratik Chunawala, Principal Architect, AWS (New York), production reality, about 50 min plus Q&A |
| 10:10 | Dec 11 presentation format, final quiz, dates, feedback |

## Key points

**Partnership, not tournament.** Agents bring speed, tireless coverage and consistency. People bring judgment, context and responsibility, the **Humics** (Bornet): genuine creativity, critical thinking (including ethical judgment), social authenticity. The pair beats either alone, but only after calibration. Design job: spend human judgment where it adds something, not everywhere and not nowhere.

**Leading a hybrid team.**
- *Leadership Duality Principle:* agents need clear objectives, parameters and constraints; people need development, context and earned trust. Don't lead agents like people or people like agents.
- The executive's job moves from specifying how work is done to governing what the system is told to want. The board approves objectives, not implementations.
- Trust is earned in stages: Verification, Calibrated, Partnership. The **trust dial** starts the agent in propose-only mode and widens autonomy as it proves reliable. Target is calibrated trust, not blind trust.
- **J-curve:** efficiency dips at first, then rebounds. Name the dip to the board.
- Four leader capabilities: AI literacy, orchestrating a hybrid team, ethical oversight, change management.

**Decision-control allocation** (Bornet Ch. 10, study note Figure 1). Strategic decisions: human decides, agent supports. Tactical: agent recommends, human approves before anything executes. Operational: agent runs within defined limits and escalates the unusual. Where a decision sits is a governance choice. This is the human-in-the-loop boundary from Lab 3.

**Workforce transition, three parts.**

| Part | What happens | Where it lands for us |
|---|---|---|
| Roles that change | Rules-bound work moves to agents; people move to judgment, exceptions and review. Automating entry-level rungs without a new training path hollows out the expert pipeline. | The human-in-the-loop boundary from Lab 3 |
| Roles created | Orchestrators, ethics officers, AI auditors, BigOps roles, automation officer | The [[Center of Excellence]], now governing scaled agents |
| Reskilling | Continuous and hands-on, built on durable capabilities (Change-Ready, AI-Ready, Human-Ready). The adaptation paradox: skills get harder as learning time shrinks. | A standing cost funded across Stabilise and Automate |

The board also chooses: harvest freed capacity as headcount cuts, or reinvest it in reskilling and new work. Only the second keeps the organisation learning.

**Governance model, two layers.**
- *Control layer:* the Week 10 safeguard stack (transaction, ethics and compliance, safety, privacy) placed as Lab 4 gates, each control split into [[Governance by Policy vs Design|policy vs design]]. The design controls are the ones you cannot buy.
- *Organisational layer* (Westerman Ch. 7): committees coordinate, a digital leader drives change, a shared digital unit does the work. For us that unit is the Center of Excellence, which answers "who owns the gate." Controls without an owner are not governance. Governance should not be static, and it is not a brake: guardrails sized to risk with a fast path for low-risk work let a company climb the autonomy ladder faster.

**Liability and ethics.** The company answers for its agent. Two requirements follow: a human-in-the-loop boundary around decisions that create a commitment or liability, and explainability (the decision is challengeable and its reasoning inspectable). Ethical commitments (Iansiti and Lakhani Ch. 8): guard against amplification, bias (selection and labeling, counter with representative data and a ground-truth check), security, control, and inequality. Add the duty of an *information fiduciary* over the data and decisions agents touch, and prefer "democratised automation" over "so-so technology."

## Cases

> [!example]- Moffatt v. Air Canada, 2024 BCCRT 149 (primary case)
> In Nov 2022 Jake Moffatt asked Air Canada's chatbot about bereavement fares. It said he could book now and claim the discount retroactively, and linked a policy page that said the opposite. Air Canada refused the refund and argued the chatbot was a separate legal entity responsible for its own actions. The Tribunal rejected that, held the airline responsible for everything on its site, found it failed to take reasonable care for accuracy (negligent misrepresentation) and ordered about $650 plus fees and interest. Small sum, large precedent. Read in the course as an Act-without-Reflect failure (compare Klarna, Week 8) with a court attached. An agent that acts, not only answers, carries more exposure.

> [!example]- Radiology and pulmonary embolism (Goldsmith-Pinkham, Tan and Zentefis, 2026)
> Over 100,000 scans and nearly 400 radiologists in a real rollout of an FDA-approved AI tool. Radiologists overrode AI-positive findings in about 30% of cases early on and about 12% two years later. The hospital handled 16% more scans with no loss of speed and no change in mortality. The partnership learned to calibrate. Caution: a working paper, with wide variation between radiologists, so it illustrates calibration and does not prove that more agreement is always better.

> [!example]- Smaller cases from the note
> - Insurance claims agents (Bornet): rollout went badly on the people side until the company showed each role how its tasks, skills and career path would change. Anxiety turned positive in six months.
> - Procter and Gamble (Westerman): a bold digital ambition steered nothing until a shared-services unit with a business-first leader and embedded champions was given the mandate.
> - Tella: an employee who taught herself an automation platform and moved from entry-level admin to a senior automation role in four years.
> - NetSuite billing agent and credit analyst: the agent clears routine matches, the analyst spends the day on disputed or high-value accounts.

## Deliverable and dates

**Homework: draft Board Memo §7, Human-AI Partnership, which also feeds storyboard slide S12.** Three parts: workforce transition (roles that change, roles created, reskilling), governance model (safeguard stack as roadmap gates, policy vs design, Center of Excellence as owner), and ethical commitments (accountability and explainability, the five risks, fiduciary duty). Use the Lab 3 human-in-the-loop boundary and worst adversarial failure, and the Lab 4 gates. Fold the gates in; do not write a standalone governance brief or a new structure.

| Date | Item |
|---|---|
| Dec 4 | Final quiz opens (Brightspace) |
| Dec 11 | Final presentation: 15 to 20 min plus 5 min Q&A, all members present, board-style; order assigned in class. Judged on problem framing, design plus governance, and the investment roadmap with value, cost and risk. Slide design is not graded. Quiz closes. |
| After Dec 11 | Team discussion with each team on quiz answers |
| Dec 16 | Executive Board Memo due, per the W13 slides. Includes §1, written last. |

> [!note] Date conflict
> The Week 12 lab slides say the memo is due Dec 14. The Week 13 slides (v3, later) say Dec 16. Confirm on Brightspace before relying on either.

**Final quiz:** three questions on Modules 3 and 4, 300 to 500 word business arguments citing specific cases and frameworks, answered from our own project: (1) SPAR agent and why rules fail, (2) Lab 3 failure, guardrails and governance, (3) roadmap cash metrics and the operating-model argument.

## What it means for our Sweetgreen capstone

Context: [[Sweetgreen]] Order-to-Cash, the D2 availability-check recovery agent built across Labs 2 to 4 ([[Lab3-Governed-Recovery-Agent]], [[Lab2-D2-Scenario-Diagram]], [[Week-12-Lab-4-Govern]]).

- **Decision-control allocation.** Gemini wording offers and the customer choosing a swap is operational (code picks the path, agent runs within limits). Refunds are tactical: the agent only queues a `PENDING_FINANCE` row, finance approves. Allergen cases are strategic: human only, the model never clears them. This maps directly onto §7's three tiers.
- **Policy vs design.** Policy: Gemini temperature and settings, refund cap, platform limits. Design: allergen stop placed before the model, the in-stock pick check, the case lock, kill switch where only a human restarts, customer note never entering a prompt.
- **Liability angle (Moffatt).** Our offer text is a statement the company makes. The offer-expiry rule (reply must match an unexpired offer actually made), the fixed fallback template and the no-guarantee wording on path C are the controls that keep us from an Air Canada situation. Cite this in §7 and the quiz.
- **Roles.** Shift lead moves from clearing every stockout to reviewing path D (judgment and exceptions). New roles for the CoE: an orchestrator who owns the boundary and an auditor who samples offers and refund rows. Name the junior-pipeline risk: store staff learn the craft on routine stockouts.
- **Reskilling and J-curve.** Fund shift-lead and store training in Stabilise and Automate, and expect a dip (more staff reversals, slower first weeks) when the agent widens its share. Pair with the Lab 4 stopping signals.
- **Owner of the gates.** Lab 4 named the ops manager and shift lead. §7 now says the CoE holds the gates, with those people as case and store owners.
- **Ethics.** Bias and inequality are weak fits for D2. Sharpest for us: amplification (one bad swap rule repeated across stores), and the information-fiduciary duty over allergen and customer data.

## Study questions

1. Name one task in our capstone that becomes a partnership. What does each side contribute?
2. What did the falling override rate in radiology show about how the partnership developed?
3. What is the most critical ethical concern with high-autonomy agents, and which governance step addresses it before deployment? Ground it in Moffatt v. Air Canada.
4. Across the semester, where was human judgment most irreplaceable, and where did removing the human create the most risk?

## Key terms

Complementary teaming, Humics, calibrated trust and trust dial, J-curve, Leadership Duality Principle, decision-control allocation, adaptation paradox, [[Governance by Policy vs Design]], governance mechanisms, accountability and liability, explainability, information fiduciary, selection and labeling bias. Full glossary is in the [[W13_HumanAIPartnership_StudyNote_v1|study note]].
