<%*
// ── PDK host block (Obsidian): create the project folder ────────────────────
// A standalone project goes in <projectsRoot>/<name>/; a sub-project goes in
// <parent's folder>/<name>/ (sub-projects are provisional). The note moves
// itself there; projectFolder is that folder. Project names are
// unique vault-wide, and the project tag is unique across project indexes.
const projectsRoot = "Projects";
const tagMax = 30;
const isIndex = f => f instanceof tp.obsidian.TFile && f.extension === "md"
  && app.metadataCache.getFileCache(f)?.frontmatter?.type === "project";
const sandbox = app.vault.getConfig("newFileLocation") === "folder" ? (app.vault.getConfig("newFileFolderPath") || null) : null;
const inSandbox = p => sandbox !== null && (p === sandbox || p.startsWith(sandbox + "/"));
const project = (await tp.system.prompt("Project name"))?.trim();
if (!project) throw new Error("PDK: cancelled — no project name");
if (/[\\/:*?"<>|#^\[\]]/.test(project)) {
  new Notice(`PDK: "${project}" can't be a note name. Avoid \\ / : * ? " < > | # ^ [ ]`, 8000);
  throw new Error(`PDK: invalid project name — ${project}`);
}
const taken = app.vault.getMarkdownFiles()
  .filter(f => f !== tp.config.target_file && f.basename.toLowerCase() === project.toLowerCase());
if (taken.length) {
  new Notice(`PDK: a note named "${project}" already exists (${taken.map(f => f.path).join(", ")}). Project names are unique vault-wide; pick another.`, 10000);
  throw new Error(`PDK: name taken — ${project}`);
}
const indexes = app.vault.getMarkdownFiles().filter(f => isIndex(f) && f !== tp.config.target_file && !inSandbox(f.parent.path))
  .sort((a, b) => a.basename.localeCompare(b.basename));
const parentChoice = await tp.system.suggester(
  ["None — a standalone project", ...indexes.map(f => `Sub-project of ${f.basename}`)],
  ["none", ...indexes],
  false,
  "Parent project?"
);
if (!parentChoice) throw new Error("PDK: cancelled — no parent chosen");
const parentIndex = parentChoice === "none" ? null : parentChoice;
const isSubProject = parentIndex !== null;
const parentProject = isSubProject ? parentIndex.basename : "";
const projectFolder = tp.obsidian.normalizePath(parentIndex ? `${parentIndex.parent.path}/${project}` : `${projectsRoot}/${project}`);
const target = `${projectFolder}/${project}`;
const folderIndexes = (app.vault.getAbstractFileByPath(projectFolder)?.children ?? []).filter(isIndex);
if (folderIndexes.length) {
  new Notice(`PDK: "${projectFolder}" already holds the project index ${folderIndexes.map(f => f.basename).join(", ")}. One project per folder.`, 10000);
  throw new Error(`PDK: folder already has a project — ${projectFolder}`);
}
// ── end host block ──────────────────────────────────────────────────────────
const projectType = await tp.system.suggester(
  [
    "Software — apps, tools, services",
    "Hardware — PCBs, sensors, physical builds",
    "Mixed — code + hardware",
    "Operational — events, courses, logistics, people"
  ],
  ["software", "hardware", "mixed", "operational"],
  false,
  "Project type? (drives which sections every stage doc renders)"
);
if (!projectType) throw new Error("PDK: cancelled — no project type");
const isHardware = projectType === "hardware";
const isMixed = projectType === "mixed";
const isOperational = projectType === "operational";
const hasHardware = isHardware || isMixed;
const usedTags = new Set(indexes.flatMap(f => [].concat(app.metadataCache.getFileCache(f)?.frontmatter?.tags ?? []).flatMap(t => String(t).split(/[\s,]+/)).map(t => t.replace(/^#/, ""))));
let projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '').slice(0, tagMax).replace(/-$/, '');
let tagProblem = "";
for (;;) {
  projectTag = (await tp.system.prompt(`Project tag — lowercase-hyphenated, at most ${tagMax} characters${tagProblem}`, projectTag))?.trim();
  if (!projectTag) throw new Error("PDK: cancelled — no project tag");
  if (!/^[a-z0-9]+(-[a-z0-9]+)*$/.test(projectTag)) tagProblem = ` ("${projectTag}" isn't lowercase-hyphenated)`;
  else if (projectTag.length > tagMax) tagProblem = ` ("${projectTag}" is ${projectTag.length})`;
  else if (projectTag === "project" || usedTags.has(projectTag)) tagProblem = ` ("${projectTag}" is already used by a project)`;
  else break;
}
const date = tp.date.now("YYYY-MM-DD");
await tp.file.move(target);
-%>
---
title: "<% project %>"
type: project
project_type: <% projectType %>
pdk_version: "2.3.0"
stage: explore
stage_status: in-progress
status: active
version: "0.1"
spec_version: ""
started: <% date %>
updated: <% date %>
description: ""
repo: ""
tags:
  - project
  - <% projectTag %>
aliases:
  - "<% project %>"
---

# <% project %>
*Type: `<% projectType %>` · Started <% date %>*

> [!abstract] Brief
> *2–3 sentences. What is this, who is it for, what does it do. Update at each stage transition.*
<%* if (isSubProject) { %>

> [!info] Sub-project of [[<% parentProject %>]] *(sub-projects are provisional)*
> This project lives in its parent's folder. The parent's Key Constraints, its [[<% parentProject %> - 02 Decisions Log|Decisions Log]] and the interfaces declared in its [[<% parentProject %> - 04 Architect|Architect]] carry through here: every stage session reads the parent's docs alongside this project's own. This project keeps its own `project_type`.
<%* } %>

> [!note]- Working Notes
> *Inline TODOs, rabbit holes, and parked thoughts. Keeps the main doc clean while captures live with the project.*
> -

> [!important] `project_type` is load-bearing
> Every stage template reads `project_type` from this file's frontmatter and refuses to instantiate without it. Valid values: `software` · `hardware` · `mixed` · `operational`.
>
> **To change it mid-project:** record the change in [[<% project %> - 02 Decisions Log]] first (prior type, new type, reason, date), *then* edit the field here, then re-instantiate any in-progress stage doc that needs newly-applicable sections. The log captures the *why* so future sessions understand the scope shift.

---

## Key Constraints

*The things Claude must never violate. Curated from [[<% project %> - 02 Decisions Log]]. Populate during Define.*

—

---

## Current Focus

*What's actively being worked on. Update at the start of each session.*

→

---

## Open Questions

*Unresolved items not yet in the Decisions Log.*

- [ ]

---

## Future Explorations

*Adjacent project sparks and ideas that came up during this work — not Phase 2 deferrals, not the project itself, but worth keeping the trail to.*

-

---

## Project Resources

*Source material that informs the planning — PDFs, datasheets, images, sketches, exported docs, vendor pages, reference repos. Lives in a `_resources/` folder inside this project's folder.*

```
<% projectFolder %>/_resources/
```

> [!tip] Convention
> Create the folder when you have something to put in it — it can start empty. Stage sessions point Claude at specific files inside it. For material Claude can't open natively (proprietary formats, large binaries), keep a `links.md` in there listing external references with one-line descriptions, so a fresh session has an index of what context exists.
>
> **What goes in:** datasheets, regulations, papers, manuals, mockups, photos, wiring sketches, spreadsheets, draft BOMs, exported CAD/board files, vendor quotes.
> **What stays out:** the PDK stage docs themselves, and Build-stage artifacts destined for the target repo.

---

## Handoff Notes

*Populated when project moves to Build. Records what was decided at handoff and where Build lives.*

—
<%* if (isOperational) { %>

> [!warning] The `operational` path is provisional
> Unlike the software and hardware paths, this one has **never been run against a real project**. Its sections (Work Breakdown, Schedule Outline, Resource and Delegation Plan, Deliverable Owners, Gantt) were adapted from an external fork of the PDK rather than derived from Finka Labs practice — they are a hypothesis about what operational planning needs, not a tested shape.
>
> Treat the templates as a starting point and **expect to fight them**. When a section is wrong, missing, or in the wrong place, that's the template's fault, not yours — log it in `methodology/Field Notes.md` and change the doc to suit the project. This first run is what promotes the path from provisional to real.
<%* } %>
<%* if (hasHardware) { %>

---

## Hardware Artifacts *(hardware / mixed)*

*Standalone hardware docs that churn independently of the stage docs.*

- [[<% project %> - BOM]] — parts, sourcing, verification status, procurement
- [[<% project %> - Wiring]] — block diagram + signal table (planning layer; EDA schematic lives in the repo's `hardware/`)
<%* } %>

---

## Sub-Projects

*Only if this project has sub-projects — leave it empty otherwise. Sub-projects are provisional: log the first real use in `methodology/Field Notes.md`.*

A sub-project is a full PDK project — its own index, stage docs, `_resources/` and `project_type` — created from `PDK - Project Index` with this project picked as its parent, so it lands in a folder inside this one. The decomposition is decided in [[<% project %> - 01 Explore|Explore]] (§The Sub-Projects) and recorded in [[<% project %> - 02 Decisions Log|the Decisions Log]]; the contracts between sub-projects live in [[<% project %> - 04 Architect|Architect]] §Cross-Sub-Project Interfaces.

```base
filters:
  and:
    - type == "project"
    - file.inFolder(this.file.folder)
    - file.path != this.file.path
properties:
  file.name:
    displayName: Sub-Project
  project_type:
    displayName: Type
  stage:
    displayName: Stage
  status:
    displayName: Status
  updated:
    displayName: Updated
views:
  - type: table
    name: Sub-Projects
    order:
      - file.name
      - project_type
      - stage
      - status
      - updated
```

### Out of Sub-Project Structure

*Workstreams that stay at this level instead of becoming a sub-project: procurement, scheduling, reporting, cross-cutting compliance, one-off coordination with no deliverable of its own.*

-

---

## Document Registry

![[<% project %> - Docs.base]]
