---
title: Discussion Forum 1 - Post
type: deliverable
tags: [deliverable, discussion-forum, sweetgreen]
description: Discussion Forum 1 post on the Sweetgreen availability-check leak, with the obliterate-and-redesign call.
---
# Discussion Forum 1 - Post

Revised 2026-11-19: lens changed from Frustration to Quality to match the Lab 1 tag ([[Lab1-Process-Map-Sweetgreen]]) and the [[Four Lenses]] table, and the control-point register added as evidence. Body is about 324 words.

**The leak**

The step that leaks most is the availability check before the kitchen starts cooking (D2, "can the order be prepared as specified?"). It reads from two sources, a live system and a nightly legacy cache, and they don't always agree. In my sandbox, 6 of 30 orders hit that mismatch. They cost 60 extra staff minutes and $20 in refunds, about $44 in modeled exposure, and ran 18.7 minutes late on average.

**Lens and thread**

The Quality lens surfaces it. The check acts on wrong data and the error lands on someone else: staff hold the order, call the customer, and send it back into the kitchen. It rings the Operations and Supply Chain thread, with Customer close behind, because the customer is the one who waits.

**My call: obliterate and redesign**

I would not adopt the platform standard here. The yes/no rule is fine; the input feeding it is the problem. I would drop the nightly cache as a decision source and rebuild the check around one live availability state, with a freshness gate that holds any order when sources disagree. Leaving the step alone means automating a rule that is wrong by construction, because it would faithfully act on yesterday's numbers. That is paving the cow path.

**The central claim**

My diagnosis mostly bears it out. Sweetgreen runs Olo for ordering, PAR Brink for POS and Crunchtime for inventory. Nothing in that stack forces a nightly batch; syncing tools like these is ordinary integration work. A stale cache survives when nobody owns menu availability across channels. My own control-point register shows it: six control points each have a named owner, and menu availability isn't among them. That is a management gap wearing a technology costume.

The limits: the nightly batch was a curveball I chose, and the data is synthetic, so I haven't proven Sweetgreen's real systems lag. If a legacy source truly lacks a live feed, that constraint is genuine. It still argues for a freshness gate, not for accepting the lag.
