---
title: Project Development Kit
version: "2.0.0"
updated: 2026-07-25
tags:
  - pdk
  - methodology
aliases:
  - PDK
---

# Project Development Kit — Start Here
*Finka Labs Methodology · ==v2.0.0==*

For the full methodology, stage detail, and philosophy → [[Workflow Overview]]
For observations from active use that may evolve the methodology → [[Field Notes]]

---

## How to Start a New Project

> [!todo] Setup Steps
> 1. Create a folder for the project
> 2. Run the **PDK - Project Index** template inside it — prompts for the project name and **project type**, auto-fills frontmatter, renames the file
> 3. Copy `templates/Project Docs.base` into the folder, rename to `[Project Name] - Docs.base`, update the `file.hasTag()` value to the project's tag
> 4. Run each stage template as you enter that stage — each finds the index, reads `project_type`, renders the matching sections, and renames itself
> 5. Create `_resources/` in the project folder for source material (datasheets, PDFs, mockups, a `links.md`) — start it empty
> 6. Open the Explore doc in a Claude session and follow the session prompt

> [!warning] The index note goes first
> Stage templates read `project_type` from it and **refuse to instantiate** if the index is missing or the field is unset. That's deliberate — it stops a stage doc rendering the wrong shape.

> [!info] Templater templates live in the `templates/` folder at the repo root

---

## Project Types

`software` · `hardware` · `mixed` · `operational` — set once on the index note, drives what every stage doc renders. Detail, and an honest note on which paths are actually battle-tested: [[Workflow Overview#Project Types (added v2.0.0)|Workflow Overview]].

---

## The Planning Stages

| Stage         | Template                 | Purpose                                 | Output                   |
| ------------- | ------------------------ | --------------------------------------- | ------------------------ |
| **Explore**   | PDK - 01 Explore         | Get everything out of your head         | Raw notes + exit check   |
| **Define**    | PDK - 02 Decisions Log   | Surface and resolve every open question | Completed Decisions Log  |
| **Specify**   | PDK - 03 Functional Spec | Describe what the product does          | Functional Specification |
| **Architect** | PDK - 04 Architect       | Decide how it gets built                | Technical Design doc     |
| **Build**     | PDK - 05 Build           | Generate the handoff, then exit         | Type-specific handoff package |

**Hardware / mixed** projects add two standalone docs alongside the stages: `PDK - BOM` and `PDK - Wiring`.

→ Full stage detail in [[Workflow Overview]]

---

## Reference Projects

> [!example] Add your own examples here
> Populate this section with links to projects in your own vault that have been through the PDK workflow. Good candidates: a strong Functional Spec, a project that exercised the full Explore → Architect arc, a project where the Decisions Log earned its keep.

---

## Future Extensions

> [!info]
> - Methodology version history lives in `CHANGELOG.md` at the repo root.

---

*PDK v2.0.0 · [[Workflow Overview]] · [CHANGELOG](../CHANGELOG.md)*
