---
root: true
targets:
  - '*'
globs:
  - '**/*'
---
<!--
  SSOT: Edit .rulesync/ and run `npm run rules:generate`.
  Generated: AGENTS.md and .agents/skills/ (Devin); CLAUDE.md and .claude/ (Claude Code). See rulesync.jsonc targets.
-->
# Project overview

**Line Ref Copy** (`line-ref-copy`) is a VS Code extension that copies the selected lines to the clipboard with line numbers and an optional file path.

[docs/spec.md](./docs/spec.md) is the only specification: promised behavior, release agreements, and the reasons behind decisions. Read the code, tests, and workflows for everything else, and do not copy them into docs. When the spec and the code disagree, the code wins until the spec is corrected; update the spec in the same PR as the behavior it describes.

## Setup and quality gates

Use Node.js 24.

```bash
npm ci
npm run lint
npm run compile
xvfb-run -a npm test   # Linux headless; elsewhere `npm test`
npm run rules:generate # after .rulesync/ edits; must leave no diff
npm ci --prefix .github/comment-check --ignore-scripts
node .github/comment-check/src/cli.mjs --base origin/master
```

Every CI job must pass before a merge. The `protect-master` ruleset decides which ones GitHub enforces.

## Code

- Source is in `src/`; `out/` is compiled output, so do not edit it.
- Match the existing style: `'use strict'`, `import * as vscode from 'vscode'`, no semicolons, lines under 120 characters. Lint does not check the last two.
- Keep changes small and tied to one GitHub Issue.
- Do not commit secrets, tokens, or personal credentials.

## Language

- `README.md`, `docs/`, and identifiers: English
- GitHub Issues, PRs, and commit messages: Japanese
- Code comments: none by default (see the development quality policy below and `.claude/rules/code-quality.md`); write an allowed exception in English

## AI settings

Edit `.rulesync/` only, run `npm run rules:generate`, and commit the generated `AGENTS.md`, `CLAUDE.md`, `.agents/`, and `.claude/` with it. Keep `AGENTS.md` under 16 KiB.

After merging a change to `.devin/blueprint.yaml`, run **Sync** by hand in the Devin UI.
