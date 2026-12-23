# code-review

A reusable review skill for evidence-based code review, change verification, and review-finding follow-up.

## Contents

- `SKILL.md` — the skill entry point.
- `agents/openai.yaml` — OpenAI skill metadata.
- `references/high-risk-checklists.md` — high-risk review checklists.
- `references/ui-and-surface-cases.md` — reusable UI and surface-migration checks.

## Installation

Link this repository into a skills directory recognized by your agent runtime:

```sh
ln -s /path/to/code-review ~/.codex/skills/code-review
```

The skill is intended for reviews of PRs, branches, uncommitted changes, implementation self-checks, and review-finding fixes. Project-specific rules belong in the target repository's `AGENTS.md`.

## License

MIT. See [`LICENSE`](LICENSE).
