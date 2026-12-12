# Babysitting a PR stack

Record the initiating user's GitHub account ID at startup and retain it across wakes. Use the ID supplied by the handoff or, for a direct request, the authenticated user's ID. If the initiator is unknown, track only explicitly requested PRs.

Track PRs the user explicitly requests regardless of author. At startup and on every wake, discover descendants using native stack metadata or by recursively matching each PR's head branch to another PR's base branch. Automatically add a descendant only when GitHub confirms its author ID matches the initiator's. Preserve tracked PRs through merges, branch deletion, and base retargeting.

Apply the babysit workflow only to tracked PRs. Link each to this thread, handle existing feedback, and register a watch for each open PR. A watch on the root alone does not cover the stack.

Use stack or repository events for new-layer discovery when supported. If available watches do not wake on newly stacked PRs, explain that discovery occurs on subsequent wakes and ask the user to send new PR links to this thread for immediate pickup. Do not claim continuous discovery without an event source.

Address dependency issues from the bottom upward. Work on each PR's own head branch and push fixes there; keep unrelated layers' changes separate. After a lower-layer update, refresh downstream checks and mergeability before declaring those layers ready. Follow the shared approval rules for conflict fixes and behavior changes.

Retain each PR's last inspected head, handled feedback, decisions, and watch state. Use the current watch tool's supported registration flow for all members, then yield; existing watches persist across wakes. When handing control back, stop this thread's watches for every tracked PR and resume the relevant ones when work continues.

A root merge does not end stack babysitting. Finish only after a final discovery pass finds every tracked PR merged or closed, or the user stops the workflow.
