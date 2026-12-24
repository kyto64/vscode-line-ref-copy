---
name: spec-lookup
description: |
  Answer questions from repository docs (docs/spec.md first, code when needed).
targets:
  - claudecode
  - agentsskills
disable-model-invocation: false
devin:
  allowed-tools:
    - Read
    - Grep
    - Glob
allowed-tools:
  - Read
  - Grep
  - Glob
---

# Spec lookup

Answer the user's question using repository specifications.

## Search order

1. `docs/spec.md` — promised behavior, release agreements, decisions
2. Code, tests, `package.json`, and `.github/workflows/` for anything the spec does not cover

## Response rules

- Cite file paths for every factual claim from docs.
- If docs and code disagree, state both and note that code is authoritative until docs are updated.
- If unknown, say so and suggest where to document the answer.
