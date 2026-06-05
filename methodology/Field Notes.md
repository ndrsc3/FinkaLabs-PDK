---
title: PDK Field Notes
applies_to: PDK v1.3.0
updated: 2026-06-05
tags:
  - pdk
  - methodology
  - field-notes
aliases:
  - PDK Field Notes
  - Field Notes
---

# PDK Field Notes
*Observations from active use of the Project Development Kit*

## Purpose

A place to capture observations from running real projects through PDK — patterns that worked, gaps that surfaced, adjustments that helped — **without bumping the methodology version**. The canonical methodology lives in [[Workflow Overview]]; this is the field journal that feeds it.

Field Notes is methodology-scoped (cross-project pattern recognition), not project-scoped. For inline TODOs *within* a project doc, use the **Working Notes** callout in each template instead.

## Promotion rule

| State | Where it lives | What to do |
|---|---|---|
| **First instance** | Field Notes entry | Log it here. Mark "First instance — watch for recurrence." |
| **Recurring (2+ instances)** | Field Notes entry, status updated | Add a "Recurring" entry referencing the prior instance(s). |
| **Stabilized pattern** | [[Workflow Overview]] | Promote into the canonical methodology with a version bump + changelog entry. Update the Field Notes entry status to "Promoted to v[X]." |

Why three stages: avoids premature version bumps from single observations, while still capturing the raw signal so patterns can be recognized later.

## Entry format

```markdown
## YYMMDD · [Topic]
*Project: [project name] · Stage: [stage]*

**Observation.** What happened.

**What worked / didn't.** The mechanic itself, concretely.

**Implication for PDK.** What this suggests for future runs.

**Status.** First instance · Recurring (see [date]) · Promoted to v[X]
```

Keep entries short. The Workflow Overview holds the polished version; Field Notes can be raw.

---

## Entries

*Add new entries below this line, most recent first. Group by year if the file gets long.*

—

---

## Recurring patterns

*Promote here when an observation appears 2+ times across different projects. Then evaluate for promotion into [[Workflow Overview]] with a version bump.*

—

---

## Related

- [[README-StartHere]] — PDK overview + setup steps
- [[Workflow Overview]] — canonical methodology + version history
- [CHANGELOG](../CHANGELOG.md) — what's already been promoted into the methodology
