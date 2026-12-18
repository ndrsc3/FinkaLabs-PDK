# Changelog

All notable changes to the Finka Labs PDK are documented here.

This project follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html):

- **MAJOR** — breaking changes to the methodology (stages renamed, removed, or reordered; required-field changes)
- **MINOR** — new templates, new stages, new methodology sections; backwards-compatible additions
- **PATCH** — fixes to docs, typos, broken references; no methodology impact

Each version corresponds to a git tag and a GitHub Release with release notes.

---

## [2.3.1] — 2026-12-17

Shorter names for the docs a Build handoff copies into the code repo. No methodology change; existing projects keep working.

### Changed

- **`PDK - 05 Build` writes `docs/decisions.md` and `docs/spec.md`**, in place of `docs/decisions-log.md` and `docs/functional-spec.md`. `docs/architecture.md` is unchanged. One short set of names, the same in every project's repo. A project already handed off can keep its old names, or rename the two files and the paths in its `CLAUDE.md` read order.

## [2.3.0] — 2026-11-29

Projects now place themselves, and a large project can split into **sub-projects**. All additive: no new required fields, and existing projects keep working; see *Migrating* below.

### Added

- **Sub-projects** *(provisional)*: a sub-project is a full PDK project whose folder sits inside its parent's. Pick the parent when you create the index; nothing extra goes in frontmatter, since sub-project status is read from the folders. Parents get a Sub-Projects view on the index, §The Sub-Projects in Explore, §Cross-Sub-Project Interfaces in Architect and §Sub-Project Coordination in Build. Sub-projects get a callout in each stage doc pointing at the parent's binding decisions. Documented in `methodology/Workflow Overview.md` § Sub-Projects. Untested on a real project yet: reports of the first real use are welcome.
- **The Project Index creates its own folder.** Run it on a new note anywhere: it asks for the name, the parent project (or none), the type and the project tag, then creates the folder and moves itself in. The projects folder is one line at the top of the template (`projectsRoot`, default `Projects`).
- **Project tag prompt** on the Project Index, defaulting to the name in lowercase-hyphenated form and capped at 30 characters, so a long project name can carry a short tag. Stage docs read the tag from the index.
- **One-time Obsidian setup** and **"How a stage doc finds its project"** in `methodology/README-StartHere.md`, plus troubleshooting rows for the new messages.

### Changed

- **Stage templates find their project from the folder**, not from a typed name: they walk up to the nearest folder holding a project index, so a doc in a project subfolder finds it too. A note created in your new-notes inbox, or outside any project, gets a list of projects to pick from. Each template then moves and renames itself into the project folder in one step, and stops before moving if that file already exists. The project-name prompt is gone.
- **Names stay unique:** the Project Index refuses a name already used by any note in the vault, and allows one project per folder.
- **Resource paths follow the project's folder**, so a sub-project's `_resources/` links resolve.
- **The new-notes inbox is read from your settings**: only when new notes go to a folder (Settings → Files and links) is that folder skipped by the project lookup. No folder name is assumed.

### Fixed

- `PDK - 04 Architect` § Schedule Outline had a "hardware / operational" label branch that could never render (a project has one type).

### Not in this release

