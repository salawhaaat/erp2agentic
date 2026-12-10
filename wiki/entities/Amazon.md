---
title: Amazon
type: entity
tags: [entity, company, case-study, week10, cyber-physical]
description: Amazon's fulfilment network as the Week 10 cyber-physical system case, from Kiva to Proteus to Sequoia, and the shared integration backbone that lets digital and physical agents cohere.
sources:
  - id: study-note
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_StudyNote_v1.md
  - id: lecture-slides
    resource: raw/data/markdown/course-weeks/w10/W10_MultiAgent_LN_Slides_v1.md
---
# Amazon

The Week 10 primary case for a cyber-physical system (CPS): digital agents directing physical robots in a fulfilment centre. Used in [[Week-10-Multi-Agent-Systems-and-Checkpoint]] and [[Multi-Agent System]].

**The problem:** coordination at a scale no human dispatcher could hold. A large fulfilment centre runs many machines that must route around each other, around inventory and around people, without collisions or deadlock.

> [!example]- Case narrative: Kiva, Proteus, Sequoia
> - **2012:** Amazon acquires Kiva Systems. Early machines work in fenced-off zones on fixed routes, kept apart from people because they cannot sense them (GeekWire, 2022).
> - **By 2022:** about 520,000 drive units, still behind the fence.
> - **Proteus:** Amazon's first fully autonomous mobile robot, built with its own safety, perception and navigation technology to work among people. It moves carts of packages through shared space rather than a cage (GeekWire, 2022). The study note reads this as the Level 1 to Level 3 jump, made physical.
> - **Sequoia:** an orchestration layer of integrated robotics systems that coordinates mobile robots and robotic arms. Amazon says it identifies and stores inventory up to 75% faster and cuts order-processing time by up to a quarter (Amazon, 2023). These are Amazon's own figures, not measurements from the course.

**The lesson:** the robots and planning agents cohere only because they read and write one shared, authoritative picture of the warehouse. The integration backbone, the single source of truth from Week 1, doubles as the communication layer. A disagreement about reality in a CPS becomes a collision.

**The open question:** Amazon has faced sustained scrutiny over warehouse injury rates and the pace its automation sets. Amazon disputes this and points to safety gains and new roles. The course asks students to report the capability and the open question together, not to settle the dispute.

**Thread:** Operations & Supply Chain leads, with Customer close behind (a fulfilment floor that coordinates cleanly is a promise kept to the customer).

**Governance use:** for a human on a shared floor, the stopping rule is a human override that pauses any robot at once, plus robots that stop when they sense a person. See [[Multi-Agent Safeguards]] (safety controls family).
