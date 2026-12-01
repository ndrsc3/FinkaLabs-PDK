# Finka Labs — Project Development Kit (PDK)

A lightweight method for taking a project from rough idea to buildable plan, designed for **people building with AI**.

The PDK is a set of Obsidian notes and Templater templates. It walks a project through five stages, and every stage doc doubles as a context packet you hand to Claude (or any AI collaborator) at the start of a session. You never re-explain the project from scratch, and the AI works from decisions you've already made.

**Current version:** 2.3.0 · [CHANGELOG](./CHANGELOG.md) · [Latest release](../../releases/latest)

---

## The five stages

| Stage | The AI acts as | You end with | Done when |
|---|---|---|---|
| **1 Explore** | Thinking partner | Raw notes | You can say what this is and why it exists in two sentences |
| **2 Define** | Interrogator | Decisions Log | No open question blocks writing the spec |
| **3 Specify** | Synthesizer | Functional Spec | A builder could start without asking product questions |
| **4 Architect** | Researcher | Technical design | A build session could start without major architecture decisions |
| **5 Build** | Generator | Handoff package | The first 3–5 build steps are concrete enough to start |

The **Decisions Log** runs through every stage. To the AI it's a constraint document: these things are decided, don't reopen them. The project index's **Key Constraints** distills it into the most important page in the kit.

Obsidian is the **planning layer** (Explore → Architect). The build happens elsewhere: in a code repo, on the bench, or on the calendar. Stage 5 is the handoff between the two.

---

## Project types

Each project picks one type when it's created. The stage templates then show only the sections that apply.

| Type | For | What it adds |
|---|---|---|
| `software` | Apps, tools, services | Tech stack, data model, trust boundary, file structure, a `CLAUDE.md` handoff for the repo |
| `hardware` | PCBs, sensors, physical builds | BOM and Wiring docs, sourcing checks, power budget, mechanical and safety sections, measured build phases |
| `mixed` | Code and hardware together | Both of the above |
| `operational` | Events, courses, logistics, people | Work breakdown, schedule, delegation, deliverable owners, a Gantt chart |

`software` is the most tested path. `hardware`, `mixed` and `operational` are newer, so expect to adapt them, and tell us what you change.

**Sub-projects** *(new in 2.3.0, a trial)*: a large project can split into smaller projects inside its folder. Each keeps its own type and stage docs, and inherits the parent's constraints and decisions.

---

## Quick start

**You need:** [Obsidian](https://obsidian.md/) with the [Templater](https://github.com/SilentVoid13/Templater) plugin. [Bases](https://help.obsidian.md/Plugins/Bases) (a core plugin) is optional; it adds a per-project document table.

1. Copy `templates/` into your vault's Templater template folder.
2. Read `methodology/README-StartHere.md` for setup and the new-project walkthrough.
3. Create a note and run **`PDK - Project Index`** on it. It asks for a name, a parent project (or none), a type and a tag, then creates the project's folder and moves itself there.
4. As you reach each stage, create a note inside the project folder and run that stage's template. It finds the project from the folder, then names and files itself.

Without Templater, the setup code at the top of each template shows as plain text. Delete it and fill in the placeholders by hand.

For the full method, with what each stage produces and how the AI fits in, read `methodology/Workflow Overview.md`. To run Explore or Define as a spoken conversation, upload `methodology/Dialogue Packet.md` to a voice AI.

---

## What's in the kit

```
methodology/
  README-StartHere.md     setup and first project
  Workflow Overview.md    the full method
  Dialogue Packet.md      run Explore/Define as a voice dialogue
  Field Notes.md          format for logging what works and what doesn't
templates/
  PDK - Project Index     the project's home page; sets its type
  PDK - 01 Explore … 05 Build
  PDK - BOM, PDK - Wiring hardware and mixed projects only
  Project Docs.base       document table (copy by hand)
```

---

## Staying up to date

Every doc records the `pdk_version` it was created from, so you can always see which docs came from older templates. To pull updates without re-copying, vendor the kit with `git subtree`:

```bash
git subtree add  --prefix=pdk https://github.com/ndrsc3/FinkaLabs-PDK main --squash   # once
git subtree pull --prefix=pdk https://github.com/ndrsc3/FinkaLabs-PDK main --squash   # each release
```

---

## Contributing

The PDK grows from real use. See [CONTRIBUTING.md](./CONTRIBUTING.md) for versioning and the PR checklist.

- **Questions and ideas** → [Discussions](../../discussions)
- **A template bug** → an Issue, using the *Template bug* template
- **A missing piece of the method** → an Issue using the *Stage gap* template, then a PR

Open proposals: [team projects](../../issues/1) · [an HTML edition that runs without Obsidian](../../issues/2).

---

## Credits

Initially developed by ndrsc3 for Finka Labs as an internal methodology, then released to the community. The operational project type and the sub-project pattern started in [Gaetano Evangelista's fork](https://github.com/PlayWeird/pdk).

[MIT](./LICENSE). Use it, fork it, adapt it.

*PDK v2.3.0*
