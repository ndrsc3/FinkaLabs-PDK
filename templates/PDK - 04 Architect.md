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
const target = tp.obsidian.normalizePath(`${projectFolder}/${project} - 04 Architect`);
if (tp.config.target_file.path !== target + ".md" && app.vault.getAbstractFileByPath(target + ".md")) {
  new Notice(`PDK: "${target}.md" already exists. Open it instead, or rename it first.`, 8000);
  throw new Error(`PDK: target exists — ${target}.md`);
}
// ── end host block ──────────────────────────────────────────────────────────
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
const hasSchedule = hasHardware || isOperational;
const date = tp.date.now("YYYY-MM-DD");
if (tp.config.target_file.path !== target + ".md") await tp.file.move(target);
-%>
---
title: "<% project %> — Architect"
type: project-doc
project_type: <% projectType %>
pdk_version: "2.3.0"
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
*Stage 4 · Technical Design · <% date %> · Type: `<% projectType %>`*

> [!abstract] How to Use
> This document answers *how* the <%* if (isOperational) { %>effort gets executed<%* } else { %>product gets built<%* } %>. It comes after the [[<% project %> - 03 Functional Spec]] and turns product decisions into technical decisions. The goal is that a <%* if (hasCode) { %>Claude build session<%* } else { %>build session or execution team<%* } %> can start from this document ==without needing to make major architectural choices mid-stream==.

> [!info] Sections render by `project_type`
> This doc is rendered for **`<% projectType %>`**. Sections marked *(hardware)*, *(software)*, or *(operational)* appear only for the relevant types. Headings are unnumbered — under conditional rendering, fixed numbers would go stale the moment a section is suppressed. Cross-reference sections by name.
<%* if (isSubProject) { %>

> [!important] Sub-project of [[<% parentProject %>]]: the parent's Architect is binding *(sub-projects are provisional)*
> Read [[<% parentProject %> - 04 Architect]] §Cross-Sub-Project Interfaces before architecting this sub-project. The shared artifacts, hand-off contracts and sequencing declared there are constraints here; a contract that has to change is changed in the parent's Architect, not worked around in this one.
<%* } %>

---

## Session Prompt

> [!example] Use this to start an Architect session
> I'm working through technical architecture for **<% project %>**. Read [[<% project %>]], [[<% project %> - 03 Functional Spec]], and [[<% project %> - 02 Decisions Log]]. Help me with: build-vs-borrow analysis, <%* if (hasCode && hasHardware) { %>tech stack **and** component selection<%* } else if (hasCode) { %>tech stack selection<%* } else if (hasHardware) { %>component selection and sourcing<%* } else { %>work breakdown and delegation<%* } %> with rationale, <%* if (hasCode) { %>data model sketch, <%* } %><%* if (hasHardware) { %>wiring/signal architecture, power budget, and a physical-safety pass, <%* } %>integration points, and a clear list of what gets built from scratch. Be rigorous — flag anything underspecified rather than filling it in with a plausible guess.<%* if (hasHardware) { %> For any part you propose: fetch and confirm it on the vendor page. If you can't verify it, mark it `UNVERIFIED` — do not invent part numbers, prices, or URLs.<%* } %> Datasheets, vendor pages, and reference material live in `<% projectFolder %>/_resources/`.

> [!check] Before you start — verify the stage you're building on
> Re-read [[<% project %> - 03 Functional Spec]] and [[<% project %> - 02 Decisions Log]] as they stand now: every `decided` entry reflected in the Spec's requirement text (not just its changelog), no Open Items left. If either is stale, fix it first — a stage built on a stale doc inherits its errors.

> [!note]- Working Notes
> *Inline TODOs, rabbit holes, and parked thoughts. Keeps the main doc clean while captures live with the project.*
> -

---

## Build vs. Borrow Analysis

> [!info]- Definitions (click to expand)
> - **Adopt** — use an existing <%* if (hasHardware) { %>module/board/part<%* } else { %>tool<%* } %> as-is with no custom work (near-zero cost)
> - **Wrap** — build a thin layer around something that already exists
> - **Integrate** — connect two things that don't natively talk to each other
> - **Build** — make from scratch because nothing adequate exists

| Capability | What Exists | Approach | Notes |
|------------|-------------|----------|-------|
| | | Adopt / Wrap / Integrate / Build | |

---

## Selection Research

