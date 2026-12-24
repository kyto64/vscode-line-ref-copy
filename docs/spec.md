# Line Ref Copy specification

This file records what the code cannot tell you: the behavior we promise, the agreements with outside parties, and why we decided things.
For everything else, read the source: `package.json` (manifest and versions), `src/`, `test/`, and `.github/workflows/`.

When this file and the code disagree, the code wins until this file is corrected.
Change this file in the same PR as the behavior or agreement it describes.

## Identity

- Extension id `line-ref-copy`, publisher `kyto64`, published on the Visual Studio Marketplace.
- Derived from [yassh/vscode-copy-with-line-numbers](https://github.com/yassh/vscode-copy-with-line-numbers) (MIT) and maintained separately. `README.md` must keep the credit to yassh, and `LICENSE` must keep both copyright notices.

## Output contract

### Path header

| Command | Header |
|---------|--------|
| `lineRefCopy.withoutPath` | None |
| `lineRefCopy.withFullPath` | Absolute path |
| `lineRefCopy.withRelativePath` | Path relative to the workspace folder that contains the file; the full path when no workspace folder contains it |
| `lineRefCopy.withFileName` | File name only |

When present, the header is the first line: `File: <path>`.
Untitled documents have no path, so every header variant uses the name VS Code gives them, such as `Untitled-1`.

### Lines

- Each line is `<line number>: <text>`. Whole lines are copied even when only part of a line is selected.
- An empty selection copies the line the cursor is on.
- A multi-line selection that ends at column 0 excludes that last line. This matches VS Code's own copy ([#46](https://github.com/kyto64/vscode-line-ref-copy/issues/46)).
- Multiple selections are ordered by start line and separated by a line containing `---`.
- Line numbers are zero-padded to the width of the last copied line number of the last selection in that order.
- Every output line, including the last, ends with the newline of the platform the extension runs on, whatever the source file uses.

### Messages

- After a successful copy, `Copied!` is shown unless `lineRefCopy.showSuccessMessage` is `false` (default `true`).
- With no active editor, `No editor is active` is shown and the clipboard is left alone.
- When writing to the clipboard fails, an error message with the cause is shown.

### Context menu

Only **With Relative Path** is on the editor context menu, and only when text is selected. The other commands are in the Command Palette only.
[#5](https://github.com/kyto64/vscode-line-ref-copy/issues/5) first asked for every command; [#19](https://github.com/kyto64/vscode-line-ref-copy/pull/19) narrowed it to one. The reason was not recorded.

## Out of scope

These were considered and declined. Open a new issue to reconsider one.

- Copying with syntax highlighting ([#7](https://github.com/kyto64/vscode-line-ref-copy/issues/7))
- Numbering lines from 1 instead of the file's line numbers (#7)
- GitHub permalinks with a commit SHA (#7)
- A configurable separator or format (#7)
- Publishing to Open VSX ([#6](https://github.com/kyto64/vscode-line-ref-copy/issues/6))

## Release agreements

### Who does what

Every publish needs kyto's approval. AI agents stop at the version-bump PR; they do not merge it, create tags or GitHub Releases, or publish.

1. A PR updates the version in `package.json` and `package-lock.json`, and adds a `CHANGELOG.md` entry.
2. kyto merges it, then creates a GitHub Release with a new tag `vX.Y.Z` on `master`. Use the `CHANGELOG.md` entry as the notes.
3. The new tag starts `publish.yml`, which waits for kyto's approval in the `release` environment and then publishes.

To publish a tag that already exists, run `publish.yml` by hand with that tag.

### Versioning

- Patch: fixes. Minor: user-visible features and any change to the output format.
- Changes to command IDs, setting keys, or the output format must be called out in `CHANGELOG.md`.
- kyto decides when to drop `preview` and when to release 1.0.
- Mark the GitHub Release as a pre-release while `package.json` has `preview: true`.
- Do not attach a VSIX to the GitHub Release.

### Values fixed by the Marketplace

Publishing uses Trusted Publishing (OIDC), so the repository stores no token. The Marketplace policy names the repository owner `kyto64`, the repository `vscode-line-ref-copy`, the workflow file `publish.yml`, and the environment `release`. Renaming any of them breaks publishing until kyto updates the policy in the [publisher management page](https://marketplace.visualstudio.com/manage).

The `release` environment must keep `kyto64` as a required reviewer.

### Fallback

If Trusted Publishing is unavailable, kyto uploads a VSIX built with `npm run vsce:package` from the publisher management page.

## Decisions

### Runtime and toolchain

- **Minimum VS Code is 1.74.** The reason was not recorded. When raising `engines.vscode`, raise `@types/vscode` with it; Dependabot skips its major and minor updates so that they stay aligned.
- **The `@types/node` major follows the Node major used in CI**, not the latest release. Type checking then matches how we build and test. Dependabot skips its major updates. The oldest supported VS Code runs an older Node, so prefer `vscode` APIs over recent Node APIs in `src/`.
- **Oxlint replaced ESLint** because typescript-eslint did not support TypeScript 7 ([#36](https://github.com/kyto64/vscode-line-ref-copy/pull/36)). Oxlint has no rules for semicolons or line length, so those conventions are not enforced.

### CI and supply chain

- **Actions are referenced by tag and pinned in `.github/workflows/actions.lock`** ([#49](https://github.com/kyto64/vscode-line-ref-copy/pull/49)). The lockfile also covers transitive actions. We accepted two costs: a possibly lower Scorecard pinning score, and container images that the lockfile does not pin.
- **Markdown-only changes skip the CI steps, not the jobs** ([#68](https://github.com/kyto64/vscode-line-ref-copy/issues/68)). A skipped job would leave a required check unreported and block the merge. `check-rulesync` always runs because it validates generated Markdown.
- **Dependencies of `.github/comment-check` are updated by hand.** Dependabot kept failing there with `dependency_file_not_supported` ([#76](https://github.com/kyto64/vscode-line-ref-copy/pull/76)).
- **Conditions for auto-merging workflow PRs** are recorded in [#68](https://github.com/kyto64/vscode-line-ref-copy/issues/68), not here.

### AI settings

- **`.rulesync/` is the source; the generated files are committed.** Never edit the generated files by hand. Edit `.rulesync/` and run `npm run rules:generate`.
- **The rulesync version is pinned exactly.** It released six major versions within five days in October 2026. Bump it deliberately and regenerate in the same PR.
- **`AGENTS.md` stays under 16 KiB** and self-contained.
- **The `grilling` skill is copied from [mattpocock/skills](https://github.com/mattpocock/skills)** at commit `5863806dd4e15c63174bee4e7515a4256792ecfa` (`skills/productivity/grilling/`). The other skills record their source in their own `SOURCE.md`.
