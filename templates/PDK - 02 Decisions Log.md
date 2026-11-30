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
const target = tp.obsidian.normalizePath(`${projectFolder}/${project} - 02 Decisions Log`);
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
const date = tp.date.now("YYYY-MM-DD");
if (tp.config.target_file.path !== target + ".md") await tp.file.move(target);
-%>
---
title: "<% project %> — Decisions Log"
type: project-doc
project_type: <% projectType %>
pdk_version: "2.3.0"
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
*Started <% date %> · Last updated <% date %> · Type: `<% projectType %>`*

> [!abstract] How to Use
> This log captures every significant decision made across all stages of the project. It starts being populated during [[<% project %> - 01 Explore|Explore]] and travels with the project through Build.
>
> **In an AI-assisted build workflow, this document is also a ==constraint document==.** Hand it to Claude at the start of a build session — it tells Claude: *"these things are already decided, don't re-litigate them."*
>
> If the Spec and the Architect doc ever disagree, ==the Decisions Log wins==.

> [!info] Decision Statuses
> - `decided` — resolved, locked in
> - `deferred` — consciously parked for a later phase, with a reason
> - `open` — not yet resolved, needs attention
> - `superseded` — changed after being decided; old decision preserved for reference
>
> **A re-scope never silently drops a `decided` entry.** It stays in force, or it is explicitly superseded — a new entry, the old one marked `superseded` and pointing to it. A decision that just vanishes gets re-litigated.
<%* if (isSubProject) { %>

> [!important] Sub-project of [[<% parentProject %>]]: the parent's log is binding *(sub-projects are provisional)*
> Every `decided` entry in [[<% parentProject %> - 02 Decisions Log]] holds here as a constraint. Don't re-decide it in this log — cite it by number where it matters. Record only decisions specific to this sub-project's scope; a parent decision that has to change is changed in the parent's log, first.
<%* } %>

---

## Session Prompt

> [!example] Use this to start a Define session
> I'm working through the Define stage for **<% project %>**. Read [[<% project %>]] and [[<% project %> - 01 Explore]], then systematically surface every significant open question — edge cases, constraints, integrations, technical assumptions, user roles, out-of-scope items — and help me resolve them one by one. Push back if my answers don't hold up; for each resolution we add an entry here.<%* if (hasHardware) { %> This is a hardware project — press on part availability, tolerances, power budget, enclosure and mounting, environmental rating, and safety, since those lock in early and are expensive to reverse.<%* } else if (isOperational) { %> This is an operational project — focus on roles, scheduling, resource needs, deliverable ownership, and dependencies between people.<%* } %> Source material lives in `<% projectFolder %>/_resources/` — read what's relevant directly.

> [!example]- Dialogue session prompt *(optional — voice or free-form chat)*
> Let's run **Define** for **<% project %>** as a dialogue, using the PDK Dialogue Packet. Here's the current Explore doc and Decisions Log: [paste or attach]. Lead with **Challenge** — are we asking the right question, and what are we assuming? — then **Converge**: surface every open question and resolve them one at a time; "I don't know yet" is a valid answer, logged as `open` or `deferred` with the reason. Bring in references or real examples (**Widen**) when they'd change a decision. Before we stop, **Sweep**: what haven't I asked? Then give me the transcript and the updated `<% project %> - 02 Decisions Log` silently as files, and ask me the three retro questions.

> [!note]- Working Notes
> *Inline TODOs, rabbit holes, and parked thoughts. Keeps the main doc clean while captures live with the project.*
> -

---

## Entry Checklist

> [!todo] At Define entry, before opening new questions
> - [ ] **Port accumulated decisions.** If this project has a seed or meta-exploration log (a scratch exploration doc, an idea note, a prior conversation), port every committed decision into the Full Decision Log below in canonical shape *first*. Anything not ported becomes a Stage 2 Open Item — the boundary falls out for free.
> - [ ] **Quick-win pass.** Rapid-fire the obvious decisions before the hard ones. If you can answer in under 30 seconds, decide it now and log it. Define is for the questions that need real interrogation.
> - [ ] For a decision that's *directional* but not *locked*: file it as `decided` **and** add an Open Item saying "confirm or revise Decision #X before Spec." Avoids the false binary.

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
