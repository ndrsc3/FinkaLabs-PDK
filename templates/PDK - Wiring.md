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
if (projectType !== "hardware" && projectType !== "mixed") {
  new Notice(`PDK: "${project}" is project_type "${projectType}" — the Wiring template is for hardware or mixed projects.`, 8000);
  throw new Error(`PDK: Wiring requires hardware/mixed — got ${projectType}`);
}
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project + " - Wiring");
-%>
---
title: "<% project %> — Wiring"
type: project-doc
project_type: <% projectType %>
pdk_version: "2.2.0"
stage: architect
status: draft
project: "<% project %>"
date: <% date %>
updated: <% date %>
tags:
  - pdk/wiring
  - <% projectTag %>
aliases:
  - "<% project %> Wiring"
  - "<% project %> Connections"
---

# <% project %> — Wiring & Connections
*Planning-layer connection map · <% date %>*

> [!info] Two-layer, by design
> This is the **planning layer** — a block-level "what connects to what" that's editable in Obsidian and readable next to the other project docs. The **build layer** — the real EDA schematic, net by net, plus PCB and panel files — lives in the repo under `hardware/`. This doc is the map; the repo holds the territory.
>
> Parts live in [[<% project %> - BOM]]. The reasoning behind the architecture lives in [[<% project %> - 04 Architect|Architect §Wiring and Signal Architecture]].

---

## Block diagram

```mermaid
flowchart LR
    subgraph CTRL["Controller"]
        MCU[MCU]
    end
    subgraph POWER["Power"]
        PSU[Supply]
    end
    subgraph IO["I/O"]
        UI[Controls]
    end
    PSU -->|V+| CTRL
    MCU -->|signal| IO
```

*Blocks, not pins. Keep it readable at a glance — the signal table below carries the detail.*

---

## Signal table

> [!warning] Pin assignments are provisional until firmware and the repo EDA schematic agree
> Treat this as intent, not truth, until both sides are reconciled. Record the reconciliation date here when they are.

| From | Pin / net | To | Pin / net | Signal | Notes |
|------|-----------|-----|-----------|--------|-------|
| | | | | | |

---

## Power path

*Every voltage domain, what generates it, and what it feeds. Cross-check the totals against [[<% project %> - 04 Architect|Architect §Power Budget]].*

| Rail | Source | Feeds | Protection | Notes |
|------|--------|-------|-----------|-------|
| | | | *(fuse / polyfuse / TVS)* | |

### Grounding

*Star point, ground planes, and any place signal and power grounds must not be casually tied. Note isolation boundaries explicitly — this is where quiet bugs and loud failures both come from.*

—

---

## Safety interlock path

> [!warning] Applies whenever the build can burn, shock, blind, cut, or catch fire
> Trace the full chain: what detects the condition, what interrupts, and what state everything lands in. Cross-reference [[<% project %> - 04 Architect|Architect §Physical Safety]].

| Interlock | Trips on | Cuts | Fail-safe state | Verified |
|-----------|----------|------|-----------------|----------|
| *e.g. E-stop* | *operator press* | | *(de-energised)* | [ ] |

*What happens on power loss, cable disconnection, and firmware hang — each should land somewhere safe, not somewhere undefined.*

---

## Connector pinout

*Anything that unplugs gets documented here. A mis-keyed connector is the cheapest possible mistake to prevent and one of the most expensive to discover.*

### [Connector name] — [part / type]

| Pin | Signal | Direction | Wire colour | Notes |
|-----|--------|-----------|-------------|-------|
| 1 | | | | |

---

## Panel / physical layout

*Where things sit on the enclosure face. Sketches and dimensioned drawings go in `<% project %>/_resources/`.*

```
┌─────────────────────────────┐
│                             │
│                             │
└─────────────────────────────┘
```

---

## Build-layer pointer

| | |
|---|---|
| **EDA tool** | |
| **Schematic location** | `hardware/` in the project repo |
| **Last reconciled with this doc** | — |

> [!tip] When the schematic and this doc disagree, the schematic wins — then update this doc the same day. A stale map is worse than no map.
