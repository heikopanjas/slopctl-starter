# Recent Updates & Decisions

This file is the append-only log of project decisions and notable changes, maintained by coding agents following the `recent-updates` skill. Everything below the marker line is user-owned history: slopctl never overwrites it during init or merge.

<!-- {changelog} -->

### 2026-12-05 (format v5, repository retired)

- the starter catalog moved to `starter/` in the slopctl repository; slopctl 25.3.0 and later
  download it from slopctl.me, with the slopctl repository on GitHub as fallback
- README and AGENTS.md mark this repository as retired and point to the new home
- removed `.github/workflows/release.yml`, so no more `catalog-*` releases are published; the
  existing releases stay
- rationale: one place to maintain the catalog, released together with slopctl
- `templates/` and `defaults/` stay unchanged on `develop` and `main`: slopctl up to 25.1.x
  downloads them from `develop` by default
- no format version bump: no catalog change

### 2026-11-30 (format v5, codex skills and slopctl 25 notes)

- codex agent defaults: dropped `prompt_dir` and moved `skill_dir` to `.agents/skills`, the only
  project skill directory Codex reads; Codex has no prompts directory
- recent-updates skill: the safety notes now say that `init` and `update` create `UPDATES.md`
  when it is missing but never overwrite it, and that `update --file UPDATES.md` is refused
- templates.yml header: agent skills override a shared skill of the same name, and language
  skills are placed where the installed agents read them
- rationale: the codex entry did not match how Codex works, and the skill and header still
  described behavior from before slopctl 25.0.0
- verified with slopctl 25.0.0: all three `--verify` checks pass; codex alone and together
  with claude and vibe installs cleanly; updating a workspace installed with the old codex
  entry moves `init-session` from `.codex/skills` to `.agents/skills`
- no format version bump: content-only change

### 2026-11-18 (format v5, pi project settings)

- added templates/pi/settings.json, installed to .pi/settings.json for the pi agent
- sets the pi settings json schema and adds grep, find, and ls to the default tools
- rationale: gives pi workspaces editor validation and a broader read-only tool set; additive tool entries keep the user's own tool selection intact, and no personal settings are shipped
- no format version bump: content-only change

### 2026-11-18 (format v5, fill in agents.md placeholders)

- filled in mission, technology stack, code review, development guidelines, security, testing, and documentation sections with repo-specific content
- code review is solo self-review on develop, verified with slopctl before fast-forwarding main
- versioning limited to the templates.yml format version, bumped only on format changes
- rationale: agents.md was still the unfilled starter template; every push to main publishes a release and the repo has no project version, so the generic auto-bump rule did not apply

### 2025-10-05 (v0.1.0, initial setup)

- initial AGENTS.md setup
- established core coding standards and conventions
- defined repository structure and governance principles
