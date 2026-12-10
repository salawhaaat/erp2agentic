---
title: Information Fiduciary
type: concept
tags: [concept, ethics, governance, w13, sweetgreen]
description: The duty of trustworthy care a company owes over the data and decisions its agents touch, the ethical floor under the governance model.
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
  - id: lab4-deck
    resource: wiki/project/week12/Lab4-Presentation-Sweetgreen.md
    title: Sweetgreen Lab 4 presentation transcription
---
# Information Fiduciary

An **information fiduciary** is a party trusted with information, bound not to use it against the person who entrusted it. The legal idea comes from doctors and lawyers. Iansiti and Lakhani (2020, Ch. 8) borrow it for firms that run digital systems at scale. A company running autonomous agents on its customers' data, and on their behalf, takes on a similar duty of trustworthy care.[^study-note]

The Week 13 glossary defines it as the duty of trustworthy care a company owes over the data and decisions its agents touch, and the ethical floor under the governance model. Balkin (2016) is the optional reading on the law behind it.[^study-note]

## The commitment

The memo's commitment is to act like a fiduciary. The aim is not only to avoid liability ([[AI Liability]]). It is to be worthy of the trust the agent operates on.[^study-note]

## Applied to the Sweetgreen recovery agent

- The duty covers allergen data and customer data. The Week 13 summary names it, with amplification, as the sharpest ethical fit for our design. Amplification here means one bad swap rule repeated across stores.[^w13-summary]
- The Lab 4 privacy controls are the design side of the duty: limit the order data shared with the agent, and screen customer notes.[^lab4-deck]

Bias and inequality were weak fits for this agent, per the same summary.[^w13-summary]

See [[Decision Tiers]] for who decides when customer data is involved, and [[Governance by Policy vs Design]] for which of these protections the platform provides and which the team must design.

[^study-note]: Week 13 study note, "Governing What You Built" and the running glossary entry for information fiduciary.
[^w13-summary]: Week 13 catch-up summary, "Ethics" bullet under "What it means for our Sweetgreen capstone".
[^lab4-deck]: Lab 4 presentation transcription, S9 (privacy control).
