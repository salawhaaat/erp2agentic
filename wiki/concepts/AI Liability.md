---
title: AI Liability
type: concept
tags: [concept, liability, governance, moffatt, w13, sweetgreen]
description: Who answers for an autonomous agent's output, the Moffatt v. Air Canada ruling that settled it for a chatbot, and the controls the Sweetgreen recovery design uses in response.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w13/W13_HumanAIPartnership_StudyNote_v1.md
    title: Week 13 study note
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w13/W13_HumanAIPartnership_Slides_v3.md
    title: Week 13 lecture slides
  - id: w13-summary
    resource: wiki/weeks/Week-13-Human-AI-Partnership.md
    title: Week 13 catch-up summary
  - id: final-deck
    resource: wiki/project/week14/Sweetgreen_Dec11_Final_Presentation.pptx
    title: Sweetgreen final deck (Dec 11)
  - id: lab4-deck
    resource: wiki/project/week12/Lab4-Presentation-Sweetgreen.md
    title: Sweetgreen Lab 4 presentation transcription
---
# AI Liability

**AI liability** is who answers for what an autonomous agent says or does. The course's answer is the company that deploys it. An agent's mistake is the company's mistake, legally and not only reputationally. Accountability cannot be delegated to the software.[^study-note]

Two requirements follow:

- **A human-in-the-loop boundary** around any decision that can create a commitment or a liability. See [[Decision Tiers]].
- **Explainability.** When a customer, regulator or court challenges a decision, the company must show how the agent reached it. Otherwise it cannot defend the decision.[^study-note]

## The case: Moffatt v. Air Canada

The Week 13 primary case. It is the first tribunal ruling to hold a company liable for what its chatbot told a customer.[^study-note]

> [!example]- Moffatt v. Air Canada, 2024 BCCRT 149 (decided Feb 14, 2024)
> - In November 2022, Jake Moffatt asked Air Canada's website chatbot about bereavement fares. The chatbot said he could book now and apply for the lower fare retroactively, and it linked to the bereavement policy page. That page said the discount could not be claimed after travel.
> - Air Canada refused the refund. Its defence was that the chatbot was a separate legal entity responsible for its own actions.
> - The British Columbia Civil Resolution Tribunal rejected that argument. The chatbot is part of the airline's website, and the airline is responsible for all information on the site. A customer cannot tell which parts are trustworthy.
> - The finding was negligent misrepresentation: Air Canada failed to take reasonable care to ensure its chatbot was accurate. It was ordered to pay the fare difference, about $650, plus fees and interest.
> - The amount is small. The principle is not: a company cannot treat the agent as the author of its own mistakes.
> - The reasoning carries to agents that act, not only answer. Their mistakes commit money and move processes, so the exposure is larger.[^study-note]

## How the Sweetgreen design answers it

The controls below are the ones the Week 13 summary names as keeping the team out of an Air Canada situation, with the final deck's matching positions.[^w13-summary][^final-deck]

- **Fixed templates.** The fallback message is a fixed template, not free model output.
- **No refund promises.** The path C wording makes no guarantee about a refund or a change.
- **Offer expiry.** A customer's reply must match an offer the company actually made, and that offer must not have expired.
- **Consent before change.** The customer's choice is saved and stock is rechecked before any order change (final deck S9).[^final-deck]
- **Human boundary.** Staff handle allergens, unclear information and unusual cases. Finance reviews refunds above $15 (final deck S8).[^final-deck]
- **Ownership stays with people.** The final deck's own framing: Moffatt shows the cost of misleading chatbot advice, and the proposal keeps ownership and explanations with people (S12).[^final-deck]

**Test status.** The controls are designed, not proven. The saved adversarial test log marks all four cases NOT RUN, and the final deck names the evaluation gap (S9).[^final-deck][^lab4-deck]

See also [[Information Fiduciary]] for the duty that sits above liability, and [[Governance by Policy vs Design]] for which controls are platform settings and which are the team's own.

[^study-note]: Week 13 study note, "When the Agent Is Wrong, the Company Answers".
[^w13-summary]: Week 13 catch-up summary, "Liability angle (Moffatt)" and "Liability and ethics".
[^final-deck]: Sweetgreen final deck, S8, S9 and S12.
[^lab4-deck]: Lab 4 presentation transcription, S9 (proposed controls) and the adversarial evaluation note.
