<%*
const project = await tp.system.prompt("Project name");
const projectTag = project.toLowerCase().replace(/[^a-z0-9]+/g, '-').replace(/^-|-$/g, '');
const date = tp.date.now("YYYY-MM-DD");
await tp.file.rename(project + " - 01 Explore");
-%>
---
title: "<% project %> — Explore"
type: project-doc
pdk_version: "1.2.0"
stage: explore
status: in-progress
project: "<% project %>"
date: <% date %>
tags:
  - pdk/explore
  - <% projectTag %>
aliases:
  - "<% project %> Explore"
---

# <% project %> — Explore
*Stage 1 · Explore Session · <% date %>*

> [!abstract] How to Use
> This is a guide for a free-form conversation with Claude — not a form to fill out. Start talking. Use the prompts below to make sure you've covered the important territory. Claude's job in this session is to ask follow-up questions and draw out what's in your head — ==not to organize or evaluate==.
>
> Come in with whatever you have — a name and rough concept, or something more amorphous. Either is fine.

---

## Session Prompt

> [!example] Paste this to start the session
> I want to explore an idea for a new project. I'll describe what I'm thinking, and I'd like you to help me flush it out — ask questions, poke at the edges, and help me figure out what this thing really is. I'm not looking for a spec yet, just exploration. Here's what I'm thinking: [start talking]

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

---

## Discovery Research

> [!info]- When to do this (click to expand)
> Only do this after the core concept is flushed out. Ask yourself: ==Would knowing what already exists change what I decide to build?== If yes, do it now. If it would only change *how* you build it, skip to Architect.

> [!example] Prompt for Claude
> Now that we've flushed out the concept, I want to look at what already exists in this space. Can you help me research similar tools, open source projects, or prior art? I'm looking for inspiration, feature gaps, and things I might want to draw from.

*Capture notes here on what was found and what it means for this project.*

### Competitive Landscape

> [!info]- When to populate
> Optional. Use when discovery research surfaces enough comparable tools to warrant a structured comparison. If populated here, the Architect doc's Selection Research can reference back rather than duplicating.

| Tool | What It Does | Strengths | Gaps | Relevance |
|------|--------------|-----------|------|-----------|
| | | | | |

---

## Raw Output

*Paste key excerpts from the conversation, rough notes, or anything worth preserving from this session. Doesn't need to be clean.*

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

---

*Stage 1 complete → [[<% project %> - 02 Decisions Log]]*
