---
title: Project Development Kit
version: "2.3.0"
updated: 2026-11-29
tags:
  - pdk
  - methodology
aliases:
  - PDK
---

# Project Development Kit — Start Here
*Finka Labs Methodology · ==v2.3.0==*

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

> [!info] One-time Obsidian setup *(v2.3.0)*
> 1. Install and enable the **Templater** community plugin. In its settings, set **Template folder location** to the folder where you put this kit's `templates/`.
> 2. Enable the **Bases** core plugin (Settings → Core plugins). The Document Registry and the Sub-Projects view on each index note are Bases views.
> 3. *Optional:* set **Default location for new notes** (Settings → Files and links) to an inbox folder, e.g. `Inbox/`. The templates never treat that folder as a project folder, so a note started there asks which project it's for.

> [!todo] Setup Steps
> 1. Create a new note anywhere and run the **PDK - Project Index** template on it. It prompts for the project name, a **parent project** (none, or an existing project to make this one a sub-project), the **project type** and the project tag. It then creates a folder named after the project — inside your projects folder, or inside the parent's folder for a sub-project — and moves itself there as `[Project Name].md`. The projects folder is `Projects` by default; change the `projectsRoot` line at the top of the template to use another
> 2. Copy `templates/Project Docs.base` into the folder, rename to `[Project Name] - Docs.base`, update the `file.hasTag()` value to the project's tag
> 3. Run each stage template as you enter that stage — each finds its project's index from the folder it's in, reads `project_type`, renders the matching sections, and moves itself to `[Project Name] - [##] [Stage].md` in the project folder
> 4. Create `_resources/` in the project folder for source material (datasheets, PDFs, mockups, a `links.md`) — start it empty
> 5. Open the Explore doc in a Claude session and follow the session prompt

> [!info] How a stage doc finds its project *(v2.3.0)*
> The template walks up from the note's folder to the **nearest folder holding a project index**, so a note in a project subfolder (e.g. `Modules/`) finds it too. A note in your new-notes inbox folder, or anywhere outside a project, gets a list of every project to pick from. If the target file already exists, the template stops before moving or filling the note.

> [!warning] The index note goes first
> Stage templates read `project_type` from it and **refuse to instantiate** if the vault has no project index yet or the field is unset. That's deliberate — it stops a stage doc rendering the wrong shape.

> [!info] Templater templates live in the `templates/` folder at the repo root

---

## Project Types

`software` · `hardware` · `mixed` · `operational` — set once on the index note, drives what every stage doc renders. Detail, and an honest note on which paths are actually battle-tested: [[Workflow Overview#Project Types (added v2.0.0)|Workflow Overview]].

---

## Sub-Projects *(v2.3.0, provisional)*

A large project can split into sub-projects: each is a full PDK project — its own index, stage docs and `project_type` — in a folder inside its parent's. Pick the parent when you create the index. Nothing extra goes in frontmatter: whether a project is a sub-project is read from the folders. → [[Workflow Overview#Sub-Projects (added v2.3.0, provisional)|Sub-Projects]]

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
| "PDK: no project index found" on instantiating a stage | The vault has no project index yet | Create the index from `PDK - Project Index` first |
| A stage template asks "Which project is this document for?" | The note was created outside a project folder (e.g. in your new-notes inbox) | Pick the project; the note moves into its folder. To skip the question, create the note inside the project folder |
| "already exists. Open it instead" | That stage doc already exists in the project | Open the existing doc, or rename it first if you mean to start over. Delete the empty note the template was run on |
| `has no project tag` on instantiating a stage | The index's `tags` list nothing besides `project` | Add the project's own tag. Stage docs use the **first tag other than `project`**, so keep it ahead of any other tags |
| "project_type missing" Notice | Index exists but the field is blank | Set it to one of `software` · `hardware` · `mixed` · `operational` |
| `a note named "<name>" already exists` when creating an index | Project names are unique vault-wide, so cross-doc links and tags stay unambiguous | Pick another name, or make it more specific |
| `"<name>" can't be a note name` when creating an index | The name has a character a filename can't hold | Avoid `\ / : * ? " < > \| # ^ [ ]` |
| `"<folder>" already holds the project index …` when creating an index | A project with that folder already exists there | Pick another name, or another parent |
| `"<folder>" holds 2 project index notes` | Two index notes in one folder, so the template can't tell which project it's in | Keep one project per folder: move the other index into its own folder |
| Wrong sections rendered | `project_type` value doesn't match | Values are lowercase: `software`, not `Software` |
| Conditional sections render with headers but no content | Intentional — the header shows what applies to this type | Fill it in or delete it. Empty scaffolding is deliberate, not a bug |
| Document Registry shows nothing | The Docs.base wasn't copied, or `file.hasTag()` still has the placeholder tag | Copy `Project Docs.base` into the project folder and set its tag to the project's |
| BOM / Wiring templates refuse to run | They're hardware-only by design | They require `project_type: hardware` or `mixed` |

---

## Future Extensions

> [!info]
> - Methodology version history lives in `CHANGELOG.md` at the repo root.

---

*PDK v2.3.0 · [[Workflow Overview]] · [CHANGELOG](../CHANGELOG.md)*
