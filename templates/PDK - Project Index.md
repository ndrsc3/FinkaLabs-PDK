<%*
const project = await tp.system.prompt("Project name");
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
const isHardware = projectType === "hardware";
const isMixed = projectType === "mixed";
const isOperational = projectType === "operational";
const hasHardware = isHardware || isMixed;
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project);
-%>
---
title: "<% project %>"
type: project
project_type: <% projectType %>
pdk_version: "2.2.0"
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
<% project %>/_resources/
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

## Document Registry

![[<% project %> - Docs.base]]
