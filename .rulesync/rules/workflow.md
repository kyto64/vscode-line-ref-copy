---
root: true
targets:
  - '*'
description: "Branches, worktrees, commits, and pull requests"
globs:
  - '**/*'
---
# Git worktree workflow

Do all implementation work, including docs and config changes, in a linked worktree. Never create or switch branches in the main working tree, even when a tool's default instructions say to use `git checkout -b`.

```bash
MAIN_ROOT=$(cd "$(git rev-parse --git-common-dir)/.." && pwd)
WORKTREE="${MAIN_ROOT}-worktrees/<type>-<short-description>"
git fetch origin
git worktree add -b <type>/<short-description> "$WORKTREE" origin/master
cd "$WORKTREE"
```

Reuse the worktree if the branch already has one. After the merge, run `git worktree remove "$WORKTREE"` from the main working tree.

# Branches, commits, and pull requests

- Branch: `<type>/<short-description>`, for example `fix/changes-detect-sigpipe`. Names a tool assigns, such as `claude/...` or `devin/...`, are fine.
- Commit and PR title: Conventional Commits with the issue number, for example `fix(#46): 行全体選択で次の行をコピーしない`. Types: `feat`, `fix`, `refactor`, `test`, `docs`, `style`, `chore`, `ci`.
- Stage files by name; do not use `git add -A`.
- PR base: `master`. Fill in [`.github/pull_request_template.md`](./.github/pull_request_template.md).
- Write `Fixes #<issue>` when the PR completes the issue, or `Refs #<issue>` when work remains.

# GitHub CLI

Use `gh`. Claude Code cloud sessions block GraphQL, so `gh pr` and `gh issue` fail there; use REST instead:

```bash
gh api repos/kyto64/vscode-line-ref-copy/issues/<n>
gh api repos/kyto64/vscode-line-ref-copy/pulls -f title='...' -f head='<branch>' -f base=master -F body=@body.md
```