Two proposals are open for anyone who needs them: [team projects](https://github.com/ndrsc3/FinkaLabs-PDK/issues/1) and [an HTML edition](https://github.com/ndrsc3/FinkaLabs-PDK/issues/2) for using the PDK without Obsidian.

### Migrating from 2.2.x

Nothing breaks. Leave `pdk_version` alone on existing docs. Re-copy the templates. A stage doc now finds its project by folder, so keep each project's index in the project's own folder (one index per folder), the way the setup steps always laid it out. Stage docs read the project tag as the index's **first tag other than `project`**, so keep the project's own tag ahead of any other tags on the index.

---

## [2.2.0] — 2026-11-27

Two methodology releases in one: the hardening pass first written as 2.1.0 (never tagged separately), and Dialogue Mode (2.2.0). All additive. Existing projects keep working; see *Migrating* below.

### Added — Dialogue Mode (2.2.0)

- **Dialogue Mode** for Explore and Define (`methodology/Workflow Overview.md`): an optional spoken or free-typed conversation with an AI thinking partner, worked through five named **moves**: Draw out · Challenge · Widen · Converge · Sweep. Each session ends with a transcript, the populated stage doc, and a three-question retro, so the moves themselves can evolve.
- **`methodology/Dialogue Packet.md`**: one file to upload to any voice-capable assistant. It holds the role, the moves, the Explore and Decisions Log output skeletons, and the closing routine.
- **Dialogue session prompt** in `PDK - 01 Explore` and `PDK - 02 Decisions Log`, plus a pointer tip in `README-StartHere.md`.

### Added — hardening (2.1.0)

- **Trust Boundary** section in `PDK - 04 Architect` (software / mixed): every place something less trusted can reach something more trusted, each with a fail-closed rule and a named refusal test. The doc names the input each boundary must survive and where its proof lives. The test cases and their mutations live with the code. Not skippable: if Architect is absorbed into another doc, this section moves with it.
- **Outside Review** in `PDK - 04 Architect`: before the stage closes, someone who didn't write the doc reviews it. Mechanical checks run first, judgment second.
- **Pre-Handoff Gates** in `PDK - 05 Build`: a **Contradiction Sweep** (every rule stated in more than one doc must agree) and **Escalation Seams** (each decision the builder must not make alone gets a milestone with a human gate or a blocking marker, not a sentence). Where money, safety, or law depend on the result, the domain owner supplies worked examples with expected outputs before build. This came from a build where a contradiction between docs shipped and a test locked the wrong reading in.
- **Verify, then advance**: Stages 3–5 open with a check callout to re-read the docs they build on as they stand now, and fix anything stale before starting.
- **No silent drops** in the Decisions Log: a re-scope never removes a `decided` entry; it stays in force or is explicitly `superseded`.

### Added — docs

- **"When to Use It — and When Not To"** in `methodology/README-StartHere.md` — explicit criteria for skipping the kit: you already know what you're building, the project is smaller than the planning, or you only need tracking (PDK ends at planning; it is not a tracker).
- **Troubleshooting table** in `methodology/README-StartHere.md` — symptom / likely cause / fix for the common instantiation failures: missing index, unset `project_type`, name collisions in the vault-wide lookup, capitalised type values, empty conditional sections, an unconfigured Docs.base, and the hardware-only templates refusing to run.

### Changed

- The Explore session framing now says the AI may push back on assumptions and bring in outside references, labeled as its own suggestions. The old "not to organize or evaluate" becomes "not to organize it prematurely".
- `software` row of the Project Types table lists Trust Boundary.
- The Explore and Define **Mode** rows in the Workflow Overview point to Dialogue Mode, and the repo README's Explore mode reads "Thinking partner".

### Migrating from 2.0.x

Nothing breaks. Leave `pdk_version` alone on existing docs. To pick up the new sections, add them by hand or re-instantiate the stage doc. If you do, stamp `pdk_migrated: "2.2.0"` (see *Frontmatter Vocabulary*). For a software project already past Architect, a Trust Boundary table is the one addition worth backfilling.

---

## [2.0.0] — 2026-07-25

**Breaking.** Projects now declare a `project_type` and the stage templates render conditionally against it. The field is **required** — stage templates refuse to instantiate without it, which is what makes this a MAJOR rather than a MINOR. Existing projects keep working once the field is added to their index note; see *Migrating* below.

Prior versions assumed every project produced software. v2 keeps that path intact and adds three more.

### Added

- **Project types** — `software` · `hardware` · `mixed` · `operational`, declared once on the Project Index and copied to stage docs at creation. Every stage template reads it and renders only the applicable sections; session prompts shift emphasis to match. Documented in `methodology/Workflow Overview.md` § Project Types.
- **Stage 5 template** (`PDK - 05 Build`) — the handoff stage finally has a template instead of a prose checklist. Generates type-appropriate artifacts: a `CLAUDE.md` body plus `docs/` package for software, build order with order-by dates and a check-in log for hardware, Gantt and deliverable owners for operational. Explicitly **not a tracker** — the Gantt and log are starter shapes to move into a real tool.
- **Hardware track** — two standalone templates, `PDK - BOM` (parts, sourcing, per-supplier ordering, `bom_snapshot:`/`reviewed:` freshness dates) and `PDK - Wiring` (block diagram, signal table, grounding, connector pinout, safety interlock path). Both sit outside the numbered stages because they churn on their own cadence and outlive the stage docs.
- **Hardware sections in Architect** — sourcing & verification (confirm every part on the vendor page; mark `UNVERIFIED` rather than guess), datasheet & spec validation against the project's actual operating point, power budget, mechanical design notes, and **physical safety as a first-class section** rather than a line in Non-Functional Requirements.
- **Measured build phases** — for hardware, the Spec's roadmap replaces soft MVP/Phase-2/3 with P0–Pn, each carrying an exit criterion you can *see or measure*. A phase without a measurable exit is a wish.
- **Hardware Spec sections** — Hardware Subsystems and Performance Constraints, including an Environmental Envelope. Both carry a "cross-reference rather than duplicate" note: on a mixed project the standard sections often already carry this content.
- **Fail-fast template validation** — stage templates locate the Project Index, verify it is a project index, and stop with a clear Notice if `project_type` is missing. Prevents a stage doc silently rendering the wrong shape.
- **Per-project `_resources/` convention** — a folder for source material (datasheets, PDFs, mockups, a `links.md` of external references) that stage sessions can be pointed at. Keeps stage docs scannable and source material verbatim.
- **Decisions Log entry checklist** — port accumulated decisions from any prior exploration log at Define entry, then a quick-win pass before the hard questions. Includes the `decided` + Open Item pattern for decisions that are directional but not locked.
- **`pdk_migrated:` frontmatter field** — records the version a doc was *retrofitted to*, distinct from `pdk_version:` which records what it was *authored with*.

### Changed

- **Session prompts reference prior-stage docs by wikilink** instead of asking you to paste them. Any AI that can read vault files reads them directly. Chat-only tools still need docs shared manually.
- **Architect section headings are unnumbered.** Fixed numbers can't survive conditional rendering — a suppressed section leaves a gap and every downstream number is wrong. Cross-reference Architect sections by name. The Functional Spec keeps its numbered 1–12 spine, which is type-agnostic, and adds conditional sections after it.
- **`pdk_version:` semantics clarified** — it is stamped at creation and **must never be bumped on an existing doc**. Bumping it during a migration destroys the signal the field exists to provide.

### Migrating from 1.x

Additive, not a rewrite. Per project: add `project_type` to the index note, and add `pdk_migrated: "2.0.0"` — **leave `pdk_version` at whatever the doc was authored with**. Stage docs need no changes unless you want to filter them by type. Don't renumber existing Architect docs to match the new unnumbered convention; cross-references between your project docs will break. Add missing sections rather than restructuring existing ones.

---

## [1.3.0] — 2026-06-05

Additive release. Two methodology additions grounded in real PDK use — a web-app build and a head-to-head autonomous-build experiment. **No sections removed.**

### Added

- **Design Exploration** — a third path beyond Research-Then-Decide, in `Workflow Overview.md` (Stage 4) and a new optional **§2b** in `PDK - 04 Architect.md`. For a design decision that can't be settled from research alone (especially aesthetic ones, where *description ≠ experience*), specify a small **build-to-compare** deliverable — build 2–3 candidates behind a dev-only surface, view them side by side, and pick from the real thing. In an autonomous build this is a legitimate **escalate-to-human** outcome: the builder builds the candidates, the owner picks.
- **Build-layer git conventions** at Stage 5 (Build Handoff), in `Workflow Overview.md`: a blank `main` (production) + an integration branch + `feature/*` in their own **git worktrees** (avoids the clobbering and mid-deploy races of switching branches in a shared checkout); **build-to-compare / Design Exploration branches are preview-only** and `main` stays blank until a real build is chosen and promoted; `.gitignore` tooling output (`.vercel`, `dist`, `node_modules`); set the deploy-linked git author; guard `prepare`/postinstall hooks so they no-op in CI.

---

## [1.2.0] — 2026-05-23

Additive release driven by a usage audit across six real projects in the original Finka Labs vault. Every change here is grounded in observed patterns from real PDK usage — see the audit findings for evidence. **No sections were removed** — empty slots are scaffolding for future growth.

### Added

- **Competitive Landscape table** (optional) in `PDK - 01 Explore.md` under Discovery Research. Three of four research-driven projects in the source vault already created this organically in Explore — formalizing the slot. The Architect template's Selection Research section now points back rather than duplicating.
- **Spec Sync Check** (§10) in `PDK - 04 Architect.md` — a closing checkpoint that audits any decisions made during Architect against the Functional Spec, with explicit "what to back-propagate vs. what stays in Architect" guidance. Addresses an observed failure mode where Architect-phase decisions invalidated the Spec without anyone updating it.
- **Working Notes callout** at the top of every template (Project Index + 4 stage docs) — a collapsible slot for inline TODOs, rabbit holes, and parked thoughts so they don't get jammed into the wrong section.
- **Future Explorations section** in `PDK - Project Index.md` — a formal slot for adjacent project sparks that aren't Phase 2 deferrals but are worth keeping the trail to.
- **`stage_status:` frontmatter field** on Project Index — `in-progress` / `ready-to-advance` / `blocked`. Separates "current stage" from "ready to advance to next stage" so the `stage:` field doesn't have to do both jobs.
- **Frontmatter Vocabulary section** in `Workflow Overview.md` — defines the value sets for `stage:`, `stage_status:`, `status:`, `version:`, `spec_version:`, and `pdk_version:`. Fixes inconsistent `status:` usage observed across projects.
- **Pointer from Architect §2 back to Explore Competitive Landscape** — keeps the two stages from duplicating work.
- **`Field Notes.md`** in `methodology/` — methodology-scoped journal for observations from active PDK use, with a three-stage promotion rule (first instance → recurring → promoted to canon). Fills the gap between Working Notes (project-scoped) and the CHANGELOG (post-promotion record). Lets the methodology evolve from raw signal rather than premature version bumps.

### Changed

- `pdk_version:` bumped to `1.2.0` in all 5 templates.
- **Repo structure flattened** — templates moved from `_resources/_templates/pdk/` to top-level `templates/`, and methodology docs moved from `Methods/Project Development Kit/` to top-level `methodology/`. Removes layers of nesting; users can adopt the kit without inheriting opinions about where things live in their own vault. Update your Templater "Template folder location" setting if needed.

---

## [1.1.0] — 2026-05-22

### Added
- **`pdk_version:` field** in every template's frontmatter — so instantiated project docs carry the PDK version they were created from. Lets you grep across a vault to find docs on stale template versions.
- **`Project Docs.base` template** at `_resources/_templates/pdk/Project Docs.base` — a manual-copy template for the per-project Bases view referenced in the setup steps. (Previously referenced in `README-StartHere.md` but the template file was missing.)
- **`CHANGELOG.md`** at repo root — hoisted from the table inside `Workflow Overview.md` so version history is discoverable without opening the methodology doc.
- **`LICENSE`** (MIT) — formalizes the "released for community use" intent from the README.
- **`CONTRIBUTING.md`** + GitHub issue and PR templates — entry points for collective evolution.
- **`.gitignore`** — covers macOS / Obsidian / editor artifacts.

### Changed
- `author:` field in `PDK - 03 Functional Spec.md` no longer hardcoded to "Nicholas" — now blank for community users to fill in.
- Workflow Overview changelog table now points readers to this file as source of truth.

### Fixed
- Setup step 4 in `README-StartHere.md` now resolves to a real file (the new `Project Docs.base` template).

---

## [1.0.0] — 2026-03-20

### Added
- Initial release of the PDK.
- Five-stage workflow: Explore → Define → Specify → Architect → Build (Handoff).
- Five Templater templates: Project Index, 01 Explore, 02 Decisions Log, 03 Functional Spec, 04 Architect.
- Methodology docs: `README-StartHere.md`, `Workflow Overview.md`.

---

[2.3.1]: ./
[2.3.0]: ./
[2.2.0]: ./
[2.0.0]: ./
[1.3.0]: ./
[1.2.0]: ./
[1.1.0]: ./
[1.0.0]: ./
