---
title: Project Development Kit
version: "2.2.0"
updated: 2026-11-26
tags:
  - pdk
  - methodology
aliases:
  - PDK
---

# Project Development Kit — Start Here
*Finka Labs Methodology · ==v2.2.0==*

For the full methodology, stage detail, and philosophy → [[Workflow Overview]]
For observations from active use that may evolve the methodology → [[Field Notes]]

---

## When to Use It — and When Not To

**Use PDK when:**
- You have an idea and want to think it all the way through before starting
- You're coordinating AI-assisted execution and need a context packet that survives between sessions
- The project has enough moving parts that an unstructured plan would lose pieces
- You want a permanent record of *why* decisions were made, not just what they were

**Don't use PDK when:**
- You already know exactly what you're building and you're ready to execute
- The project is small enough that planning takes longer than doing
- You only need ongoing tracking — **PDK ends at planning.** It is not a tracker, and Stage 5's Gantt and check-in log are starter shapes to move elsewhere

> [!tip] The honest test
> If you can already answer "what is this and why does it exist" in two sentences, and nobody is going to ask *why* six months from now, skip the kit and go build.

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

> [!tip] Rather talk it through? *(v2.2.0)*
> Explore and Define can run as a spoken **dialogue** with an AI thinking partner that draws you out, pushes back, and brings in outside examples. Upload [[Dialogue Packet]] to the assistant once, then use the *Dialogue session prompt* in each template. → [[Workflow Overview#Dialogue Mode (added v2.2.0)|Dialogue Mode]]

---

## Reference Projects

> [!example] Add your own examples here
> Populate this section with links to projects in your own vault that have been through the PDK workflow. Good candidates: a strong Functional Spec, a project that exercised the full Explore → Architect arc, a project where the Decisions Log earned its keep.

---

## If Something Goes Wrong

| Symptom | Likely cause | Fix |
|---|---|---|
| "Project index note not found" on instantiating a stage | The index doesn't exist yet, or its filename doesn't match `[Project Name].md` | Create the index from `PDK - Project Index` first; check the filename matches the name you typed |
| "project_type missing" Notice | Index exists but the field is blank | Set it to one of `software` · `hardware` · `mixed` · `operational` |
| `"<name>" is not a project index note` | A different note in the vault shares that name, and the template found it first | Project names must be unique vault-wide — the lookup matches on filename. Rename one, or make the name more specific |
| Wrong sections rendered | `project_type` value doesn't match | Values are lowercase: `software`, not `Software` |
| Conditional sections render with headers but no content | Intentional — the header shows what applies to this type | Fill it in or delete it. Empty scaffolding is deliberate, not a bug |
| Document Registry shows nothing | The Docs.base wasn't copied, or `file.hasTag()` still has the placeholder tag | Copy `Project Docs.base` into the project folder and set its tag to the project's |
| BOM / Wiring templates refuse to run | They're hardware-only by design | They require `project_type: hardware` or `mixed` |

---

## Future Extensions

> [!info]
> - Methodology version history lives in `CHANGELOG.md` at the repo root.

---

*PDK v2.2.0 · [[Workflow Overview]] · [CHANGELOG](../CHANGELOG.md)*
