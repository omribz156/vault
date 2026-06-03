# Skill Conventions

Vault skills should be small, public-safe, and easy to inspect.

## Structure

Use:

```text
skills/<category>/<skill-name>/SKILL.md
```

Optional support folders:

```text
references/
templates/
scripts/
```

Use `references/` for detailed workflow guidance. Use `templates/` for starter files that a skill can copy or adapt. Use `scripts/` only when a repeated operation should be deterministic.

## Frontmatter

Every skill needs YAML frontmatter:

```yaml
---
name: skill-name
description: "Short routing phrase. Use when the user asks for the concrete thing this skill does."
---
```

Rules:

- `name` must be unique.
- `description` must be a non-empty string.
- Quote descriptions.
- Keep descriptions short enough for routing.
- Put workflow detail in the body or references, not the description.

## Writing Style

- Operational over inspirational.
- Facts and guardrails over generic advice.
- Human checkpoints where user judgment matters.
- Public-safe: no private session facts, secrets, names, or screenshots unless intentionally public.

## Validation

Run:

```bash
scripts/validate-skills
```

Optional local hook:

```bash
git config core.hooksPath hooks
```
