<%*
// ── PDK host block (Obsidian): find this document's project ─────────────────
// The project is the nearest folder, from here up, holding a `type: project`
// index note. The new-notes folder (Settings → Files and links, when new notes
// go to a folder) and everything under it never count; if nothing is found,
// you pick the project from a list.
// Sub-projects (provisional): a project is a sub-project when the folder
// enclosing its folder holds a project index, the parent. projectFolder is the
// index note's folder; resource paths below are built from it.
const isIndex = f => f instanceof tp.obsidian.TFile && f.extension === "md"
  && app.metadataCache.getFileCache(f)?.frontmatter?.type === "project";
const sandbox = app.vault.getConfig("newFileLocation") === "folder" ? (app.vault.getConfig("newFileFolderPath") || null) : null;
const inSandbox = p => sandbox !== null && (p === sandbox || p.startsWith(sandbox + "/"));
let indexFile = null;
for (let folder = app.vault.getAbstractFileByPath(tp.file.folder(true)); folder && !inSandbox(folder.path); folder = folder.parent) {
  const found = (folder.children ?? []).filter(isIndex);
  if (found.length > 1) {
    new Notice(`PDK: "${folder.path}" holds ${found.length} project index notes (${found.map(f => f.basename).join(", ")}). Keep one per folder.`, 10000);
    throw new Error(`PDK: several project indexes in ${folder.path}`);
  }
  if (found.length === 1) { indexFile = found[0]; break; }
}
if (!indexFile) {
  const all = app.vault.getMarkdownFiles().filter(f => isIndex(f) && !inSandbox(f.parent.path))
    .sort((a, b) => a.basename.localeCompare(b.basename));
  if (!all.length) {
    new Notice(`PDK: no project index found. Create one from "PDK - Project Index" first.`, 8000);
    throw new Error("PDK: no project index in the vault");
  }
  indexFile = await tp.system.suggester(all.map(f => f.basename), all, false, "Which project is this document for?");
  if (!indexFile) throw new Error("PDK: cancelled — no project chosen");
}
const project = indexFile.basename;
const fm = app.metadataCache.getFileCache(indexFile)?.frontmatter ?? {};
const projectTag = [].concat(fm.tags ?? []).flatMap(t => String(t).split(/[\s,]+/)).map(t => t.replace(/^#/, "")).find(t => t && t !== "project");
if (!projectTag) {
  new Notice(`PDK: "${project}" has no project tag. Its frontmatter tags must list "project", then the project's own tag.`, 8000);
  throw new Error(`PDK: project tag missing — ${project}`);
}
const projectFolder = indexFile.parent.path;
const enclosing = indexFile.parent.parent;
const parentIndexes = enclosing && !inSandbox(enclosing.path) ? (enclosing.children ?? []).filter(isIndex) : [];
if (parentIndexes.length > 1) {
  new Notice(`PDK: "${enclosing.path}" holds ${parentIndexes.length} project index notes (${parentIndexes.map(f => f.basename).join(", ")}), so the parent of "${project}" is ambiguous. Keep one per folder.`, 10000);
  throw new Error(`PDK: several project indexes in ${enclosing.path}`);
}
const isSubProject = parentIndexes.length === 1;
const parentProject = isSubProject ? parentIndexes[0].basename : "";
const target = tp.obsidian.normalizePath(`${projectFolder}/${project} - Wiring`);
if (tp.config.target_file.path !== target + ".md" && app.vault.getAbstractFileByPath(target + ".md")) {
  new Notice(`PDK: "${target}.md" already exists. Open it instead, or rename it first.`, 8000);
  throw new Error(`PDK: target exists — ${target}.md`);
}
// ── end host block ──────────────────────────────────────────────────────────
const projectType = fm.project_type;
if (projectType !== "hardware" && projectType !== "mixed") {
  new Notice(`PDK: "${project}" is project_type "${projectType}" — the Wiring template is for hardware or mixed projects.`, 8000);
  throw new Error(`PDK: Wiring requires hardware/mixed — got ${projectType}`);
}
const date = tp.date.now("YYYY-MM-DD");
if (tp.config.target_file.path !== target + ".md") await tp.file.move(target);
-%>
---
title: "<% project %> — Wiring"
type: project-doc
project_type: <% projectType %>
pdk_version: "2.3.0"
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

*Where things sit on the enclosure face. Sketches and dimensioned drawings go in `<% projectFolder %>/_resources/`.*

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
