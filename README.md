# Skills

A collection of reusable instructions for coding agents. Each skill has a `SKILL.md` that defines when it applies and how to perform the task. A skill directory can also contain supporting reference files.

## Locally maintained skills

| Skill | Purpose |
| --- | --- |
| [`agent-delegation`](agent-delegation/SKILL.md) | Task ownership, context, and evidence of completion when delegating to another agent. |
| [`coding-guidelines`](coding-guidelines/SKILL.md) | Reversible decisions, scope control, and readable, reliable implementation. |
| [`document-guidelines`](document-guidelines/SKILL.md) | Plain-language maintainer documentation and runnable operator guides. |
| [`python-guidelines`](python-guidelines/SKILL.md) | Python typing, concurrency, and performance. [`greenfield.md`](python-guidelines/greenfield.md) covers dependencies and tooling for new projects. |
| [`user-communication`](user-communication/SKILL.md) | Progress updates, evidence-based reporting, constructive disagreement, and guidance on structuring substantive replies. |

## External skills

| Skill | Source and purpose |
| --- | --- |
| [`modern-web-guidance`](modern-web-guidance/SKILL.md) | Google Chrome's guidance on browser support and web platform features. Bundled snapshot `2026_12_03-43a3eefc` from [upstream v1.0.4](https://github.com/GoogleChrome/modern-web-guidance/releases/tag/v1.0.4). |

## Using the skills

Choose a skill from the table and read its `SKILL.md` before starting the task. Follow links to supporting files when they apply. For Python work, for example, use `python-guidelines` together with `coding-guidelines`; consult `python-guidelines/greenfield.md` when starting a new project.

To use these files with an agent runtime, follow that runtime's instructions for skill discovery and invocation. The `description` in each skill identifies the tasks it covers.

## Format

Each skill is a directory containing `SKILL.md` with YAML frontmatter:

```yaml
---
name: skill-name
description: When this skill applies, plus what it covers.
---
```

The `name` identifies the skill, and the `description` states when to use it. The current skills use only these two frontmatter fields. Optional supporting files live beside `SKILL.md` and are linked from it; for example, [`python-guidelines/greenfield.md`](python-guidelines/greenfield.md) provides defaults for new Python projects.

## Adding a skill

1. Create one directory per skill, containing a `SKILL.md` with `name` and `description` frontmatter.
2. Make the directory name match the skill name, and state when the skill applies in its description.
3. Keep instructions concise and accurate. Link to supporting files instead of duplicating their content.
4. Keep durable guidance separate from temporary plans, work logs, and debugging notes.
5. Add the skill to the relevant table and check that all relative links resolve. For an imported skill, record the upstream source, version, and license.

## License

The repository's own material uses the [MIT License](LICENSE). The imported `modern-web-guidance` material uses the [Apache License 2.0](modern-web-guidance/LICENSE).
