<%*
const project = await tp.system.prompt("Project name");
const indexFile = tp.file.find_tfile(project);
if (!indexFile) {
  new Notice(`PDK: project index note "${project}" not found. Create it from "PDK - Project Index" first.`, 8000);
  throw new Error(`PDK: project index not found — ${project}`);
}
const fm = app.metadataCache.getFileCache(indexFile)?.frontmatter ?? {};
if (fm.type !== "project") {
  new Notice(`PDK: "${project}" is not a project index note (frontmatter type must be "project").`, 8000);
  throw new Error(`PDK: not a project index — ${project}`);
}
const projectType = fm.project_type;
if (!projectType) {
  new Notice(`PDK: project_type missing from "${project}". Set it in the index frontmatter (software | hardware | mixed | operational) before instantiating stage docs.`, 8000);
  throw new Error(`PDK: project_type missing — ${project}`);
}
const isSoftware = projectType === "software";
const isHardware = projectType === "hardware";
const isMixed = projectType === "mixed";
const isOperational = projectType === "operational";
const hasCode = isSoftware || isMixed;
const hasHardware = isHardware || isMixed;
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project + " - 03 Functional Spec");
-%>
---
title: "<% project %> — Functional Spec"
type: project-doc
project_type: <% projectType %>
pdk_version: "2.2.0"
stage: functional-spec
status: draft
version: "0.1"
project: "<% project %>"
date: <% date %>
updated: <% date %>
author: ""
tags:
  - pdk/spec
  - <% projectTag %>
aliases:
  - "<% project %> Functional Spec"
  - "<% project %> Spec"
---

# <% project %> — Functional Specification
*v0.1 · ==Draft== · <% date %> · Type: `<% projectType %>`*

| | |
|---|---|
| **Prepared by** | |
| **Intended for** | Technical implementation / Claude build sessions |
| **Project Index** | [[<% project %>]] |
| **Decisions Log** | [[<% project %> - 02 Decisions Log]] |
| **Resources** | `<% project %>/_resources/` |

---

## Session Prompt

