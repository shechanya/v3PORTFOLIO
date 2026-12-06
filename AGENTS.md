# Agent operating contract
Read PRD.md, DECISIONS.md and PROGRESS.md before work. Read the approved task specification. The product owner approves scope; ChatGPT prepares architecture/specifications and reviews; Codex implements.

- If no approved specification exists for a major feature, stop and propose a plan; do not implement. Ask about ambiguity or conflicting decisions.
- Work only within the approved task and branch. Do not introduce dependencies, change architecture, redesign unrelated UI, or alter requirements without approval.
- Preserve existing behavior and use small, reviewable changes. Do not overwrite unrelated user edits.
- Never commit secrets, private information, or invented portfolio claims. Do not expose API keys client-side. Do not deploy, merge, push, or run destructive commands without explicit authorization.
- Follow existing conventions. Prefer reusable accessible components and structured content; avoid premature abstractions.
- Run applicable lint, type checks, tests and build; report exact commands and outcomes. Never claim checks ran when they did not.
- Report changed files, rationale, implementation details, screenshots if available, known limitations, and learning concepts. Update PROGRESS.md with implementation evidence, but mark review/approval pending until owner approves. Do not mark proposed decisions accepted.
- For major features, require scope, exclusions, acceptance criteria, technical approach and owner approval before editing.
