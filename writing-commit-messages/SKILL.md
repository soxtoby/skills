---
name: writing-commit-messages
description: Write Git commit messages when drafting a message, creating a commit, or rewording existing commits.
---

# Writing commit messages

1. Read the diff for the selected change. Use the supplied patch or specified commit/range; otherwise use the staged diff. Account for every meaningful change before choosing the primary user-visible or developer-visible outcome. If the selection is empty, report that there is no change to describe.
2. Apply the user's instructions and repository guidance. Consult recent commit subjects to match the local style.
3. Draft and check the message against the rules below. Finish when its claims match the selected diff, every body line is one the Body rule allows and stays true after the session ends, and its format satisfies the caller.

## Message rules

Write for someone scanning the history long after the session that produced it, who wants to know what each commit is for and why without opening its diff. The message records the commit, so whether the change was tested, run, deployed, or reviewed belongs in the handoff.

- **Subject:** State the primary change in the imperative, at most 72 characters including any prefix, with no trailing period.
- **Body:** Add what the subject can't carry: the few outcomes someone using or building on the change will notice, the motivation, a consequence outside the changed lines, and any change unrelated to the subject. Describe each outcome by what it does, not how: leave mechanics, parameters, edge cases, and file lists to the diff. When an ADR, issue, or design doc holds the reasoning or detail, cite it rather than restate it. Omit the body when the subject is sufficient; otherwise write one short sentence per bullet.
- **Output:** Return only the message, with a blank line between subject and body. Follow an explicitly requested output format instead when provided.
