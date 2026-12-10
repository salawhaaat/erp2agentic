---
title: Discussion Forum 3 - Post
type: deliverable
tags: [deliverable, discussion-forum, sweetgreen, lab3, governance]
description: Discussion Forum 3 post on where the human-in-the-loop boundary belongs in the Lab 3 recovery agent, the most dangerous failure mode, and governance-by-design over governance-by-policy.
due: "Post Thu Nov 19, 2026; two replies by Mon Nov 23"
sources:
  - id: w11-slides
    resource: raw/data/markdown/course-weeks/w11/W11_AgenticRoadmap_Slides_v2.md
    title: Week 11 slides (Forum 3 prompt, slide 29)
---
# Discussion Forum 3 - Post

> Prompt (W11 slides): drawing on your Lab 3 agent, argue where the human-in-the-loop boundary belongs for a consequential decision and name your most dangerous failure mode. Then take a position: platform guardrails (governance-by-policy) or your own frameworks (governance-by-design), and what your case shows about the cost of getting the boundary wrong. 300-350 words. Built from [[Lab3-Governed-Recovery-Agent]] and [[W10-Breakouts-Sweetgreen]].

**Where the human stays**

My Lab 3 agent handles a Sweetgreen stockout: a paid order is missing an ingredient. Code checks the case first, Gemini picks a replacement and words the offer, the customer chooses (swap, wait or refund), and finance pays. I put the human-in-the-loop boundary in four places: an allergen flag or a blank allergen field, a refund above a $15 cap, input that looks manipulated (instruction-like text in the customer note, or stock records that contradict each other), and any change to the rules themselves. Everything else goes to code plus the model. My test is the cost of a wrong call. A bad swap costs a $12 bowl. A wrong allergen call costs someone's health, and no refund undoes that.

**The most dangerous failure mode**

The most consequential one is an allergen swap reaching a customer, so code routes any flagged or blank case to staff before the model runs. The most likely one is quieter: a message that promises what finance hasn't approved. Air Canada's chatbot invented a refund policy and a tribunal held the airline to it. In my agent, Gemini drafts the apology while the refund still sits in a PENDING_FINANCE queue. One sentence like "your refund is on the way" turns a draft into a commitment. The fix is to keep facts (amounts, times, options) in fields and let the model only word the sentence around them.

**Policy or design**

I side with governance-by-design. Platform settings gave me low model temperature and a stored refund cap. They don't know what an allergen is or which stock record to trust. The controls that carry the load are the ones my team defined: the allergen stop placed before the model, the check that Gemini's pick is on the in-stock list, and one named owner for the kill switch. Policy is the floor, not the boundary.

**The cost of getting it wrong**

Klarna drew the line too far toward the agent and turned back to human staff. Draw it too far toward humans and you get my Lab 2 design, where every stockout waited for the shift lead. Both mistakes cost money.
