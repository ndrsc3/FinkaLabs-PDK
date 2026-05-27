# Contributing to the Finka Labs PDK

The PDK is a living methodology. It's expected to evolve as more people use it — and the goal is to keep that evolution coherent rather than fragmenting into per-fork dialects.

---

## How to propose a change

**For methodology questions or "should we…" discussions** — open a [GitHub Discussion](../../discussions) first. The methodology is opinionated by design; surface the *why* before changing the *what*.

**For concrete fixes (typos, broken references, template bugs)** — open a PR directly. Use the appropriate issue template if you'd prefer to flag the problem without proposing the fix.

**For methodology additions (new stages, new templates, new sections)** — open an Issue with the *Stage gap* template first to align on whether the addition belongs in the kit before writing the PR.

---

## Versioning

The PDK follows [Semantic Versioning](https://semver.org/):

| Change type | Version bump | Example |
|-------------|--------------|---------|
| Fixes only (typos, broken references) | **PATCH** | 1.2.0 → 1.2.1 |
| New stages, new templates, new methodology sections | **MINOR** | 1.2.0 → 1.3.0 |
| Renamed/removed stages, required-field changes, anything that breaks existing projects | **MAJOR** | 1.x → 2.0.0 |

Every PR that lands in `main` updates `CHANGELOG.md`. The maintainer cuts releases by tagging `vX.Y.Z` and writing release notes on GitHub.

---

## What goes in a PR

- **Description** of the change and the problem it solves
- **`CHANGELOG.md` entry** in the `[Unreleased]` section, categorized as Added / Changed / Fixed / Removed
- **Version-bump call** in the PR description (PATCH / MINOR / MAJOR) — maintainer makes the final call
- **Migration notes** if MAJOR — what existing project docs need to do to adopt the change
- **Updates to `pdk_version:`** in any modified template

---

## Style

- **Templater syntax** — keep templates compatible with the current stable Templater plugin. Avoid plugin-specific magic that wouldn't work on a fresh Obsidian install.
- **Markdown** — follow the existing voice. Templates are designed to be read by humans AND used as context packets for AI collaborators. Brevity helps both.
- **No new dependencies** without discussion. The PDK should remain a pure-markdown-plus-Templater kit.

---

## Code of conduct

Be kind. Assume good intent. The methodology is more important than any individual opinion about it — including the original author's.
