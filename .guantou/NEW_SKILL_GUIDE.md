# New Skill Guide / 新 Skill 指南

使用这份指南为 `guantou-skills` 创建新 skill。  
Use this guide when creating a new skill for `guantou-skills`.

这是一份面向维护者和协作 agent 的说明文档。以后如果有别的 agent 帮你新增 skill，优先把这份文件发给它。  
This is a maintainer-facing document for collaborative agents. When another agent is helping add a skill, send this file first.

## Goal / 目标

在 `skills/` 目录下创建一个新的可复用 skill，并满足以下要求：  
Create a new reusable skill under `skills/` that is:

- 自包含，尽量不依赖仓库外的隐式上下文  
  self-contained, with as little hidden context as possible
- 易于检查，别人打开目录就能快速理解  
  easy to inspect and understand
- 能跨不同 agent 环境复用  
  useful across different agent setups
- 除非确有必要，不要被单一平台强绑定  
  not tightly bound to one platform unless necessary

## Required Output / 必需产物

至少创建或更新以下内容：  
Create or update all of the following:

1. `skills/<skill-name>/SKILL.md`
2. `skills/<skill-name>/agents/openai.yaml`
   仅当 OpenAI 风格适配层确实有用时再添加  
   Only add this if an OpenAI-style adapter is actually useful.
3. `README.md` 中的 skill 索引项  
   Add a skill index entry in `README.md`.

## Naming Rules / 命名规则

- 使用简短的 kebab-case 名称，例如 `data-check`、`static-showcase-pages`  
  Use short kebab-case names such as `data-check` or `static-showcase-pages`.
- 优先按“它解决什么工作”命名，而不是按临时项目名命名  
  Prefer names based on the job being done, not a temporary project name.
- 除非 skill 真依赖某个平台，否则避免产品绑定型命名  
  Avoid product-locked names unless the skill truly depends on that product.

## Structure Rules / 目录规则

- 每个 skill 在 `skills/` 下占一个独立目录  
  Keep one skill per folder under `skills/`.
- 主说明写在 `SKILL.md`  
  Put the main instructions in `SKILL.md`.
- 平台适配文件放在 `agents/` 下  
  Put platform-specific adapters under `agents/`.
- 只有脚本真的能提升复用性时才加脚本  
  Add scripts only when they clearly improve repeatability.
- 避免无意义的深层嵌套和多余文件  
  Avoid deep nesting and unnecessary files.

## Content Rules / 内容规则

- 以 YAML frontmatter 开头，至少包含 `name` 和 `description`  
  Start with YAML frontmatter containing at least `name` and `description`.
- 先说明这个 skill 是干什么的，再写 workflow  
  Explain what the skill is for before describing the workflow.
- workflow 要有顺序感，并且可重复执行  
  Make the workflow ordered and reusable.
- 优先写实操规则，不要堆太多理论描述  
  Prefer practical instructions over theory.
- 示例尽量短，除非长示例确实必要  
  Keep examples short unless longer examples are necessary.

## Default Process / 默认流程

1. 先读这份指南。  
   Read this guide first.
2. 复制 `.guantou/skill-template` 到 `skills/<skill-name>`。  
   Copy `.guantou/skill-template` into `skills/<skill-name>`.
3. 按真实 skill 需求重写模板内容。  
   Rewrite the template for the actual skill.
4. 根据实际需要保留、修改或删除 `agents/` 文件。  
   Add, update, or remove `agents/` files based on real need.
5. 更新根目录 `README.md` 里的 Skill Index。  
   Update the Skill Index in the root `README.md`.
6. 检查 diff，确认没有误带无关文件。  
   Check the diff for accidental unrelated files.

## Publish Process / 发布流程

当新 skill 准备好之后，按下面步骤发布：  
After the new skill is ready, publish it with the following steps:

1. 检查 `git status`，确保只有预期文件发生变化。  
   Review `git status` and make sure only intended files changed.
2. 用清晰的提交信息提交，例如 `Add <skill-name> skill`。  
   Commit with a clear message such as `Add <skill-name> skill`.
3. 如果没有特别说明，直接推送到 `main`。  
   Push to `main` unless asked to use a branch-based workflow.
4. 到 GitHub 上确认新目录和 README 更新都已经出现。  
   Confirm on GitHub that the new folder and updated README are visible.

仓库地址 / Repository:

- [guantou-skills](https://github.com/HuangJue-kk/guantou-skills)

本地工作目录 / Working location:

- [guantou-skills](/Users/Can/Documents/codeX-setup/guantou-skills)

## Notes For Agents / 给 Agent 的额外说明

- 除非明确要求，不要重命名现有 skill。  
  Do not rename existing skills unless explicitly asked.
- 不要移动无关文件。  
  Do not move unrelated files.
- 对于纯文本型 skill，不要引入很重的框架脚手架。  
  Do not add heavy framework scaffolding for a simple text-based skill.
- 如果新 skill 是平台专用的，请在描述里明确写出来。  
  If the new skill is platform-specific, say that clearly in the description.