*Notes from researching existing <%* if (hasHardware) { %>parts, modules, reference designs, and vendors<%* } else { %>tools, libraries, and frameworks<%* } %>. Only do this here if it wasn't done during [[<% project %> - 01 Explore|Explore]].*

> [!tip] If a Competitive Landscape table was populated in [[<% project %> - 01 Explore#Competitive Landscape|Explore]], reference it here rather than duplicating. Use this section for **build-time selection rationale** — why the chosen option wins, not what alternatives exist.

### <%* if (hasCode && hasHardware) { %>Tools, Components, and Vendors Evaluated<%* } else if (hasHardware) { %>Components and Vendors Evaluated<%* } else { %>Tools Evaluated<%* } %>

| <%* if (hasHardware && !hasCode) { %>Part / Vendor<%* } else { %>Tool<%* } %> | What It Does | Pros | Cons | Decision |
|------|-------------|------|------|----------|
| | | | | Use / Skip / Monitor |

### Key Findings

---

## Design Exploration *(optional)*

> [!tip] When to use
> For a key design decision that can't be made from research alone — especially aesthetic ones, where *description ≠ experience*. Instead of forcing a paper decision, specify a small **build-to-compare** deliverable: build 2–3 candidates behind a dev-only surface, view side by side, pick from the real thing. Generalizes to animation curves, transition timing, copy-voice samples, UX flow variants<%* if (hasHardware) { %>, and physical candidates — diffuser materials, optic angles, mounting geometries, switch feel<%* } %>. In an autonomous build, this is a legitimate **escalate-to-human** outcome — the builder builds the candidates, the owner picks.

| Decision under exploration | Candidates to build | Selection criteria | Fate of alternatives |
|---|---|---|---|
| | | | (discard / keep as playground / …) |

*Leave empty if every design decision can be made from research.*
<%* if (hasCode) { %>

---

## Tech Stack *(software)*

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

## Data Model Sketch *(software)*

```mermaid
erDiagram
    EntityA ||--o{ EntityB : "has many"
    EntityB }o--|| EntityA : "belongs to"
```

### Key Entities

| Entity | Key Fields | Notes |
|--------|-----------|-------|
| | | |
<%* } %>
<%* if (hasHardware) { %>

---

## Component Selection and Sourcing *(hardware)*

> [!important] The BOM is a separate document
> Parts, prices, suppliers, and verification status live in [[<% project %> - BOM]] — it churns on its own cadence (prices move, parts go out of stock) and is referenced by procurement, build, and repair. **This section holds the *rationale* only:** why this part and not the alternative. Don't duplicate the parts table here.

| Subsystem | Part chosen | Why this one | Alternative rejected | Why not |
|-----------|-------------|--------------|---------------------|---------|
| | | | | |

### Sourcing and Verification Discipline

> [!warning] Verify, don't guess
> Every part gets fetched and confirmed on the vendor page before it enters the BOM. Part numbers, prices, package types, and stock all drift — and a plausible-looking invented part number costs a whole order cycle to discover.
>
> - Confirm on the **vendor page**, not from memory or a search snippet
> - Record the URL and the date checked in the BOM
> - If it can't be verified, mark it ==`UNVERIFIED`== and move on — never fabricate a part number, price, or link
> - Flag single-source parts and anything with long lead times *now*, not at order time

- [ ] Every BOM line has a verified vendor URL + check date
- [ ] Single-source and long-lead parts flagged
- [ ] Substitutes identified for anything critical-path
- [ ] Package/footprint confirmed against the board or enclosure

---

## Datasheet and Spec Validation *(hardware)*

*Where a datasheet parameter is load-bearing, prove it against this project's actual operating point rather than assuming the typical-application figure holds. Cite the datasheet section.*

| Claim being relied on | Source (datasheet + section) | This project's operating point | Verdict |
|---|---|---|---|
| *e.g. MOSFET switching edge is fast enough* | *AO3406 datasheet §Switching Characteristics* | *~1.4 ms pulse* | *OK — 2 orders of margin* |
| | | | OK / marginal / fails / unverified |

> [!tip] "Marginal" is a finding, not a failure — record it and add it to the Risk Log with the mitigation.

---

## Power Budget *(hardware)*

| Rail | Consumer | Typical draw | Peak draw | Notes |
|------|----------|-------------|-----------|-------|
| | | | | |
| | | **Total typical** | **Total peak** | |

| | |
|---|---|
| **Supply chosen** | |
| **Headroom at peak** | *(target ≥ 20 %)* |
| **Thermal implication** | |
| **Battery runtime** *(if applicable)* | |

> [!warning] Size for peak plus headroom, not typical. Inrush and simultaneous-on conditions are where supplies actually fail.

---

## Wiring and Signal Architecture *(hardware)*

> [!important] The wiring detail is a separate document
> The block diagram and full signal table live in [[<% project %> - Wiring]] (planning layer). The real schematic and board files live in the repo's `hardware/` (build layer). **This section holds the architectural decisions only** — bus choices, voltage domains, isolation boundaries, connector strategy.

| Decision | Choice | Rationale |
|----------|--------|-----------|
| Bus / protocol | | |
| Voltage domains | | |
| Isolation boundaries | | |
| Connector strategy | | |
| Cable / harness approach | | |

---

## Mechanical Design Notes *(hardware)*

| | |
|---|---|
| **Enclosure approach** | *(off-the-shelf / printed / fabricated / none)* |
| **Mounting** | |
| **Ingress protection target** | *(IP rating, if any)* |
| **Thermal path** | *(passive / airflow / heatsink)* |
| **Serviceability** | *(what has to be reachable without a full teardown)* |
| **Fasteners / tooling** | |

*Dimensioned sketches, CAD exports, and enclosure datasheets go in `<% projectFolder %>/_resources/`.*

---

## Physical Safety *(hardware)*

> [!warning] First-class, not an afterthought
> Anything that can burn, shock, blind, cut, or catch fire gets an explicit mitigation here — not a line buried in Non-Functional Requirements. If this project involves mains voltage, lithium cells, high-power optics, heat, or moving parts, this section is mandatory before build.

| Hazard | Where it appears | Who's exposed | Mitigation | Verified |
|--------|-----------------|---------------|------------|----------|
| *e.g. mains on the driver input* | | *operator / audience / installer* | | [ ] |
| | | | | [ ] |

### Standing checks

- [ ] Mains-adjacent work: enclosure bonded, strain relief, correctly rated fusing
- [ ] Lithium cells: protection circuit, charge/discharge limits, no unattended charging
- [ ] Optical output: exposure limits checked at the closest realistic viewing distance
- [ ] Thermal: touch-temperature under worst-case duty cycle
- [ ] Water + power in the same space: separation, drip loops, appropriate ingress rating
- [ ] Failure mode is *safe* — what happens on power loss, disconnection, or firmware hang
<%* } %>

---

## Integration Points

### [Integration Name]

- **Purpose:**
- **<%* if (hasHardware && !hasCode) { %>Interface<%* } else { %>Auth method<%* } %>:**
- **Direction:** inbound / outbound / bidirectional
- **MVP or Phase 2:**
- **Failure behavior:**
- **Notes:**
<%* if (hasCode) { %>

---

## Trust Boundary *(software / mixed)*

> [!important] Not skippable
> Every place where something less trusted can reach something more trusted — a public endpoint, a webhook, a shared token, an agent with tools, an import of outside data, a second user. If Architect is absorbed into another doc, **this section moves with it** (into the Functional Spec at minimum); it is never dropped.

| Boundary | Trusted side | Untrusted side | What may cross | Fail-closed rule | Refusal test |
|----------|--------------|----------------|----------------|------------------|--------------|
| *e.g. public form → database* | *API + DB* | *anonymous browser* | *validated form fields only* | *unknown field or missing auth → reject, never default-allow* | *must survive: a post with an extra field · cases in `tests/mutations/form.json`* |
| | | | | | |

> [!tip] Name the test here; write it with the code
> The **Refusal test** cell holds the one adversarial input the boundary must survive and where its proof lives. The test cases, and the mutations that prove each test fails without its guard, live in the build repo beside the code (one mutation spec per module), never as lists in this doc. A list here goes stale the day the code changes, and it bloats the spec.

- [ ] Every boundary fails **closed** — an error, a missing credential, or an unknown input is refused, not waved through
- [ ] Every boundary has a **refusal test** that is proven to fail when the guard is removed
- [ ] Secrets never cross into logs, URLs, client code, or command-line arguments
- [ ] Anything an AI agent can do on the trusted side is a closed allowlist, not open access
<%* } %>
<%* if (isOperational) { %>

---

## Work Breakdown Structure *(operational)*

| Work package | Description | Owner | Effort | Depends on |
|--------------|-------------|-------|--------|------------|
| | | | | |
<%* } %>
<%* if (hasSchedule) { %>

---

## Schedule Outline *(<%* if (hasHardware) { %>hardware<%* } else { %>operational<%* } %>)*

*Milestones with dates. Feeds the Gantt generated at [[<% project %> - 05 Build|Build]].*

| Milestone | Target date | Gate — how we know it's done | Owner |
|-----------|-------------|------------------------------|-------|
| | | | |
<%* if (hasHardware) { %>

> [!tip] Order-lead-time is a first-class schedule item for hardware. A 6-week part on the critical path outranks any amount of build effort — place those orders before the phase that needs them.
<%* } %>
<%* } %>
<%* if (isOperational) { %>

---

## Resource and Delegation Plan *(operational)*

| Resource / Role | Who | Committed? | Cost | Notes |
|-----------------|-----|-----------|------|-------|
| | | | | |
<%* } %>
<%* if (hasCode) { %>

---

## What Claude Will Build *(software)*

> [!todo] Build Scope
> *Ordered roughly by dependency.*

- [ ] [Component or feature]
- [ ] [Component or feature]

---

## File / Folder Structure *(software)*

```
project-root/
├── [folder]/          ← [what lives here]
├── [folder]/          ← [what lives here]
└── [file]             ← [what this is]
```
<%* } %>

---

## Cross-Sub-Project Interfaces *(parent projects)*

*Only if this project has sub-projects — leave it empty otherwise. Sub-projects are provisional.*

Each sub-project's Architect inherits the contracts declared here. Anything that crosses a sub-project boundary — data formats, shared hardware, calibration outputs, hand-off cadence, sequencing — is declared once, here, not duplicated across the children.

### Shared Artifacts

*Used by more than one sub-project: a sensor stack, a shared codebase, calibration data, a source-of-truth dataset.*

| Artifact | Owned by | Used by | Notes |
|----------|----------|---------|-------|
| | | | |

### Hand-off Contracts

*One sub-project produces, another consumes. State the format, the cadence and how the consumer accepts it.*

| From | To | What crosses | Format / cadence | Acceptance |
|------|----|--------------|------------------|------------|
| | | | | |

### Sequencing

*Which sub-project must reach what before another can proceed.*

| Sub-project | Must reach | Before | Can start |
|-------------|------------|--------|-----------|
| | | | |

---

## Open Technical Questions

> [!warning] Resolve these before the first build session.

- [ ] [Question]

---

## Risk Log

| Risk | Likelihood | Impact | Mitigation |
|------|-----------|--------|------------|
| | Low / Med / High | Low / Med / High | |

---

## Outside Review

> [!important] Before declaring Architect complete
> A second-opinion pass by a reviewer who did **not** write this doc — a fresh AI session given only the stage docs, a different model, or a person. The author cannot check their own interpretation: a reading baked into the doc reads as correct to whoever wrote it. Run the mechanical checks first (links resolve, frontmatter valid, no `UNVERIFIED` on critical-path items), *then* the judgment review — don't spend a reviewer on what a checker can catch.

| Reviewer | Date | Finding | Disposition |
|----------|------|---------|-------------|
| | | | fixed / → Risk Log / → Decisions Log / rejected (why) |

---

## Spec Sync Check

> [!warning] Before declaring Architect complete
> Any decision made *during* this stage that changes **what** the <%* if (isOperational) { %>effort delivers<%* } else { %>product does<%* } %> (not just *how* it gets built) must be back-propagated into the [[<% project %> - 03 Functional Spec]]. The Spec is the build-time source of truth — a late decision doesn't excuse a stale Spec.

### Decisions Added During Architect

*List entries in [[<% project %> - 02 Decisions Log]] with `Phase decided: Architect`. For each, audit whether the Spec needs to be updated.*

| Decision # | Topic | Spec section affected | Spec updated? |
|------------|-------|----------------------|---------------|
| | | | [ ] |

> [!tip] How to apply
> - **What changed:** product behavior, edge cases, out-of-scope items, user-visible rules<%* if (hasHardware) { %>, measurable physical targets<%* } %> → update the Spec
> - **What didn't:** <%* if (hasCode) { %>stack choices, library picks, file structure, <%* } %><%* if (hasHardware) { %>part selection, wiring detail, enclosure choices, <%* } %>build sequencing → stay here in Architect
> - When in doubt: ask whether a future build session reading only the Spec would still be correct. If not, the Spec is stale.

---

*Architect complete → [[<% project %> - 05 Build]]*
