---
title: Project Development Workflow Overview
version: "2.3.0"
updated: 2026-11-29
tags:
  - pdk
  - methodology
aliases:
  - PDK Workflow
  - Workflow Overview
---

# Project Development Workflow Overview
*Finka Labs Development Methodology · ==v2.3.0==*

> [!info] Version history
> Full changelog lives at `CHANGELOG.md` in the repo root. Pre-canonical observations from active use live in [[Field Notes]] — patterns there get promoted into this doc once they stabilize.

---

> [!abstract] Philosophy
> This workflow is designed for a ==single operator building with AI== (Claude). Documentation here serves two purposes simultaneously: capturing product thinking *and* providing context to an AI collaborator who has no memory between sessions.
>
> **Two layers:** The Obsidian vault is the ==planning layer== (Explore → Architect). The code repository is the ==build layer==. The handoff between them is a defined moment — not a blur.
>
> Every document in this kit is written to be handed to Claude at the start of a session. A well-maintained project kit means never having to re-explain the project from scratch.

---

## File Naming Convention

| File | Convention |
|------|-----------|
| Project index note | `[Project Name].md` |
| Project docs base | `[Project Name] - Docs.base` |
| Stage documents | `[Project Name] - [##] [Stage].md` |
| Hardware docs *(hardware / mixed)* | `[Project Name] - BOM.md` · `[Project Name] - Wiring.md` |
| Source material | `_resources/` inside the project folder |

Stage docs use the numbered prefix so filenames are unique across the vault and wikilinks resolve unambiguously. Hardware docs are unnumbered because they aren't stages — they're artifacts that churn on their own cadence and outlive the stage docs.

> [!tip] Templater templates live in the `templates/` folder at the repo root, with the `PDK - ` prefix. Run each template via Templater. The Project Index prompts for the name, creates the project folder and moves itself into it. Stage templates find their project from the folder they're in (or ask, from outside a project) and move and rename themselves. Setup: [[README-StartHere#How to Start a New Project|Start Here]].

---

## Project Types *(added v2.0.0)*

Every project declares a `project_type` on its index note. Stage templates read it and render only the relevant sections — **the templates refuse to instantiate without it.**

| Type | For | Adds |
|------|-----|------|
| `software` | Apps, tools, services | Tech Stack, Data Model, **Trust Boundary**, What Claude Will Build, File Structure, `CLAUDE.md` handoff |
| `hardware` | PCBs, sensors, physical builds | BOM + Wiring docs, sourcing/verification, datasheet validation, power budget, mechanical, physical safety, measured build phases |
| `mixed` | Code **and** hardware | Both |
| `operational` | Events, courses, logistics | Work breakdown, schedule, delegation, deliverable owners |

**To change type mid-project:** log it in the Decisions Log first (prior type, new type, reason), *then* edit the index, then re-instantiate any in-progress stage doc that needs newly-applicable sections. The log captures the *why*.

> [!warning] The paths are not equally proven
> `software` is the well-tested path — the kit grew up software-shaped. `mixed` has been run once. **`hardware` has not yet been exercised on a project that is *only* hardware**, so those branches are newer than they look. **`operational` has not been run at all** — it is a hypothesis about what operational planning needs, not a tested shape.
>
> If you are the first to run one of the untested paths: expect to fight the templates, and change them to suit the project rather than the reverse. That is what promotes a path from provisional to real. Notes on what broke are the most useful thing you can send back.

---

## The Project Index Note

Every project has an index note (`[Project Name].md`) that travels with the project through all stages. It is the ==primary context packet for Claude==.

