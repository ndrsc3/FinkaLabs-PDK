<%*
const project = await tp.system.prompt("Project name");
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project + " - 03 Functional Spec");
-%>
---
title: "<% project %> — Functional Spec"
type: project-doc
pdk_version: "1.2.0"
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
*v0.1 · ==Draft== · <% date %>*

| | |
|---|---|
| **Prepared by** | |
| **Intended for** | Technical implementation / Claude build sessions |
| **Decisions Log** | [[<% project %> - 02 Decisions Log]] |

---

## Session Prompt

> [!example] Paste this to start a Specify session
> I'm ready to write the Functional Specification for a project. I'll share the Explore notes and completed Decisions Log. Please synthesize these into a structured Functional Spec following the format below — describe *what* the product does, not how. Every significant product question should already be answered in the Decisions Log; flag anything that isn't.
>
> Explore notes: [paste [[<% project %> - 01 Explore]]]
> Decisions Log: [paste [[<% project %> - 02 Decisions Log]]]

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

---

## 1. Purpose

*One to three paragraphs. What is this application? What problem does it solve? Who is it for? What domains does it cover?*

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

### MVP
> [!tip] Be ruthless about scope here.

- [ ]

### Phase 2

- [ ]

### Phase 3 *(optional)*

---

## 12. Success Criteria

> [!success] The application is successful if it:
> - [ ] [Measurable or observable outcome]
> - [ ] [Measurable or observable outcome]

---

*Spec complete → [[<% project %> - 04 Architect]]*