> [!example] Use this to start a Specify session
> I'm ready to write the Functional Specification for **<% project %>**. Read [[<% project %>]], [[<% project %> - 01 Explore]], and [[<% project %> - 02 Decisions Log]], then synthesize them into a structured Functional Spec following the format below — describe *what* it does, not *how*. Every significant product question should already be answered in the Decisions Log; flag anything that isn't.<%* if (hasHardware) { %> This is a hardware project — the "what" includes measurable physical behavior (timing, brightness, throughput, runtime, environmental range), so state those as numbers with units wherever they're known.<%* } else if (isOperational) { %> This is an operational project — focus on deliverables, milestones, roles, and success criteria rather than software modules.<%* } %> Source material lives in `<% project %>/_resources/` — read what's relevant directly.

> [!check] Before you start — verify the stage you're building on
> Re-read [[<% project %> - 02 Decisions Log]] as it stands now, not as remembered: Open Items empty or explicitly deferred, and no `decided` entry contradicted by a later one. If it's stale, fix it first — a stage built on a stale doc inherits its errors.

> [!note]- Working Notes
> *Inline TODOs, rabbit holes, and parked thoughts. Keeps the main doc clean while captures live with the project.*
> -

---

## Table of Contents

1. [[#1. Purpose]]
2. [[#2. Goals]]
3. [[#3. Core Product Principles]]
4. [[#4. Users and External Entities]]
5. [[#5. Functional Modules Overview]]
6. [[#6. Functional Requirements]]
7. [[#7. Core Workflows]]
8. [[#8. Suggested Data Entities]]
9. [[#9. Permissions and Roles]]
10. [[#10. Non-Functional Requirements]]
11. [[#11. Implementation Roadmap]]
12. [[#12. Success Criteria]]
<%* if (hasHardware) { %>
13. [[#13. Hardware Subsystems]]
14. [[#14. Performance Constraints]]
<%* } %>
<%* if (isOperational) { %>
13. [[#13. Deliverables and Milestones]]
<%* } %>

---

## 1. Purpose

*One to three paragraphs. What is this <%* if (hasHardware) { %>thing<%* } else if (isOperational) { %>effort<%* } else { %>application<%* } %>? What problem does it solve? Who is it for? What domains does it cover?*

---

## 2. Goals

### 2.1 Primary Goals

*What does success look like? What must this do well?*

### 2.2 Secondary Goals

*Nice-to-haves. Important but not defining.*

### 2.3 Out of Scope

> [!warning] Out of Scope
> *Explicitly list what this does ==NOT== do. This is as important as what it does.*

---

## 3. Core Product Principles

> [!abstract] Non-Negotiables
> The rules the product must follow. Push back on any implementation decision that violates these.

- *Manual entry must always be possible for all record types*
- *Automation reduces workload but never blocks operation*
- *Every important change must be logged*

---

## 4. Users and External Entities

### 4.1 Internal Users

| User | Role | Access |
|------|------|--------|
| | | |

### 4.2 External Entities

*People, organizations, or systems the product knows about but who don't log in.*

---

## 5. Functional Modules Overview

| Module | Description | Phase |
|--------|-------------|-------|
| | | MVP |
| | | Phase 2 |

---

## 6. Functional Requirements

*One section per module. For each: what it does, any important rules or states, and required fields per record type.*

### 6.1 [Module Name]

*Description of what this module does.*

#### Required Fields — [Record Type]

| Field | Type / Notes |
|-------|-------------|
| `field_name` | Type — description |

---

## 7. Core Workflows

*Step-by-step sequences for the most important recurring tasks.*

### 7.1 [Workflow Name]

```mermaid
flowchart TD
    A([User opens app]) --> B[Step]
    B --> C{Decision point?}
    C -->|Yes| D[Outcome A]
    C -->|No| E[Outcome B]
```

1. Step
2. Step
3. Step

---

## 8. Suggested Data Entities

| Entity | Description |
|--------|-------------|
| `EntityName` | What this record represents |

---

## 9. Permissions and Roles

| Role | Permissions |
|------|-------------|
| **[Role]** | [What they can do] |

---

## 10. Non-Functional Requirements

### 10.1 Reliability
*What must never fail silently?*

### 10.2 Transparency
*What must always be explainable or traceable?*

### 10.3 Maintainability
*What must be configurable without code changes?*

### 10.4 Portability
*Data export requirements. Storage requirements.*

### 10.5 Integrations

| Service | Integration | Phase |
|---------|-------------|-------|
| | | |

---

## 11. Implementation Roadmap
<%* if (hasHardware) { %>

> [!tip] Hardware uses **measured build phases**, not soft MVP/Phase-2/3
> Each phase gets an exit criterion you can ==see or measure== — "scope shows a 1.4 ms pulse at the gate," "runs 4 h on battery at 20 °C," "enclosure closes with the harness seated." A phase without a measurable exit is a wish, not a phase. Software-style MVP/Phase-2 framing lets hardware phases close on vibes; this doesn't.

| Phase | Goal | Exit criterion *(seen / measured)* | Status |
|-------|------|-----------------------------------|--------|
| **P0** | *Bench-prove the riskiest unknown* | | |
| **P1** | | | |
| **P2** | | | |

*Order phases by risk retired per unit of effort — the thing most likely to kill the project goes in P0.*
<%* } else { %>

### MVP
> [!tip] Be ruthless about scope here.

- [ ]

### Phase 2

- [ ]

### Phase 3 *(optional)*
<%* } %>

---

## 12. Success Criteria

> [!success] The <%* if (isOperational) { %>effort<%* } else { %>application<%* } %> is successful if it:
> - [ ] [Measurable or observable outcome]
> - [ ] [Measurable or observable outcome]
<%* if (hasHardware) { %>

---

## 13. Hardware Subsystems

> [!tip] Cross-reference rather than duplicate
> On a **mixed** project, §5 Functional Modules Overview often already lists the physical blocks alongside the software ones, and §6 may already carry their requirements. If so, point at those sections instead of restating them — two tables of subsystems will drift apart. Fill this in when the physical decomposition genuinely has no home above.

*The physical decomposition — what the discrete functional blocks are, before any part is chosen. Part selection happens in [[<% project %> - 04 Architect|Architect]]; this is the "what must exist" layer.*

| Subsystem | What it does | Interfaces with | Phase |
|-----------|--------------|-----------------|-------|
| | | | |

---

## 14. Performance Constraints

> [!tip] Cross-reference rather than duplicate
> If §6 Functional Requirements already states the numeric targets per module — common when the modules *are* the physical subsystems — point here at those tables rather than restating them. The **Environmental Envelope** below is the part §6 almost never covers, and is worth filling in even when the targets live elsewhere.

*Measurable physical targets. Numbers with units — these become the acceptance tests and drive component selection.*

| Parameter | Target | Tolerance | How it gets verified |
|-----------|--------|-----------|---------------------|
| *e.g. pulse width* | *1.4 ms* | *±0.1 ms* | *scope on the gate* |
| | | | |

### Environmental Envelope

| Condition | Requirement |
|-----------|-------------|
| Operating temperature | |
| Humidity / water ingress | |
| Dust / particulates | |
| Vibration / handling | |
| Duty cycle | |
<%* } %>
<%* if (isOperational) { %>

---

## 13. Deliverables and Milestones

*What gets produced, by when, and who owns it. Schedule mechanics live in [[<% project %> - 04 Architect|Architect]]; this is the "what must exist" layer.*

| Deliverable | Description | Owner | Due | Depends on |
|-------------|-------------|-------|-----|------------|
| | | | | |
<%* } %>

---

*Spec complete → [[<% project %> - 04 Architect]]*