| Section               | Purpose                                                             | When updated                                 |
| --------------------- | ------------------------------------------------------------------- | -------------------------------------------- |
| **Frontmatter**       | Bases queryable record — stage, status, versions                    | At every stage transition                    |
| **Brief**             | 2–3 sentence project summary                                        | At stage transitions                         |
| **Key Constraints**   | Curated hard rules Claude must never violate                        | During Define, updated as decisions are made |
| **Current Focus**     | What's being worked on right now                                    | Start of each session                        |
| **Open Questions**    | Unresolved items not yet in the Decisions Log                       | Ongoing                                      |
| **Handoff Notes**     | Populated at Build handoff — repo link, context for Claude Code     | At handoff                                   |
| **Document Registry** | Embedded Bases query — auto-shows all stage docs and their versions | Automatic                                    |
| **Sub-Projects** *(v2.3.0)* | Inline Bases view of sub-projects, plus *Out of Sub-Project Structure* — only if the project has sub-projects | When the project splits ([[#Sub-Projects (added v2.3.0, provisional)|Sub-Projects]]) |

> [!tip] Loading context for Claude
> **Quick session:** hand Claude the index note only — Brief, Key Constraints, and Current Focus orient it without reading every doc.
> **Full session:** hand Claude the index note + the relevant stage doc.
> **Never** re-explain from scratch — that's what this document prevents.

---

## Sub-Projects *(added v2.3.0, provisional)*

Some projects are too big for one doc tree: a festival with a ticketing app and a lighting rig, a system made of modules that each need their own spec. A **sub-project** is a full PDK project — its own index, stage docs, `_resources/` and `project_type` — whose folder sits inside its parent's folder.

**Creating one.** Run `PDK - Project Index` and pick the parent at the *Parent project?* prompt. The index lands in `[Parent folder]/[Sub-Project Name]/`. Names stay unique vault-wide, sub-projects included.

**Nothing in frontmatter says "sub-project."** The templates read it from the folders: a project is a sub-project when the folder around its own holds a project index. Moving the folder is the only way to change it, so there's no field to fall out of sync.

**What renders differently:**

| Where | Parent project | Sub-project |
|---|---|---|
| Project index | **Sub-Projects** view (lists the project indexes in folders below) · *Out of Sub-Project Structure* | a "Sub-project of [[Parent]]" line |
| 01 Explore | §The Sub-Projects — what splits off, what stays at this level | inherit the parent's Explore framing |
| 02 Decisions Log | — | the parent's `decided` entries are binding: cite them, don't re-decide them |
| 03 Functional Spec | — | inherit the parent's constraints |
| 04 Architect | §Cross-Sub-Project Interfaces — the contracts between sub-projects | the parent's Architect is binding |
| 05 Build | §Sub-Project Coordination — a roll-up of each sub-project's Build | link this Build from the parent's roll-up |

Parent sections render on every project with a one-line "only if this project has sub-projects" hint; leave them empty otherwise.

> [!warning] Provisional
> No real project has used sub-projects yet. Expect friction, and log the first real use in [[Field Notes]]. Keep nesting to one level: a parent's Sub-Projects view also lists grandchildren.

---

## The Five Stages

> [!tip] Stages are **modes**, not strict linear gates. You can loop back. The key is knowing which mode you're in and what that mode is supposed to produce.

---

### Stage 1 — Explore

> [!note] Purpose
> Get everything out of your head. No structure required.

|                 |                                                                                                          |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| **Mode**        | Free-form conversation with AI — draws out ideas, asks probing questions, finds the edges of the concept. Can run as a spoken dialogue — see [[#Dialogue Mode (added v2.2.0)\|Dialogue Mode]] |
| **Entry point** | A rough name and concept, or something more amorphous — both are valid                                   |
| **Output**      | Raw notes, conversation transcript, rough ideas (not polished)                                           |
| **Done when**   | You can answer "what is this and why does it exist" in ==two sentences without hedging==                 |

**Discovery research:** After the core concept is flushed out, there's a natural pivot — *"what else exists in this space?"*
- If what already exists would ==change what you decide to build== → research here
- If it would only change ==how you build it== → defer to Architect

> [!info] Session prompt
> Each stage doc opens with a pre-written session prompt. As of v2.0.0 it **references prior-stage docs by wikilink** rather than asking you to paste them — any AI that can read files in the vault reads them directly. Copy the prompt to start the session with the right context and framing already loaded. If you're using a chat-only tool that can't read files, share the referenced docs manually.

→ Templater template: `PDK - 01 Explore`

---

### Stage 2 — Define

> [!note] Purpose
> Surface and resolve every significant open question from Explore.

|               |                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Mode**      | Structured interrogation — AI reviews Explore output and systematically asks every unanswered question. Can run as a spoken dialogue — see [[#Dialogue Mode (added v2.2.0)\|Dialogue Mode]] |
| **Output**    | A completed Decisions Log — every significant question has an explicit answer, or an explicit "deferred — here's why" |
| **Done when** | No open questions remain that would block writing the spec. Deferred items are acknowledged and parked.               |

> [!tip] During Define, populate the **Key Constraints** section of the project index note. This is the highest-value action in the entire workflow — it's what lets Claude operate with authority in future sessions.

→ Templater template: `PDK - 02 Decisions Log`

---

### Stage 3 — Specify

> [!note] Purpose
> Describe *what* the product does. Not how.

| | |
|---|---|
| **Mode** | Documentation — AI synthesizes Explore notes and the Decisions Log into a structured Functional Specification |
| **Output** | Functional Specification document |
| **Done when** | A developer (or Claude in a build session) could start working from this document ==without needing to ask product questions==. Technical questions are fine; product questions mean the spec isn't done. |

→ Templater template: `PDK - 03 Functional Spec`

---

### Stage 4 — Architect

> [!note] Purpose
> Decide *how* the product gets built.

| | |
|---|---|
| **Mode** | Research and evaluation — evaluating existing tools, libraries, and frameworks |
| **Output** | Technical Design document — stack choices, build vs. borrow decisions, data model sketch, integration points, and a clear scope for what Claude will actually write |
| **Done when** | A build session could start ==without needing to make major architectural decisions mid-stream== |

**The four build modes:**

| Mode | Definition |
|------|------------|
| **Adopt** | Use an existing tool as-is — near zero custom code |
| **Wrap** | Build a thin layer around something that exists |
| **Integrate** | Connect two things that don't natively talk to each other |
| **Build** | Write from scratch because nothing adequate exists |

> [!tip] Design Exploration — a third path beyond Research-Then-Decide *(added v1.3.0)*
> Some decisions can't be made from research alone — especially aesthetic ones, where *description ≠ experience*. When a key design choice resists a paper decision, don't force it: specify a small **build-to-compare** deliverable. Build 2–3 candidate implementations behind a dev-only surface, view them side by side, and pick from the real thing. List the candidates, the selection criteria, and what happens to the alternatives (often they survive as a builder-playground).
>
> Generalizes beyond visuals — animation curves, transition timing, copy voice samples, UX flow variants. Crucially for autonomous builds: a Design Exploration is a legitimate **escalate-to-human** outcome — the builder builds the candidates, the owner picks.

> [!important] Trust Boundary — not skippable *(added v2.1.0, software / mixed)*
> Architect names every place something less trusted can reach something more trusted, with a **fail-closed rule** and a **refusal test** proven to fail without its guard. The doc names the input each boundary must survive and where its proof lives; the test cases and their mutations live with the code. Architect is the stage most often absorbed into another doc — when it is, the Trust Boundary section **moves with it**, into the Functional Spec at minimum. It is never dropped with the doc.

> [!tip] Outside Review closes the stage *(added v2.1.0)*
> Before Architect is complete, someone who did not write it reviews it — a fresh AI session given only the stage docs, a different model, or a person. Mechanical checks run first (links, frontmatter, `UNVERIFIED` items), judgment second. The author cannot check their own interpretation; that's the gap a passing test can't close either — a green gate verifies mechanics, never semantics.

→ Templater template: `PDK - 04 Architect`

---

### Stage 5 — Build (Handoff)

> [!note] Purpose
> Hand off to the build layer. Implementation lives in the repository, not the vault.

Stage 5 has its own template as of v2.0.0 — `PDK - 05 Build`. It generates type-appropriate handoff artifacts (a `CLAUDE.md` body + `docs/` package for software; build order, order-by dates, and a check-in log for hardware; Gantt and deliverable owners for operational), then PDK exits. **It is not a tracker** — the Gantt and check-in log are starter shapes to move into whatever tool the work actually lives in.

The Architect doc being complete is the trigger. At handoff:

1. Create the repository
2. Bring the Decisions Log, Functional Spec, and Architect doc into `docs/` in the repo
3. Set up `CLAUDE.md` in the repo root — distilled from the index note's Key Constraints and Current Focus
4. Update the project index note: set `stage: build`, add `repo` URL to frontmatter, populate **Handoff Notes**
5. **Set up the build-layer git conventions** *(added v1.3.0)*, so git hygiene is right from day one: a blank `main` (production) + an integration branch + `feature/*` branches, each in its own **git worktree** when working in parallel (one folder per branch, shared `.git` — avoids the clobbering and mid-deploy races of switching branches in a shared checkout); any **build-to-compare / Design Exploration** branches are **preview-only**, and `main` stays blank until a real build is chosen and promoted (a deliberate decision); `.gitignore` tooling output (`.vercel`, `dist`, `node_modules`); set the deploy-linked git author; and guard `prepare`/postinstall hooks so they no-op in CI.

> [!warning] Pre-Handoff Gates *(added v2.1.0)*
> Before step 1, the Build doc runs two gates. **Contradiction Sweep:** every rule stated in more than one doc must agree — a builder meeting two versions silently picks one, and its tests then lock the pick in. **Escalation Seams:** each decision the builder must not make alone gets *structure* — its own milestone with a human gate, or a blocking marker — never just a sentence telling it to escalate. Where money, safety, or law ride on the result, the domain owner supplies worked examples with expected outputs before build.

> [!warning] The vault's role shifts at handoff
> Obsidian becomes ==archival==, not active. The repo holds the live build context. If product decisions change during Build, update the Decisions Log here for the record — but the repo's `docs/` is what Claude Code reads.

→ Templater template: `PDK - 05 Build`

---

## Dialogue Mode *(added v2.2.0)*

An **optional** way to run **Explore** and **Define**: a free-flowing spoken (or free-typed) conversation with an AI thinking partner, instead of filling a doc at the desk. It's for getting ideas out of your head and stress-testing them while they're still soft — the AI draws out, pushes back, and brings in what the world already knows. Specify and Architect stay at the desk; they're synthesis and research, not conversation.

**Setup is one file.** Give the assistant [[Dialogue Packet]] (as project knowledge, a custom assistant, or a pasted system prompt) — it holds the role, the moves, and the output shapes. Any voice-capable assistant that can search the web works. Each stage template carries a *Dialogue session prompt* to start from.

**The moves** — named aloud by the AI, callable by you at any time:

| Move | Purpose |
|---|---|
| **Draw out** | What it is, why it exists, who it's for — no structure yet |
| **Challenge** | Are we asking the right question? What are we assuming? The hard case |
| **Widen** | Prior art, references, real-world examples (web search) — labeled as the AI's suggestions |
| **Converge** | Decisions captured one at a time; "don't know yet" stays `open`, never forced |
| **Sweep** | "What haven't we asked?" — the closing scan, including how similar systems do it |

Explore leans on Draw out → Challenge → Widen; Define leans on Challenge → Converge → Sweep.

**Each session ends with three things:** the full transcript (the record), the populated stage doc (the structure) — both generated silently, never read aloud — and a **three-question retro** (which move helped, which fell flat, what was missing). File the transcript and doc into the project folder; log retro patterns in [[Field Notes]]. The move list is meant to evolve: a move that keeps paying gets sharper, one that keeps falling flat gets rethought — through the normal promotion rule.

> [!warning] An existing system the AI can't see
> Dialogue is strong on intent and principles, unreliable on architecture for a system it has no view of — it will confidently propose shapes that don't fit. Give it a short context packet (how the system is built today, hard constraints), or treat every architecture call from the session as provisional until checked at the desk.

---

## The Hardware Track *(added v2.0.0)*

Switched on by `project_type: hardware` or `mixed`. Two standalone docs plus four Architect sections. **A first cut, expected to change** — it was generalized from a single real build, so treat the shape as provisional.

| Artifact | Why it's separate |
|---|---|
| `PDK - BOM` | Parts, prices, suppliers, per-supplier ordering. Churns independently (prices move, stock evaporates) and outlives the stage docs — it's what repair and the second unit read from. Carries `bom_snapshot:` / `reviewed:` freshness dates |
| `PDK - Wiring` | Block diagram + signal table. **Planning layer only** — the real EDA schematic lives in the repo's `hardware/`. This doc is the map; the repo holds the territory |

Architect gains **sourcing & verification** (confirm every part on the vendor page; mark `UNVERIFIED` rather than guess — never fabricate a part number, price, or URL), **datasheet validation** (prove load-bearing specs against *this* project's operating point), **power budget**, **mechanical**, and **physical safety** as a first-class section rather than a line in Non-Functional Requirements.

Hardware also replaces the soft MVP/Phase-2/3 roadmap with **measured build phases** — P0–Pn, each with an exit criterion you can *see or measure*. A phase without a measurable exit is a wish.

> [!tip] Order-lead-time is a schedule item, not a purchasing detail. A 6-week part on the critical path outranks any amount of build effort.

---

## The Decisions Log

> [!important]
> The Decisions Log is the ==connective tissue== across all stages. It starts being populated during Explore (as things get resolved organically), gets completed during Define, informs the Spec, and travels with the project into Build.
>
> In an AI-assisted build workflow, it serves a second function: it's a **constraint document** that tells Claude *"these things are already decided — don't re-litigate them or suggest alternatives."*
>
> The **Key Constraints** section of the index note is a curated distillation of this log — not a copy.
>
> **A re-scope never silently drops a `decided` entry** *(added v2.1.0)*. It stays in force or is explicitly superseded — a new entry, the old one marked `superseded` and pointing to it. A decision that just vanishes gets re-litigated.

---

## Stage Transitions

```mermaid
flowchart TD
    I([Project Index Note\ncreated]) --> E

    E([Stage 1 · Explore]) --> DR{Discovery research\nrelevant?}
    DR -->|"Changes **what** we build?"| ER[Research in Explore]
    DR -->|"Only changes **how**"| D
    ER --> D

    D([Stage 2 · Define]) --> DL[Decisions Log completed\nKey Constraints populated]
    DL --> S

    S([Stage 3 · Specify]) --> FS[Functional Spec completed]
    FS --> A

    A([Stage 4 · Architect]) --> TD[Tech Design completed]
    TD --> H

    H([Handoff\nrepo created · docs/ seeded\nindex note updated]) --> B

    B([Build · Claude Code\nlives in repository])

    style I fill:#2d3a4a,color:#fff
    style E fill:#4a4a4a,color:#fff
    style D fill:#4a4a4a,color:#fff
    style S fill:#4a4a4a,color:#fff
    style A fill:#4a4a4a,color:#fff
    style H fill:#5a4a2a,color:#fff
    style B fill:#2d6a4f,color:#fff
```

> [!check] Verify, then advance *(added v2.1.0)*
> Each stage opens by re-reading the docs it builds on **as they stand now** — not as remembered — and fixing anything stale before starting. Stages 3–5 carry this as a check callout under the session prompt. A stage built on a stale doc inherits its errors: when the next stage trusts the last one's changelog instead of its text, a decision recorded in the log never reaches the spec.

---

## Frontmatter Vocabulary

> [!info] Field semantics
> Templates use a small set of frontmatter fields with specific meanings. Keep usage consistent across projects so cross-project queries return clean results.

### `project_type:` (Project Index — required; copied to stage docs at creation)

`software` · `hardware` · `mixed` · `operational`. Drives conditional rendering in every stage template; they refuse to instantiate without it. See [[#Project Types (added v2.0.0)|Project Types]] above.

### `stage:` (Project Index + stage docs)

The methodology stage the project (or doc) is currently in.

| Value | Meaning |
|-------|---------|
| `explore` | Stage 1 — getting the concept out of your head |
| `define` | Stage 2 — resolving open questions |
| `specify` | Stage 3 — writing the Functional Spec |
| `architect` | Stage 4 — technical design |
| `build` | Stage 5 — implementation in the code repo |

### `stage_status:` (Project Index only)

Where the project is *within* the current stage. Separates "current stage" from "ready for the next one."

| Value | Meaning |
|-------|---------|
| `in-progress` | Actively working at this stage |
| `ready-to-advance` | Current stage complete, next stage not yet started |
| `blocked` | Waiting on something external |

### `status:` (stage docs)

The state of the individual stage document.

| Value | Meaning |
|-------|---------|
| `draft` | Initial scaffolding, content sparse |
| `in-progress` | Actively being written |
| `active` | Populated and being maintained |
| `complete` | Finalized; no further edits expected at this stage |
| `superseded` | Replaced by a newer version of the same doc |

### `version:` and `spec_version:` (Project Index)

`version:` tracks the project's overall maturity (your call when to bump). `spec_version:` tracks the Functional Spec specifically — bump whenever the Spec is materially revised after first publication.

### `pdk_version:` (all stage docs)

Stamped at creation from the template. Lets you grep across a vault to find docs created from older PDK versions and decide whether to migrate.

> [!warning] Never bump `pdk_version` on an existing doc
> It records **what the doc was authored with**, not what it currently conforms to. Bumping it during a migration destroys the exact signal the field exists to provide — you lose the ability to find pre-migration docs at all. Use `pdk_migrated:` instead.

### `pdk_migrated:` (added v2.0.0)

The PDK version a doc was **retrofitted to**, when it was authored under an earlier one. Absent on docs created natively at the current version — so `pdk_version` and `pdk_migrated` together answer three distinct questions:

| Frontmatter | Means |
|---|---|
| `pdk_version: "2.0.0"`, no `pdk_migrated` | Authored natively at v2.0.0 |
| `pdk_version: "1.3.0"` + `pdk_migrated: "2.0.0"` | Authored at v1.3.0, retrofitted to the v2.0.0 schema. Frontmatter conforms; the body may still be v1-shaped |
| `pdk_version: "1.3.0"`, no `pdk_migrated` | Not yet migrated |

A migrated doc is **not** the same as a rewritten one. Migration is deliberately additive — bring frontmatter into conformance and add missing sections, but leave existing structure and numbering alone so cross-references between project docs don't break.

---

## Notes on Working With AI

> [!tip] Each stage has a different AI role
> - **Explore:** curious listener
> - **Define:** interrogator
> - **Specify:** synthesizer
> - **Architect:** researcher and evaluator
> - **Build:** implementer (in Claude Code, not Claude chat)

> [!info] Context packets matter
> At the start of any session, hand Claude the index note. For deep work, add the relevant stage doc. The more complete the context, the less re-explanation needed.

> [!warning] Specs drift
> As Build progresses, decisions change. Keep the project Decisions Log updated. The spec doesn't need to be perfect — it needs to be ==current enough== that a new session can start without confusion.

> [!note] Deferred is not forgotten
> Items marked `deferred` in the Decisions Log should be reviewed at the start of the next relevant phase, not lost.

---

*PDK v2.3.0 · [[README-StartHere|Back to Start Here]] · [CHANGELOG](../CHANGELOG.md)*
