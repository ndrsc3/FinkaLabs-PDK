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
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project + " - 01 Explore");
-%>
---
title: "<% project %> — Explore"
type: project-doc
project_type: <% projectType %>
pdk_version: "2.2.0"
stage: explore
status: in-progress
project: "<% project %>"
date: <% date %>
updated: <% date %>
tags:
  - pdk/explore
  - <% projectTag %>
aliases:
  - "<% project %> Explore"
---

# <% project %> — Explore
*Stage 1 · Explore Session · <% date %> · Type: `<% projectType %>`*

> [!abstract] How to Use
> This is a guide for a free-form conversation with Claude — not a form to fill out. Start talking. Use the prompts below to make sure you've covered the important territory. Claude's job in this session is to ask follow-up questions and draw out what's in your head — ==not to organize it prematurely==. It may push back on assumptions and bring in outside references, labeled as its own suggestions; you decide what stays.
>
> Come in with whatever you have — a name and rough concept, or something more amorphous. Either is fine.
>
> Explore is a **mode, not a single sitting**. It often spans several sessions with sit-time between. Use this doc plus the index's Current Focus to keep continuity across them.

---

## Session Prompt

> [!example] Use this to start the session
> I want to explore an idea for a new project, **<% project %>**. Read [[<% project %>]] for context. I'll describe what I'm thinking, and I'd like you to help me flush it out — ask questions, poke at the edges, and help me figure out what this thing really is. I'm not looking for a spec yet, just exploration.<%* if (hasHardware) { %> This is a hardware project — probe the physical constraints too: power, enclosure, environment, thermal, safety.<%* } else if (isOperational) { %> This is an operational project — probe roles, scheduling, dependencies between people, and what happens when someone doesn't do their part.<%* } %> Source material lives in `<% project %>/_resources/` — read what's relevant directly. Here's what I'm thinking: [start talking]

> [!example]- Dialogue session prompt *(optional — voice or free-form chat)*
> Let's run **Explore** for **<% project %>** as a dialogue, using the PDK Dialogue Packet. Work the moves — **Draw out** first, then **Challenge** (are we asking the right question? what am I assuming?) and **Widen** (prior art, references, real examples — search the web) — and name the move you're making. One question at a time. Don't organize it yet. When I say we're done: give me the full transcript and a populated `<% project %> - 01 Explore` doc, both silently as files, then ask me the three retro questions. Here's what I'm thinking: [start talking]

> [!note]- Working Notes
> *Inline TODOs, rabbit holes, and parked thoughts. Keeps the main doc clean while captures live with the project.*
> -

---

## Territory to Cover

Work through these areas in conversation. They don't need to happen in order — let the conversation flow and check off what's been touched.

### The Core Idea
- [ ] What is this thing? What does it do?
- [ ] Why does it need to exist? What problem does it solve, or what does it make better?
- [ ] What's the version of this that would make you genuinely happy to use every day?

### The People
- [ ] Who uses it? (be specific — name real people or roles if possible)
- [ ] Who else interacts with it, even indirectly?
- [ ] Are there different types of users with different needs?

### The Workflow
- [ ] Walk through a real scenario: someone opens this thing on a typical day. What do they do? What happens?
- [ ] What's the most common action a user takes?
- [ ] What does "done" look like after a successful interaction?

### The Edges
- [ ] What are the weird cases? What would break this if it went wrong?
- [ ] What are you explicitly *not* building? What's out of scope?
- [ ] What would you be fine with this never doing?

### The Constraints
- [ ] Any hard technical constraints already known? (hosting, integrations, existing systems)
- [ ] Any non-negotiables about how it works or feels?
<%* if (hasHardware) { %>

### The Physical *(hardware / mixed)*
- [ ] Where does this live? Indoor, outdoor, portable, installed? What's the environment (weather, dust, water, temperature range)?
- [ ] How is it powered? Mains, battery, PoE? Any runtime requirement?
- [ ] What's the rough size / enclosure story? Anything it has to fit inside or mount to?
- [ ] Who touches it, and can they hurt themselves? (mains, heat, moving parts, optical output)
- [ ] One-off, small run, or something that has to be reproducible by someone else?
- [ ] Any part you already know you want to use — or already have in a drawer?
<%* } %>
<%* if (isOperational) { %>

### The Logistics *(operational)*
- [ ] Who owns each deliverable? Who has to say yes?
- [ ] What's the hard date, and what's actually driving it?
- [ ] What depends on someone else finishing first?
- [ ] What happens if a key person drops out?
- [ ] What's the budget shape, and who controls it?
<%* } %>

---

## Discovery Research

> [!info]- When to do this (click to expand)
> Only do this after the core concept is flushed out. Ask yourself: ==Would knowing what already exists change what I decide to build?== If yes, do it now. If it would only change *how* you build it, skip to Architect.

> [!example] Prompt for Claude
> Now that we've flushed out the concept, I want to look at what already exists in this space. Can you help me research similar <%* if (hasHardware) { %>projects, reference designs, and off-the-shelf products<%* } else { %>tools, open source projects, or prior art<%* } %>? I'm looking for inspiration, feature gaps, and things I might want to draw from.

*Capture notes here on what was found and what it means for this project.*

### Competitive Landscape

> [!info]- When to populate
> Optional. Use when discovery research surfaces enough comparable tools to warrant a structured comparison. If populated here, the Architect doc's Selection Research can reference back rather than duplicating.

| Tool | What It Does | Strengths | Gaps | Relevance |
|------|--------------|-----------|------|-----------|
| | | | | |

---

## Raw Output

*Key excerpts from the conversation, rough notes, or anything worth preserving from this session. Doesn't need to be clean.*

---

## Reference Material

*Index of what's in `<% project %>/_resources/` — one line each, so a future session knows what context exists without opening the folder. External links go in a `links.md` in there.*

| File / Link | What it is | Why it matters here |
|---|---|---|
| | | |

---

## Exit Check

> [!todo] Before moving to Define, answer these two questions:

**1. In two sentences: what is this thing and why does it exist?**

*→*

**2. What are the top 3–5 things that are still unclear or undecided?**

- [ ]
- [ ]
- [ ]

> [!tip] These open items become the starting point for the Decisions Log in Stage 2.

### Project Type Confirmation

*This project was created as `<% projectType %>`. Explore is where that gets confirmed or corrected — the type drives every downstream template.*

**Claude's suggested type:** → *(ask Claude at the end of the session: software / hardware / mixed / operational, and why)*

**Confirmed type:** →

> [!warning] If the confirmed type differs from `<% projectType %>`
> Log the change in [[<% project %> - 02 Decisions Log]], update `project_type` in [[<% project %>]], **then** instantiate Stage 2. Instantiating stage docs against a stale type renders the wrong sections.

---

*Stage 1 complete → [[<% project %> - 02 Decisions Log]]*
