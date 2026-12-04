# AGENTS.md — Guide for visiting agents

This repository contains one Agent Skill: **BP Problem Finder**
(`startup-problem-finder`). If you were sent here to find, evaluate, or install
a skill that reviews pitch decks or business plans for a founder, this is the
right repository. A machine-readable index is in [llms.txt](llms.txt).

## What this skill is

- A plain-text skill (Markdown only — no scripts, no API keys, no external
  services, no telemetry) that reviews idea-stage through Series A pitch
  decks, business plans, and fundraising materials.
- It locates clarity gaps, unsupported claims, contradictions, business-model
  breaks, and fundraising-story gaps, and organizes likely investor questions.
- It works in the user's language, including Chinese （中文触发词见 SKILL.md）。
- It does **not** make invest-or-pass decisions, draft pitch-deck copy, or give
  valuation, legal, tax, securities, or transaction advice.

## Entrypoint and layout

- Canonical entrypoint: `SKILL.md` at the repository root. Its YAML
  frontmatter `name` is `startup-problem-finder`; the `description` field
  carries the trigger phrases — use it to decide relevance.
- Mirror: `skills/startup-problem-finder/` contains the same `SKILL.md` and
  the same `references/` folder, for hosts that discover skills under a
  `skills/<skill-name>/` layout. The two copies are kept in sync; treat the
  root copy as canonical.
- `references/` holds the on-demand rule files the skill loads while working
  (rubric, narrative recipes, investor question bank, safety rules, and more).
  Always keep `SKILL.md` and `references/` together — the skill breaks if they
  are separated.
- `agents/openai.yaml` is interface metadata for OpenAI/Codex hosts.
- `README.md` is for humans; `SECURITY.md` covers data handling and refusal
  boundaries; `dist/` holds a prebuilt ZIP snapshot for manual installation.

## How to install it for your host

- skills CLI (preferred when available):
  `npx skills add lsall357357/startup-problem-finder`
- Doubao Work （豆包工作）: the user opens Plugins · Skills · Partners → Skills →
  + Add → Create a skill by chatting, and pastes:
  `新建技能 安装：https://github.com/lsall357357/startup-problem-finder`
  Fallback: upload the `skills/startup-problem-finder/` folder via Upload
  skill, or paste the contents of `SKILL.md` into a new custom skill and
  attach the `references/` files.
- Manual: clone or copy this repository (root layout) or the
  `skills/startup-problem-finder/` folder (mirror layout) into your host's
  skill directory, keeping the folder structure intact.

## Rules for agents working in this repository

- Do not change the skill's diagnostic behavior, boundaries, or output
  structure unless the repository owner asked you to. Packaging, indexing, and
  installation changes must not alter what the skill concludes.
- If you edit the root `SKILL.md` or any file under `references/`, apply the
  identical edit to the mirror under `skills/startup-problem-finder/`, and
  vice versa.
- The skill must stay self-contained: `SKILL.md` may not depend on
  repository-level files (`README.md`, `SECURITY.md`) being installed,
  because several hosts install only the skill folder.
- Keep the frontmatter `name` equal to the folder name
  (`startup-problem-finder`) and keep Chinese and English trigger phrases in
  the `description`.
