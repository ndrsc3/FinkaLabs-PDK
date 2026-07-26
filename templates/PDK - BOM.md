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
  new Notice(`PDK: "${project}" is project_type "${projectType}" — the BOM template is for hardware or mixed projects.`, 8000);
  throw new Error(`PDK: BOM requires hardware/mixed — got ${projectType}`);
}
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project + " - BOM");
-%>
---
title: "<% project %> — BOM"
type: project-doc
project_type: <% projectType %>
pdk_version: "2.0.0"
stage: architect
status: active
project: "<% project %>"
date: <% date %>
updated: <% date %>
bom_snapshot: <% date %>
reviewed: <% date %>
tags:
  - pdk/bom
  - <% projectTag %>
aliases:
  - "<% project %> BOM"
  - "<% project %> Bill of Materials"
---

# <% project %> — Bill of Materials
*Sourced <% date %> · snapshot verified <% date %> · reviewed <% date %>*

Design rationale for these choices lives in [[<% project %> - 04 Architect|Architect §Component Selection and Sourcing]]. Connections: [[<% project %> - Wiring]]. This doc is the **procurement artifact** — what to buy, where, at what price, and how to order it.

> [!warning] Prices and stock are a **<% date %> snapshot** — re-verify before ordering
> `bom_snapshot:` is the date these figures were fetched; `reviewed:` is the last freshness check. If either is more than a couple of weeks stale, re-run the sourcing before you buy. Parts go obsolete, prices move, and stock evaporates.

> [!abstract] Sourcing provenance
> Every price, stock figure, and URL below was **fetched and confirmed on the vendor page** — nothing quoted from memory or from search snippets. Items that could not be confirmed are marked **UNVERIFIED** rather than filled in with something plausible.

> [!tip] How to read this
> **Buy** = the recommended line. **Alt** = verified alternative. **⚠** = a caveat on that line. **❌** = do not buy.

---

## 1. [Subsystem]

| | Item | Vendor | Part # | Price | Stock | Link |
|---|---|---|---|---|---|---|
| **Buy** | | | | | | [link]() |
| Alt | | | | | | [link]() |

*Add one section per subsystem, matching the decomposition in [[<% project %> - 03 Functional Spec|Spec §13 Hardware Subsystems]].*

---

## Cost roll-up

| Group | Cost |
|---|---|
| | |
| **Complete build** | |

*Call out the cheapest useful starting subset — the parts needed to clear P0 — so the first order is small and fast.*

**P0 needs only ~$X** —

---

## Ordering — per-supplier lists

> [!info] What can and can't be automated
> A prefilled, logged-in cart can't be created from outside your account. What *is* mechanical: **Digi-Key** accepts a paste block in its cart's bulk-add box, and its [FastAdd](https://forum.digikey.com/t/digikey-fastadd-bulk-add-parts-into-a-digikey-cart-via-third-party-tooling-and-urls/61356) URL scheme builds a cart from a link. Most other vendors are add-by-hand — but exact part numbers plus quantities make that mechanical too.

**Digi-Key — FastAdd URL** *(built to the documented `part{n}`/`qty{n}` spec; confirm it loads, then log in to check out)*

```
https://www.digikey.com/classic/ordering/fastadd.aspx?part1=&qty1=1&part2=&qty2=1
```

**Digi-Key — paste fallback.** Cart → bulk "Add to Cart" box → paste. **One item per line, comma-separated, no comments** — a trailing `# …` breaks the parse.

```
PART-NUMBER,1
PART-NUMBER,2
```

| Part # | Item | Qty |
|---|---|---|
| | | |

**[Other vendor]** — by product ID / SKU: ` ` ×1

### P0 quick-order — buy this first

*The smallest order that unblocks the first measured phase. Include any supply-constrained part even if P0 doesn't use it — those are the ones that stall the whole build.*

- **[Vendor]:** ` ` ×1
- On hand:

---

## Lead Times and Single-Source Risk

*Anything that can stall the schedule. Back-date the order-by from the phase that needs it — this is the most common way a hardware build slips.*

| Part | Lead time | Single-source? | Needed by (phase) | **Order by** |
|------|-----------|---------------|-------------------|--------------|
| | | | | |

---

## Verification notes — what could NOT be confirmed

*Everything marked UNVERIFIED above, collected here so nothing reads as sourced when it isn't.*

-

**Blocked domains this run** *(for future sourcing):*

---

> [!tip] Keep this current through build
> The BOM outlives the stage docs — it's what repair, rebuild, and the second unit read from. Update it as parts are ordered, substituted, or found dead, and bump `bom_snapshot:` / `reviewed:` when you do.
