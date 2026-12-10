---
title: Sweetgreen Lab 2 Sandbox (team Drive version, Oct 30 state)
type: team-source
tags: [team-drive, lab2, lab3, sandbox, ai-suggestions, sweetgreen]
description: Text summary of the team's later Lab 2 sandbox workbook, which adds the Lab 3 sheets (Staff Feedback, Case State, AI Suggestions) and AI columns on AutoActions to the five sheets already in raw/data/datasets.
sources:
  - id: drive-sandbox
    resource: "Google Drive: IE-GY 9113B Team 4 / Sweetgreen Lab 2 Sandbox.xlsx"
  - id: binary
    resource: wiki/project/week9/Sweetgreen-Lab2-Sandbox-Oct30.xlsx
  - id: older
    resource: raw/data/datasets/Sweetgreen Lab 2 Sandbox.xlsx
---
# Lab 2 sandbox, Oct 30 version

The binary is alongside. The older copy in `raw/data/datasets/` has five sheets (Guide, CheckQueue, AutoActions, LocalTests, ROI); this one has eight. Rule and ROI content matches [[Lab2-Automation-Sweetgreen]] and [[Sweetgreen_Lab2_Postmortem]]. Lab 3 context: [[Lab3-Governed-Recovery-Agent]], [[Lab3-Sheet-Setup-Prompts]].

## What is new

- **AutoActions** grows from about 30 rows to 190 and gains four columns: `ai_recommendation`, `ai_reason`, `ai_confidence`, `ai_draft_message`. New rows are re-runs of THREE_OUTCOMES_01 (rule three-outcomes-v3, recorded 27 to 30 Oct), plus `AI_SUGGESTION` rows with the text "Recommendation only. Shift lead decides. Mark ACCEPT or REJECT in Staff Feedback."
- **LocalTests:** naive vs guarded replay, "not a Make run". H1 and H2 APPROVE in both; B1 APPROVE vs REVIEW_UNAVAILABLE; B2 APPROVE vs REVIEW_REENTRY; B3 NO_OUTPUT vs REVIEW_MISSING; B4 APPROVE vs REVIEW_STALE; B5 APPROVE vs REVIEW_INVALID.
- **Staff Feedback:** header only (feedback_id, case_id, suggestion_id, staff_decision, staff_comment, decided_at). No staff decision recorded.
- **Case State:** control row GLOBAL (reject_count 0, automation_status ON, window_hours 24, max_rejects 3), then one row per case (H1, H2, B1 to B5, repeated across runs) with automation_status AI_ACTIVE and reject_count 0. This is the three-rejections-in-24-hours rule from the Lab 4 deck as a sheet.
- **AI Suggestions:** 14 rows, recorded 28 and 30 Oct, for only B1 (O001) and B2 (O002). B1 got SWAP 4 times and HOLD 3 times (confidence 65 to 100); B2 got HOLD 7 times out of 7 (confidence 85 to 100). Typical reasons: B2 "rejected SWAP because status is BLOCKED and prior exception is 1"; B1 SWAP "rejected PARTIAL_CHANGE because the order only has 1 line". Drafts are customer messages, e.g. "we are reviewing your order due to a stockout ... and will update you shortly". One early B1 reason is a visible chain-of-thought leak ("though wait, let me check the HOLD conditions"). The two earliest runs (28 Oct 18:08) returned HOLD at 100 for both cases on the "diet or allergy may be missing" ground. B1 flips between SWAP and HOLD across runs, so the output is not stable at the temperature used.

## Unchanged

ROI sheet: 660 orders/month, 20% exceptions, 45 s manual, $24/hour, 4 build hours; baseline $726, after automation $616, upkeep $24, net $86/month, build $96, payback 1.116 months; refund treatment unchanged (the $44 is not the ROI saving).

The Drive also holds a `TEST`-marked copy of the Lab 1 sandbox with two extra sheets (Approved_Log, Exception_Queue) and a payments sheet that the vault version lacks; it was not ingested.
