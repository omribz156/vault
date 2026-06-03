# Vault Agent Instructions

This repo stores public-facing agent skills and small helper scripts.

## Rules

- Keep skills small, operational, and reusable.
- Keep frontmatter valid YAML with non-empty `name` and `description`.
- Skill descriptions should be short trigger text, not full documentation.
- Put long workflow detail in `references/`.
- Put reusable starter files in `templates/`.
- Do not add private user/session facts to public skills.
- After editing skills, run `scripts/validate-skills`.
- Use real folders for now; do not introduce symlinks unless requested.
- Do not push unless explicitly asked.

## Layout

```text
skills/<category>/<skill-name>/SKILL.md
scripts/
docs/
.claude-plugin/
```
