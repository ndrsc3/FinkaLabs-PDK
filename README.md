# Finka Labs — Project Development Kit (PDK)

A lightweight, opinionated methodology for taking a project from rough idea to buildable spec — designed for **operators building with AI**.

The PDK lives as a set of Obsidian notes + Templater templates. It gives you a five-stage workflow (Explore → Define → Specify → Architect → Build) where every stage doubles as a context packet you can hand to Claude (or any AI collaborator) at the start of a session.

**Current version:** 2.3.0 — see [CHANGELOG.md](./CHANGELOG.md)

---

## Why this exists

AI collaborators have no memory between sessions. The PDK turns project documentation into a **persistent context layer** — so you never re-explain the project from scratch, and the AI always works from current, curated constraints.

It also enforces a clean handoff: the Obsidian vault is the **planning layer** (Explore → Architect). The code repository is the **build layer**. The boundary between them is a defined moment, not a blur.

---

## What's in this kit

```
FinkaLabs-PDK/
├── README.md                          ← you are here
├── CHANGELOG.md                       ← version history
├── CONTRIBUTING.md                    ← how to propose changes
├── LICENSE                            ← MIT
├── methodology/
│   ├── README-StartHere.md            ← entry point for users
│   ├── Workflow Overview.md           ← full methodology, stage detail, philosophy
│   ├── Dialogue Packet.md             ← upload to a voice AI to run Explore/Define as a dialogue
│   └── Field Notes.md                 ← living journal of observations from real PDK use
└── templates/
    ├── PDK - Project Index.md         ← per-project context packet (sets project_type)
    ├── PDK - 01 Explore.md            ← Stage 1: get it out of your head
    ├── PDK - 02 Decisions Log.md      ← Stage 2: resolve every open question
    ├── PDK - 03 Functional Spec.md    ← Stage 3: what the product does
    ├── PDK - 04 Architect.md          ← Stage 4: how it gets built
    ├── PDK - 05 Build.md              ← Stage 5: generate the handoff, then exit
    ├── PDK - BOM.md                   ← hardware / mixed: parts, sourcing, ordering
    ├── PDK - Wiring.md                ← hardware / mixed: block diagram + signal table
    └── Project Docs.base              ← Bases view template (manual copy)
```

**Project types.** As of v2.0.0 each project declares a `project_type` — `software`, `hardware`, `mixed`, or `operational` — and the stage templates render only the sections that apply. The BOM and Wiring templates appear only for hardware and mixed projects.

---

## Installation

The PDK is designed to live alongside an Obsidian vault.

### Prerequisites

- [Obsidian](https://obsidian.md/)
- [Templater](https://github.com/SilentVoid13/Templater) community plugin
- (Optional) [Bases](https://help.obsidian.md/Plugins/Bases) — core plugin, enables the per-project document registry

### Setup

1. Read the methodology docs in-place from this repo, or copy the `methodology/` folder into your vault under whatever name you prefer.
2. Copy the contents of `templates/` into your vault's Templater template folder (wherever you've configured it).
3. Open `methodology/README-StartHere.md` — that's the entry point for using the methodology.

The templates use Templater's `<%* ... %>` syntax: the Project Index prompts for the project and creates its folder, and each stage template finds its project from the folder and moves and renames itself. Without Templater the setup code shows as plain text; delete it and fill in the placeholders by hand.

---

## Staying up to date

If you want to track upstream PDK updates cleanly (rather than re-copying folders each release), use `git subtree`:

```bash
# First-time setup, from the root of your vault repo:
git subtree add --prefix=pdk https://github.com/ndrsc3/FinkaLabs-PDK main --squash

# Later, to pull in upstream changes:
git subtree pull --prefix=pdk https://github.com/ndrsc3/FinkaLabs-PDK main --squash
```

This vendors the kit under `pdk/` in your vault and gives you a clean upgrade path. Customize templates locally if you want — your changes survive subtree pulls (with normal merge resolution on conflicts).

### Knowing which version your projects are on

Every instantiated project doc carries a `pdk_version:` field in its frontmatter, stamped at creation. Grep across your vault to find docs created from older template versions and decide whether to migrate them.

---

## How to use it

1. Read **`README-StartHere.md`** for the install + new-project workflow.
2. Read **`Workflow Overview.md`** for the full methodology — the five stages, what each one produces, when you're done, and how AI fits into each.
3. Run the `PDK - Project Index` template on a new note (it creates the project's folder), then run each stage template as you enter that stage.

---

## Philosophy

> Documentation here serves two purposes simultaneously: capturing product thinking *and* providing context to an AI collaborator who has no memory between sessions.

The **Decisions Log** is the connective tissue across all stages. It starts being populated during Explore, gets completed during Define, informs the Spec, and travels with the project into Build. In an AI workflow it doubles as a **constraint document** — telling the AI *"these things are already decided — don't re-litigate them."*

The **Key Constraints** section of the project index note is a curated distillation of that log — the highest-leverage artifact in the entire workflow.

---

## Stages at a glance

| Stage         | Mode                 | Output                   | Done when                                                                 |
| ------------- | -------------------- | ------------------------ | ------------------------------------------------------------------------- |
| **Explore**   | Thinking partner     | Raw notes                | You can answer "what is this and why does it exist" in two sentences      |
| **Define**    | Interrogator         | Decisions Log            | No open questions remain that would block writing the spec                |
| **Specify**   | Synthesizer          | Functional Specification | A developer could start working from this without asking product questions |
| **Architect** | Researcher/evaluator | Technical Design         | A build session could start without making major architectural decisions  |
| **Build**     | Generator            | Type-specific handoff    | The artifacts exist and the first 3–5 steps are concrete enough to start  |

---

## Contributing

The PDK is meant to evolve. See [CONTRIBUTING.md](./CONTRIBUTING.md) for how to propose changes, the versioning rules, and the PR checklist.

Quick map:
- **Methodology questions** → open a [Discussion](../../discussions)
- **Bugs in a template** → file an Issue with the *Template bug* template
- **Methodology additions** → file an Issue with the *Stage gap* template first, then PR

---

## License

[MIT](./LICENSE). Use it, fork it, adapt it.

---

## Credits

Developed by Finka Labs as an internal methodology, then released to the community.

*PDK v2.3.0*
