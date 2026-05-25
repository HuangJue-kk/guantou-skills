# New Skill Guide

Use this guide when creating a new skill for `guantou-skills`.

This is a maintainer-facing document. When another agent is helping add a skill, send it this file first.

## Goal

Create a new reusable skill under `skills/` that is:

- self-contained
- easy to inspect
- useful across agent setups
- not tightly bound to one platform unless necessary

## Required Output

Create or update all of the following:

1. `skills/<skill-name>/SKILL.md`
2. `skills/<skill-name>/agents/openai.yaml` only if an OpenAI-style adapter is useful
3. `README.md` skill index entry

## Naming Rules

- Use short kebab-case names such as `data-check` or `static-showcase-pages`.
- Prefer names based on the job being done, not the temporary project name.
- Avoid product-locked names unless the skill truly depends on that product.

## Structure Rules

- Keep one skill per folder under `skills/`.
- Put the main instructions in `SKILL.md`.
- Put platform-specific adapters under `agents/`.
- Add scripts only when they clearly improve repeatability.
- Avoid deep nesting and unnecessary files.

## Content Rules

- Start with YAML frontmatter: `name` and `description`.
- Explain what the skill is for before describing the workflow.
- Make the workflow ordered and reusable.
- Prefer practical instructions over theory.
- Keep examples short unless longer examples are necessary.

## Default Process

1. Read this guide.
2. Copy `.guantou/skill-template` into `skills/<skill-name>`.
3. Rewrite the template for the actual skill.
4. Add or remove `agents/` files based on real need.
5. Update the skill index in the root `README.md`.
6. Check the diff for accidental unrelated files.

## Publish Process

After the new skill is ready:

1. Review `git status` and make sure only intended files changed.
2. Commit with a clear message, such as `Add <skill-name> skill`.
3. Push to `main` unless asked to use a branch-based workflow.
4. Confirm the GitHub repo contains the new folder and updated README.

Repository:

- [guantou-skills](https://github.com/HuangJue-kk/guantou-skills)

Working location:

- [guantou-skills](/Users/Can/Documents/codeX-setup/guantou-skills)

## Notes For Agents

- Do not rename existing skills unless explicitly asked.
- Do not move unrelated files.
- Do not add heavy framework scaffolding for a simple text-based skill.
- If the new skill is platform-specific, say that clearly in the description.
