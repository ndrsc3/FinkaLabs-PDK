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
const target = tp.obsidian.normalizePath(`${projectFolder}/${project} - 05 Build`);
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
title: "<% project %> — Build / Handoff"
type: project-doc
project_type: <% projectType %>
pdk_version: "2.3.0"
stage: build
status: in-progress
project: "<% project %>"
date: <% date %>
updated: <% date %>
repo: ""
tags:
  - pdk/build
  - <% projectTag %>
aliases:
  - "<% project %> Build"
  - "<% project %> Handoff"
---

# <% project %> — Build / Handoff
*Stage 5 · Handoff · <% date %> · Type: `<% projectType %>`*

> [!abstract] What this stage produces
> Stage 5 is the **handoff moment** — the defined boundary between the vault (planning layer) and <%* if (hasCode) { %>the repository (build layer)<%* } else { %>execution (build layer)<%* } %>. It generates the artifacts appropriate to this project's type, then PDK steps back.
>
> ==This is not a tracker.== The Gantt and check-in log below are *starter shapes* — maintain them in whatever tool actually fits, not here. The vault becomes archival at handoff; if decisions change during build, record them in [[<% project %> - 02 Decisions Log]] for posterity, but the live context lives <%* if (hasCode) { %>in the repo's `docs/`<%* } else { %>wherever execution is being run<%* } %>.
<%* if (isSubProject) { %>

> [!info] Sub-project of [[<% parentProject %>]]: this Build rolls up into the parent's *(sub-projects are provisional)*
> Link this doc from [[<% parentProject %> - 05 Build]] §Sub-Project Coordination, and honor every hand-off contract declared in [[<% parentProject %> - 04 Architect]] §Cross-Sub-Project Interfaces. A hand-off date that slips here is reported in the parent's roll-up.
<%* } %>

| | |
|---|---|
| **Project Index** | [[<% project %>]] |
| **Architect** | [[<% project %> - 04 Architect]] |
| **Functional Spec** | [[<% project %> - 03 Functional Spec]] |
| **Decisions Log** | [[<% project %> - 02 Decisions Log]] |
<%* if (hasHardware) { %>| **BOM** | [[<% project %> - BOM]] |
| **Wiring** | [[<% project %> - Wiring]] |
<%* } %>| **Resources** | `<% projectFolder %>/_resources/` |

---

## Session Prompt

> [!example] Use this to generate the handoff
> Generate the build handoff for **<% project %>**. Read [[<% project %>]], [[<% project %> - 03 Functional Spec]], [[<% project %> - 04 Architect]], and [[<% project %> - 02 Decisions Log]].<%* if (hasCode) { %> Produce a `CLAUDE.md` body and a `docs/` folder structure I can drop into a fresh repo — ready to serve as context for a Claude Code session.<%* } %><%* if (hasHardware) { %> Also read [[<% project %> - BOM]] and [[<% project %> - Wiring]]; produce a build-order sequence keyed to the measured phases in the Spec, an order-by date for every long-lead part, and a check-in log starter.<%* } else if (isOperational) { %> Produce a Mermaid Gantt of the milestones, a deliverable-owner table, a check-in log starter, and an action plan with the first 3–5 concrete steps.<%* } %> Flag anything in `<% projectFolder %>/_resources/` that should ship with the handoff.

> [!check] Before you start — verify the stages you're handing off
> Re-read [[<% project %> - 04 Architect]], [[<% project %> - 03 Functional Spec]], and [[<% project %> - 02 Decisions Log]] as they stand now — Architect's Spec Sync Check and Outside Review closed, no Open Items. Then run the **Pre-Handoff Gates** below. The handoff ships whatever the docs say, contradictions included.

> [!note]- Working Notes
> *Inline TODOs, rabbit holes, and parked thoughts.*
> -

---

## Pre-Handoff Gates

> [!warning] A contradiction in the docs is a defect the handoff must not ship
> A builder that meets two docs disagreeing will silently pick one — and a test it then writes will lock the pick in. Telling the builder "escalate here" in prose doesn't work: at a contradiction the docs *look* complete, so the builder never notices it's at the seam.

### Contradiction Sweep

*Every rule stated in more than one place — Spec tables, Architect, Decisions Log, Key Constraints — must say the same thing. Check each place the rule appears, not just its changelog.*

| Rule | Where it's stated | Agree? | Fix |
|------|-------------------|--------|-----|
| | | [ ] | |

### Escalation Seams

*Each decision the builder must **not** make alone gets structure, not a sentence: its own milestone with a human gate, or a marker in the artifact the build cannot proceed past.*

| Seam | Why the builder can't decide it | Structure *(milestone + gate / blocking marker)* | Who decides |
|------|----------------------------------|----------------------------------------------|-------------|
| | | | |

*Where money, safety, or law depend on the result, the domain owner supplies **worked examples with expected outputs** before build — the builder consumes them rather than writing its own expected values.*

---

## Handoff Checklist

- [ ] Contradiction Sweep complete — every row agrees
- [ ] Every Escalation Seam has structure (milestone + gate, or a blocking marker), not just a sentence
- [ ] <%* if (hasCode) { %>Repository created<%* } else { %>Execution home chosen (tracker / calendar / shared drive)<%* } %>
- [ ] Decisions Log, Functional Spec, and Architect doc copied into <%* if (hasCode) { %>`docs/`<%* } else { %>the execution home<%* } %>
<%* if (hasCode) { %>- [ ] `CLAUDE.md` written at repo root (body below)
- [ ] Build-layer git conventions applied (see below)
<%* } %>
<%* if (hasHardware) { %>- [ ] Long-lead parts ordered — every part in [[<% project %> - BOM]] with a lead time that lands on the critical path
- [ ] BOM verification pass complete — no `UNVERIFIED` lines remain on critical-path parts
- [ ] Physical-safety table in [[<% project %> - 04 Architect|Architect]] fully checked off
<%* } %>
- [ ] Project index updated: `stage: build`<%* if (hasCode) { %>, `repo` URL added<%* } %>, **Handoff Notes** populated
- [ ] First 3–5 action-plan steps are concrete enough to start on right now
<%* if (hasCode) { %>

---

## Handoff Package *(software)*

> [!info] What goes in the target repo
> Copy the `CLAUDE.md` body below to the repo root, then the three stage docs into `docs/`. Obsidian-flavored syntax (callouts, wikilinks, `==highlights==`) may render oddly outside Obsidian — convert or strip as the target tooling requires.

### `CLAUDE.md` body

```markdown
# <% project %> — Build Brief

Entrypoint for a Claude Code session building <% project %>.

## What you are building

*(synthesized from Functional Spec §1 Purpose — keep it short)*

## Authoritative reference docs

All docs in `docs/` are authoritative. Read in order:

1. `docs/decisions-log.md` — **constraint document.** Do not re-litigate decided items.
2. `docs/functional-spec.md` — what to build.
3. `docs/architecture.md` — how to build it.

## Non-negotiables

*(from the index note's Key Constraints + Decisions Log entries with status `decided`)*

-

## Build order

*(carried from Architect §What Claude Will Build)*

1.

## Success criteria

*(carried from Functional Spec §12)*

- [ ]

## Out of scope

*(carried from Functional Spec §2.3)*

-
```

### `docs/` contents

| Source | Target filename |
|--------|-----------------|
| [[<% project %> - 02 Decisions Log]] | `docs/decisions-log.md` |
| [[<% project %> - 03 Functional Spec]] | `docs/functional-spec.md` |
| [[<% project %> - 04 Architect]] | `docs/architecture.md` |

*Review `<% projectFolder %>/_resources/` and copy anything execution needs (API specs, reference diagrams, sample data) into `docs/resources/`. Skip vault-only material — in-progress sketches, raw photos, links nobody will reopen.*

---

## Build-Layer Git Conventions *(software)*

> [!important] Set git hygiene from day one

- [ ] **Blank `main`** (production) + an **integration branch**; `feature/*` branches off integration
- [ ] Each active branch in its own **git worktree** — avoids the clobbering and mid-deploy races of switching branches in a shared checkout
- [ ] **Build-to-compare / Design Exploration branches are preview-only.** `main` stays blank until a real build is chosen and promoted — that promotion is a deliberate owner decision, never a side effect of a merge
- [ ] `.gitignore` tooling output: `.vercel`, `dist`, `node_modules`
- [ ] Deploy-linked **git author** configured
- [ ] `prepare` / postinstall hooks guarded so they no-op in CI
<%* } %>
<%* if (hasHardware) { %>

---

## Build Order *(hardware)*

*Keyed to the measured phases in [[<% project %> - 03 Functional Spec#11. Implementation Roadmap|Spec §11]]. Each step ends in something seen or measured.*

| # | Step | Phase | Parts needed | Exit criterion *(seen / measured)* | Done |
|---|------|-------|--------------|-----------------------------------|------|
| 1 | | P0 | | | [ ] |
| 2 | | | | | [ ] |

### Order-By Dates

*Every long-lead part, back-dated from the phase that needs it. This is the most common way a hardware schedule slips.*

| Part | Lead time | Needed by (phase) | **Order by** | Ordered |
|------|-----------|-------------------|--------------|---------|
| | | | | [ ] |
<%* } %>
<%* if (hasSchedule) { %>

---

## Schedule — Mermaid Gantt

```mermaid
gantt
    title <% project %> — Execution Schedule
    dateFormat YYYY-MM-DD
    section Phase 1
    Milestone A         :a1, <% date %>, 7d
    Milestone B         :a2, after a1, 14d
    section Phase 2
    Milestone C         :b1, after a2, 21d
```

> [!tip] Replace the placeholders with the real milestones from [[<% project %> - 04 Architect|Architect §Schedule Outline]]. Mermaid renders in Obsidian, GitHub, GitLab, and VS Code — this chart travels.

---

## Check-in Log Starter

> [!info] One row per check-in. PDK does not maintain this for you — this is just the shape; keep it wherever the team actually looks.

| Date | Milestone | Status | Notes |
|------|-----------|--------|-------|
| <% date %> | Kickoff | Started | |
<%* } %>
<%* if (isOperational) { %>

---

## Deliverable Owners *(operational)*

| Deliverable | Owner | Target date | Confirmed with them? |
|-------------|-------|-------------|---------------------|
| | | | [ ] |
<%* } %>

---

## Sub-Project Coordination *(parent projects)*

*Only if this project has sub-projects — leave it empty otherwise. Sub-projects are provisional.*

*The parent's handoff is a coordination roll-up: where each sub-project stands, its own Build, and the hand-off contracts from [[<% project %> - 04 Architect|Architect]] §Cross-Sub-Project Interfaces confirmed with dates. Each sub-project produces its own type-appropriate Build in its own folder.*

| Sub-project | Stage | Build doc | Hand-offs confirmed | Next milestone |
|-------------|-------|-----------|---------------------|----------------|
| | | | [ ] | |

---

## Action Plan

> [!todo] First 3–5 concrete moves
> *Specific enough that you could start the first one right now.*

1.
2.
3.

---

## Success Criteria

*Carried from [[<% project %> - 03 Functional Spec#12. Success Criteria|Spec §12]].*

- [ ]
- [ ]

---

## After This Stage

PDK is out of the loop for <% project %>.
<%* if (hasCode) { %>
**Software:** open Claude Code in the repo, point it at `CLAUDE.md`, start with the first build-order item.
<%* } %>
<%* if (hasHardware) { %>
**Hardware:** work the build order phase by phase. Keep [[<% project %> - BOM]] current as parts are ordered, substituted, or found dead — it outlives this doc and is what repair and rebuild read from.
<%* } %>
<%* if (isOperational) { %>
**Operational:** move the Gantt and check-in log into the team's real tool. Begin with the first milestone.
<%* } %>

If new decisions emerge during execution, append them to [[<% project %> - 02 Decisions Log]] — the log remains the permanent constraint record after this stage closes.

---

*Stage 5 complete → handoff complete.*
