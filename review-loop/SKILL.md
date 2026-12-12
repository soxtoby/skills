---
name: review-loop
description: Use when reviewing changes with sub-agents and addressing their findings before handoff or publication.
---

# Review loop

Run up to five rounds, including the initial review. Leave publication to the calling workflow.

1. Prepare the same brief for each reviewer. Include the intended outcome, the full current diff, prior fixes, and reasons for declining findings. For a branch, use `git diff <target>...<head>` plus any in-scope uncommitted changes, including new files.
2. Run fresh, independent, read-only `delegate_task` reviews in parallel using the latest Astra and latest Fable where available. Default to `high` reasoning effort unless otherwise specified. Ask reviewers to verify fixes, flag regressions, and reopen settled findings only with new evidence. Request concrete findings or an explicit all-clear.
3. Wait for every review to finish. Stop successfully when all reviewers clear the current changes and no decisions are pending. A missing or failed review cannot count as approval.
4. Combine overlapping findings and apply [review-feedback](../review-feedback/SKILL.md), including its approval and validation rules. Resolve pending decisions before the next round. Repeat with the updated changes and dispositions.

After handling round five, stop even if fixes still need review. If reviewers haven't cleared the final changes, report outstanding objections and unreviewed fixes to the caller.
