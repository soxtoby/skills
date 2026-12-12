---
name: ship
description: Use when taking a branch through review, PR creation, and a babysitting handoff.
---

# Ship

1. Run [review-loop](../review-loop/SKILL.md) on the branch against the PR target. Proceed only when reviewers clear the final changes.
2. Commit any local fixes and push the reviewed changes under the publication rules in [review-feedback](../review-feedback/SKILL.md).
3. Create a PR using [create-pr](../create-pr/SKILL.md).
4. Resolve the babysit environment from the label in the `SHIP_BABYSIT_ENVIRONMENT` environment variable: the current environment when the label matches `t3_environment_read`, otherwise the reachable `t3_environment_links` entry with that label. When the variable is unset or no reachable environment matches, report that and ask the user where to launch.
5. Use `t3_thread_launch`, passing the resolved `environmentId` and that environment's project for this repository, to start a new thread in a new worktree with the PR branch checked out at the published head. Pass the initiating user's GitHub account ID from the current environment, or mark it unknown. Tell the thread to use [babysit](../babysit/SKILL.md) for this PR and the initiator's stack layers.
