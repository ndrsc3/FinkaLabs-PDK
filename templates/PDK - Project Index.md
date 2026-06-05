<%*
const project = await tp.system.prompt("Project name");
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project);
-%>
---
title: "<% project %>"
type: project
pdk_version: "1.3.0"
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

> [!abstract] Brief
> *2–3 sentences. What is this, who is it for, what does it do. Update at each stage transition.*

> [!note]- Working Notes
> *Inline TODOs, rabbit holes, and parked thoughts. Keeps the main doc clean while captures live with the project.*
> -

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

## Handoff Notes

*Populated when project moves to Build. Records what was decided at handoff and where Build lives.*

—

---

## Document Registry

![[<% project %> - Docs.base]]
