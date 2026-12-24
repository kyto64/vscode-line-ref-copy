---
name: close-ticket
description: |
  After PR merge: verify issue state, update docs, add closing comment if needed.
  Does not force-close if PR is not merged yet.
targets:
  - claudecode
  - agentsskills
disable-model-invocation: true
devin:
  triggers: ["user"]
allowed-tools:
  - Read
  - Write
  - Edit
  - Grep
  - Glob
  - "Bash(git log*)"
  - "Bash(git diff*)"
  - "Bash(gh issue *)"
  - "Bash(gh pr *)"
---

# Close ticket workflow

Issue number: **$ARGUMENTS**

## Step 1: Verify

1. `gh issue view $ARGUMENTS` — check state (open/closed)
2. Find merged PR with `Fixes #$ARGUMENTS` via `gh pr list --state merged --search "$ARGUMENTS"`
3. If no merged PR and issue still open → **stop** and tell user to merge first.

## Step 2: Docs

Update `docs/spec.md` if the issue changed promised behavior, an agreement, or a decision and the PR did not.

## Step 3: Issue comment

1. If issue is **closed** (via merge): add a short comment summarizing what shipped and doc paths updated.
2. If issue is still open after merge (missing `Fixes #` keyword): ask user to close manually or fix PR template for next time.

## Step 4: Cleanup (optional)

Remind user to remove worktree per **Git worktree workflow** in `AGENTS.md` when done.
