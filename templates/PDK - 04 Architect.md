<%*
const project = await tp.system.prompt("Project name");
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project + " - 04 Architect");
-%>
---
title: "<% project %> — Architect"
type: project-doc
pdk_version: "1.3.0"
stage: architect
status: in-progress
version: "0.1"
project: "<% project %>"
date: <% date %>
updated: <% date %>
tags:
  - pdk/architect
  - <% projectTag %>
aliases:
  - "<% project %> Architect"
  - "<% project %> Technical Design"
---

# <% project %> — Architect
*Stage 4 · Technical Design · <% date %>*

> [!abstract] How to Use
> This document answers *how* the product gets built. It comes after the [[<% project %> - 03 Functional Spec]] and turns product decisions into technical decisions. The goal is that a Claude build session can start from this document ==without needing to make major architectural choices mid-stream==.

---

## Session Prompt

> [!example] Paste this to start an Architect session
> I'm ready to work through the technical architecture for a project. I'll share the Functional Spec and Decisions Log. Help me work through: build vs. borrow decisions for each capability, tech stack selection with rationale, data model sketch, integration points, and a clear list of what needs to be built from scratch.
>
> Functional Spec: [paste [[<% project %> - 03 Functional Spec]]]
> Decisions Log: [paste [[<% project %> - 02 Decisions Log]]]

> [!note]- Working Notes
> *Inline TODOs, rabbit holes, and parked thoughts. Keeps the main doc clean while captures live with the project.*
> -

---

## 1. Build vs. Borrow Analysis

> [!info]- Definitions (click to expand)
> - **Adopt** — use an existing tool as-is with no custom code (near-zero cost)
> - **Wrap** — build a thin layer around something that already exists
> - **Integrate** — connect two things that don't natively talk to each other
> - **Build** — write from scratch because nothing adequate exists

| Capability | What Exists | Approach | Notes |
|------------|-------------|----------|-------|
| | | Adopt / Wrap / Integrate / Build | |

---

## 2. Selection Research

*Notes from researching existing tools, libraries, and frameworks. Only do this here if it wasn't done during [[<% project %> - 01 Explore|Explore]].*

> [!tip] If a Competitive Landscape table was populated in [[<% project %> - 01 Explore#Competitive Landscape|Explore]], reference it here rather than duplicating. Use this section for **build-time selection rationale** — why the chosen tool wins, not what alternatives exist.

### Tools Evaluated

| Tool | What It Does | Pros | Cons | Decision |
|------|-------------|------|------|----------|
| | | | | Use / Skip / Monitor |

### Key Findings

---

## 2b. Design Exploration *(optional — added v1.3.0)*

> [!tip] When to use
> For a key design decision that can't be made from research alone — especially aesthetic ones, where *description ≠ experience*. Instead of forcing a paper decision, specify a small **build-to-compare** deliverable: build 2–3 candidates behind a dev-only surface, view side by side, pick from the real thing. Generalizes to animation curves, transition timing, copy-voice samples, UX flow variants. In an autonomous build, this is a legitimate **escalate-to-human** outcome — the builder builds the candidates, the owner picks.

| Decision under exploration | Candidates to build | Selection criteria | Fate of alternatives |
|---|---|---|---|
| | | | (discard / keep as playground / …) |

*Leave empty if every design decision can be made from research.*

---

## 3. Tech Stack

| Layer | Choice | Rationale | Alternatives Considered |
|-------|--------|-----------|------------------------|
| **Runtime / Language** | | | |
| **Framework** | | | |
| **Database** | | | |
| **Auth** | | | |
| **File / Document Storage** | | | |
| **Background Jobs** | | | |
| **External APIs / Services** | | | |
| **Deployment** | | | |
| **Dev Environment** | | | |

---

## 4. Data Model Sketch

```mermaid
erDiagram
    EntityA ||--o{ EntityB : "has many"
    EntityB }o--|| EntityA : "belongs to"
```

### Key Entities

| Entity | Key Fields | Notes |
|--------|-----------|-------|
| | | |

---

## 5. Integration Points

### [Integration Name]

- **Purpose:**
- **Auth method:**
- **Direction:** inbound / outbound / bidirectional
- **MVP or Phase 2:**
- **Failure behavior:**
- **Notes:**

---

## 6. What Claude Will Build

> [!todo] Build Scope
> *Ordered roughly by dependency.*

- [ ] [Component or feature]
- [ ] [Component or feature]

---

## 7. File / Folder Structure

```
project-root/
├── [folder]/          ← [what lives here]
├── [folder]/          ← [what lives here]
└── [file]             ← [what this is]
```

---

## 8. Open Technical Questions

> [!warning] Resolve these before the first build session.

- [ ] [Question]

---

## 9. Risk Log

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| | Low / Med / High | Low / Med / High | |

---

## 10. Spec Sync Check

> [!warning] Before declaring Architect complete
> Any decision made *during* this stage that changes **what** the product does (not just *how* it gets built) must be back-propagated into the [[<% project %> - 03 Functional Spec]]. The Spec is the build-time source of truth — a late decision doesn't excuse a stale Spec.

### Decisions Added During Architect

*List entries in [[<% project %> - 02 Decisions Log]] with `Phase decided: Architect`. For each, audit whether the Spec needs to be updated.*

| Decision # | Topic | Spec section affected | Spec updated? |
|------------|-------|----------------------|---------------|
| | | | [ ] |

> [!tip] How to apply
> - **What changed:** product behavior, edge cases, out-of-scope items, user-visible rules → update the Spec
> - **What didn't:** stack choices, library picks, file structure, build sequencing → stay here in Architect
> - When in doubt: ask whether a future build session reading only the Spec would still be correct. If not, the Spec is stale.

---

*Architect complete → ==ready for Build handoff==*
