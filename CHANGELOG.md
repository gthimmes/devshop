# Changelog

All notable changes to the `sdlc` skill will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.0] — 2026-05-13

Initial release.

### Added
- **Router skill** `/sdlc` — auto-detects which engineering role(s) a request belongs to, loads the right reference material, and produces role-appropriate output. Supports multi-hat orchestration (up to 3 hats per turn).
- **Eight per-persona shortcut skills:**
  - `/sdlc-pm` — Product Discovery & Management
  - `/sdlc-design` — Product Design / UX
  - `/sdlc-arch` — Software Architect / Tech Lead
  - `/sdlc-eng` — Software Engineer
  - `/sdlc-review` — Code Reviewer
  - `/sdlc-qa` — QA Automation Engineer
  - `/sdlc-explore` — Exploratory Tester
  - `/sdlc-sec` — Security Assessor
- **Eight reference files** with stance, mental model, default artifact templates, "things a junior would miss" checklist, anti-patterns, and hand-off pointers for each role.
- **Standard artifacts** across the lifecycle:
  - PRD, opportunity brief, prioritization (PM)
  - Flow doc, interaction critique, state inventory (Design)
  - ADR, system design doc, API contract (Architect)
  - Bug fix / refactor / implementation PR templates (Engineer)
  - Code review report with 4-tier severity (Reviewer)
  - Test strategy, regression catalog, pyramid placement (QA)
  - Charter, session report, bug report (Explorer)
  - STRIDE threat model, security finding (Security)
- **Cross-cutting principles** the router enforces regardless of which hat is on: spec before code, surface-area awareness, standard artifacts, name the role, hand-off awareness, honest tradeoffs.
- **Marketplace integration** — installable via `gthimmes/claude-marketplace` as the `sdlc` plugin.

### Documentation
- README.md with quick-start, hat overview, and validation prompts
- SPEC.md with design rationale, architecture, dispatch table, and tradeoffs accepted
- ROADMAP.md with horizon-grouped planned improvements
- LICENSE (MIT)

[Unreleased]: https://github.com/gthimmes/devshop/compare/v0.1.0...HEAD
[0.1.0]: https://github.com/gthimmes/devshop/releases/tag/v0.1.0
