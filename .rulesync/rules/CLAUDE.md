---
root: true
targets:
  - '*'
globs:
  - '**/*'
---
<!--
  SSOT: Edit .rulesync/ and run `npm run rules:generate`.
  Generated: AGENTS.md and .agents/skills/ (Devin); CLAUDE.md and .claude/skills/ (Claude Code). See rulesync.jsonc targets.
-->
# Project overview

**Line Ref Copy** (`line-ref-copy`) — VS Code extension that copies the current selection to the clipboard with line numbers (and optional file path). Fork maintained at [kyto64/vscode-line-ref-copy](https://github.com/kyto64/vscode-line-ref-copy); upstream by [yassh](https://github.com/yassh/vscode-copy-with-line-numbers).

## Setup and quality gates

Node.js 24 (matches CI). Devin environment: `.devin/blueprint.yaml`.

```bash
npm ci
npm run lint
npm run compile
xvfb-run -a npm test   # Linux headless; elsewhere `npm test`
npm run rules:generate # after .rulesync/ edits; must leave no diff
node .github/comment-check/src/cli.mjs --base origin/master # after npm ci --prefix .github/comment-check
```

CI required checks: `build` and `comment-check` (`.github/workflows/ci.yml`), and `check-rulesync` (`.github/workflows/check_rulesync.yaml`).

## Tech stack

- Runtime: VS Code Extension API (`vscode` module)
- Language: TypeScript (compile to `out/`)
- Clipboard: `vscode.env.clipboard.writeText` (no native `copy-paste` module at runtime)
- Quality: Oxlint + TypeScript 7; CI in `.github/workflows/ci.yml` (compile, lint, `xvfb-run` tests); supply-chain: Actions pinned by `.github/workflows/actions.lock`, Dependabot, OpenSSF Scorecard
- Issue tracking: GitHub Issues + `gh`
- AI settings: rulesync (`.rulesync/` → `npm run rules:generate`)

## Documentation (SSOT)

[docs/spec.md](./docs/spec.md) is the only specification: promised behavior, release agreements, and the reasons behind decisions. Read the code, tests, and workflows for everything else, and do not copy them into docs. When the spec and the code disagree, the code wins until the spec is corrected; update the spec in the same PR as the behavior it describes.

User-facing install/usage summary remains in [README.md](./README.md).

## Development workflow

Ticket-driven development using GitHub Issues.

Skills live under `.rulesync/skills/` (SSOT). This repo’s `rulesync.jsonc` generates **Devin-facing outputs** (`agentsmd` rules + `agentsskills` skills) and **Claude Code outputs** (`claudecode` rules + skills → `CLAUDE.md`, `.claude/skills/`); Cursor/Codex outputs are not generated here (differs from [aidd-template-lean](https://github.com/kyto64/aidd-template-lean)).

- `@skills:start-ticket <issue-number>` — start issue, plan, implement, open PR
- `@skills:address-pr-feedback <pr-number>` — address review feedback
- `@skills:close-ticket <issue-number>` — post-merge docs update
- `@skills:spec-lookup` — answer from `docs/spec.md` (code when needed)

### Devin

- Project rules: `.rulesync/rules/` (all `root: true`) → `npm run rules:generate` → single root `AGENTS.md`
- Skills: `.rulesync/skills/` → `npm run rules:generate` → `.agents/skills/*/SKILL.md`
- Environment: `.devin/blueprint.yaml` (Node 24, xvfb + VS Code test libraries, `npm ci`, lint/build/test knowledge); after merging a change to it, run **Sync** by hand in the Devin UI

## AI settings changes

Edit `.rulesync/` only, then `npm run rules:generate`. Commit `.rulesync/`, `rulesync.jsonc`, **`AGENTS.md`**, **`.agents/skills/`**, **`CLAUDE.md`**, and **`.claude/`**. Keep `AGENTS.md` under 16 KiB.

## Language

- `README.md` and `docs/`: English
- GitHub Issues and PRs: Japanese
- Code comments: do not add them by default (see the development quality policy below and `.claude/rules/code-quality.md`); when an allowed exception comment is needed, write it in English
