<%*
const project = await tp.system.prompt("Project name");
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project + " - 02 Decisions Log");
-%>
---
title: "<% project %> — Decisions Log"
type: project-doc
pdk_version: "1.3.0"
stage: decisions-log
status: active
project: "<% project %>"
date: <% date %>
updated: <% date %>
tags:
  - pdk/decisions
  - <% projectTag %>
aliases:
  - "<% project %> Decisions"
---

# <% project %> — Decisions Log
*Started <% date %> · Last updated <% date %>*

> [!abstract] How to Use
> This log captures every significant decision made across all stages of the project. It starts being populated during [[<% project %> - 01 Explore|Explore]] and travels with the project through Build.
>
> **In an AI-assisted build workflow, this document is also a ==constraint document==.** Hand it to Claude at the start of a build session — it tells Claude: *"these things are already decided, don't re-litigate them."*

> [!info] Decision Statuses
> - `decided` — resolved, locked in
> - `deferred` — consciously parked for a later phase, with a reason
> - `open` — not yet resolved, needs attention
> - `superseded` — changed after being decided; old decision preserved for reference

---

## Session Prompt

> [!example] Paste this to start a Define session
> I'm working through the Define stage for a project. I'll share the Explore notes, and I'd like you to systematically surface every significant open question — edge cases, constraints, user roles, out-of-scope items — and help me resolve them one by one. For each resolution, we'll add it to the Decisions Log. Here are the Explore notes: [paste [[<% project %> - 01 Explore]]]

> [!note]- Working Notes
> *Inline TODOs, rabbit holes, and parked thoughts. Keeps the main doc clean while captures live with the project.*
> -

---

## Confirmed Decisions Summary

| Topic | Decision |
|-------|----------|
| | |

---

## Full Decision Log

**Decision #1**
Topic:
Question:
Decision:
Rationale:
Status: `open`
Phase decided:

---

## Deferred Items

| # | Topic | Deferred Until | Reason |
|---|-------|----------------|--------|
| | | | |

---

## Open Items

> [!warning] This list should be ==empty== before the Functional Spec is considered complete.

- [ ]

---

*This document travels with the project. Keep it current as decisions evolve.*
*→ [[<% project %> - 03 Functional Spec]]*
