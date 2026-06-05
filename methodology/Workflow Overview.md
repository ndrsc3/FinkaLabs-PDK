---
title: Project Development Workflow Overview
version: "1.3.0"
updated: 2026-06-05
tags:
  - pdk
  - methodology
aliases:
  - PDK Workflow
  - Workflow Overview
---

# Project Development Workflow Overview
*Finka Labs Development Methodology · ==v1.3.0==*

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

Stage docs use the numbered prefix so filenames are unique across the vault and wikilinks resolve unambiguously.

> [!tip] Templater templates live in the `templates/` folder at the repo root, with the `PDK - ` prefix. Run each template via Templater — it prompts for the project name and renames the file automatically.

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

> [!tip] Loading context for Claude
> **Quick session:** hand Claude the index note only — Brief, Key Constraints, and Current Focus orient it without reading every doc.
> **Full session:** hand Claude the index note + the relevant stage doc.
> **Never** re-explain from scratch — that's what this document prevents.

---

## The Five Stages

> [!tip] Stages are **modes**, not strict linear gates. You can loop back. The key is knowing which mode you're in and what that mode is supposed to produce.

---

### Stage 1 — Explore

> [!note] Purpose
> Get everything out of your head. No structure required.

|                 |                                                                                                          |
| --------------- | -------------------------------------------------------------------------------------------------------- |
| **Mode**        | Free-form conversation with AI — draws out ideas, asks probing questions, finds the edges of the concept |
| **Entry point** | A rough name and concept, or something more amorphous — both are valid                                   |
| **Output**      | Raw notes, conversation transcript, rough ideas (not polished)                                           |
| **Done when**   | You can answer "what is this and why does it exist" in ==two sentences without hedging==                 |

**Discovery research:** After the core concept is flushed out, there's a natural pivot — *"what else exists in this space?"*
- If what already exists would ==change what you decide to build== → research here
- If it would only change ==how you build it== → defer to Architect

> [!info] Session prompt
> Each stage doc opens with a pre-written session prompt — paste it into Claude to start the session with the right context and framing already loaded.

→ Templater template: `PDK - 01 Explore`

---

### Stage 2 — Define

> [!note] Purpose
> Surface and resolve every significant open question from Explore.

|               |                                                                                                                       |
| ------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Mode**      | Structured interrogation — AI reviews Explore output and systematically asks every unanswered question                |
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

→ Templater template: `PDK - 04 Architect`

> [!tip] Design Exploration — a third path beyond Research-Then-Decide *(added v1.3.0)*
> Some decisions can't be made from research alone — especially aesthetic ones, where *description ≠ experience*. When a key design choice resists a paper decision, don't force it: specify a small **build-to-compare** deliverable. Build 2–3 candidate implementations behind a dev-only surface, view them side by side, and pick from the real thing. List the candidates, the selection criteria, and what happens to the alternatives (often they survive as a builder-playground).
>
> Generalizes beyond visuals — animation curves, transition timing, copy voice samples, UX flow variants. Crucially for autonomous builds: a Design Exploration is a legitimate **escalate-to-human** outcome — the builder builds the candidates, the owner picks.

---

### Stage 5 — Build (Handoff)

> [!note] Purpose
> Hand off to the build layer. Implementation lives in the repository, not the vault.

The Architect doc being complete is the trigger. At handoff:

1. Create the repository
2. Bring the Decisions Log, Functional Spec, and Architect doc into `docs/` in the repo
3. Set up `CLAUDE.md` in the repo root — distilled from the index note's Key Constraints and Current Focus
4. Update the project index note: set `stage: build`, add `repo` URL to frontmatter, populate **Handoff Notes**
5. **Set up the build-layer git conventions** *(added v1.3.0)*, so git hygiene is right from day one: a blank `main` (production) + an integration branch + `feature/*` branches, each in its own **git worktree** when working in parallel (one folder per branch, shared `.git` — avoids the clobbering and mid-deploy races of switching branches in a shared checkout); any **build-to-compare / Design Exploration** branches are **preview-only**, and `main` stays blank until a real build is chosen and promoted (a deliberate decision); `.gitignore` tooling output (`.vercel`, `dist`, `node_modules`); set the deploy-linked git author; and guard `prepare`/postinstall hooks so they no-op in CI.

> [!warning] The vault's role shifts at handoff
> Obsidian becomes ==archival==, not active. The repo holds the live build context. If product decisions change during Build, update the Decisions Log here for the record — but the repo's `docs/` is what Claude Code reads.

> [!info] `docs/` setup for Claude Code is a future extension of this kit — to be documented separately.

---

## The Decisions Log

> [!important]
> The Decisions Log is the ==connective tissue== across all stages. It starts being populated during Explore (as things get resolved organically), gets completed during Define, informs the Spec, and travels with the project into Build.
>
> In an AI-assisted build workflow, it serves a second function: it's a **constraint document** that tells Claude *"these things are already decided — don't re-litigate them or suggest alternatives."*
>
> The **Key Constraints** section of the index note is a curated distillation of this log — not a copy.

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

---

## Frontmatter Vocabulary

> [!info] Field semantics
> Templates use a small set of frontmatter fields with specific meanings. Keep usage consistent across projects so cross-project queries return clean results.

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

*PDK v1.3.0 · [[README-StartHere|Back to Start Here]] · [CHANGELOG](../CHANGELOG.md)*
