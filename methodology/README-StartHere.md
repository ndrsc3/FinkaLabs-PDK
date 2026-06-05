---
title: Project Development Kit
version: "1.3.0"
updated: 2026-06-05
tags:
  - pdk
  - methodology
aliases:
  - PDK
---

# Project Development Kit — Start Here
*Finka Labs Methodology · ==v1.3.0==*

For the full methodology, stage detail, and philosophy → [[Workflow Overview]]
For observations from active use that may evolve the methodology → [[Field Notes]]

---

## How to Start a New Project

> [!todo] Setup Steps
> 1. Create `Projects/[Project Name]/` folder
> 2. Run the **PDK - Project Index** Templater template inside the folder — it prompts for the project name, auto-fills frontmatter, and renames the file
> 3. Run each stage template as you enter that stage — each prompts for the project name and renames itself to `[Project Name] - 01 Explore.md` etc.
> 4. Copy `templates/Project Docs.base` into the project folder, rename to `[Project Name] - Docs.base`, and update the `file.hasTag()` value to the project's tag
> 5. Open the Explore doc in a Claude session and follow the session prompt

> [!info] Templater templates live in the `templates/` folder at the repo root

---

## The Planning Stages

| Stage         | Template                 | Purpose                                 | Output                   |
| ------------- | ------------------------ | --------------------------------------- | ------------------------ |
| **Explore**   | PDK - 01 Explore         | Get everything out of your head         | Raw notes + exit check   |
| **Define**    | PDK - 02 Decisions Log   | Surface and resolve every open question | Completed Decisions Log  |
| **Specify**   | PDK - 03 Functional Spec | Describe what the product does          | Functional Specification |
| **Architect** | PDK - 04 Architect       | Decide how it gets built                | Technical Design doc     |
| **Build**     | *(repo `docs/`)*         | Implementation                          | Working software         |

→ Full stage detail in [[Workflow Overview]]

---

## Reference Projects

> [!example] Add your own examples here
> Populate this section with links to projects in your own vault that have been through the PDK workflow. Good candidates: a strong Functional Spec, a project that exercised the full Explore → Architect arc, a project where the Decisions Log earned its keep.

---

## Future Extensions

> [!info]
> - **Build layer (`docs/` setup for Claude Code)** — how to seed a repo's docs/ folder at handoff and set up CLAUDE.md for Claude Code sessions. To be documented as a separate kit extension.
> - Methodology version history lives in `CHANGELOG.md` at the repo root.

---

*PDK v1.3.0 · [[Workflow Overview]] · [CHANGELOG](../CHANGELOG.md)*
