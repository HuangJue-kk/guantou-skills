# guantou-skills

Reusable AI and agent skills by Guantou.

This repository is a growing collection of portable skill folders, prompts, and lightweight agent-facing assets. It is designed to stay platform-friendly, easy to inspect, and easy to extend over time.

## What lives here

- reusable skill folders under `skills/`
- agent-specific adapters when needed, such as `agents/openai.yaml`
- a private maintainer kit under `.guantou/` for creating and publishing new skills

## Skill Index

| Skill | Focus | Path |
| --- | --- | --- |
| `static-showcase-pages` | Build polished presentation-style static websites that can replace slide decks | `skills/static-showcase-pages` |

## Repository Layout

```text
skills/
  static-showcase-pages/
    SKILL.md
    agents/
      openai.yaml

.guantou/
  NEW_SKILL_GUIDE.md
  skill-template/
    SKILL.md
    agents/
      openai.yaml
```

## Add A New Skill

1. Follow `.guantou/NEW_SKILL_GUIDE.md`.
2. Copy `.guantou/skill-template` into `skills/<your-skill-name>`.
3. Update the frontmatter, name, description, and workflow in `SKILL.md`.
4. Keep the skill self-contained and practical.
5. Add an agent adapter only when it is actually useful.
6. Add the new entry to the Skill Index in this README.

## Conventions

- Keep each skill in its own folder.
- Prefer simple, readable structure over deep nesting.
- Default to portable text assets first; add scripts only when they clearly help.
- Avoid tying a skill to a single agent product unless the skill genuinely depends on it.

## License

This repository is released under the MIT License. See [LICENSE](./LICENSE).
