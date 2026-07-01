# Lemonade Community Maintainers Meeting Notes

**Date:** 7/1/2026

---

## Release Highlights
- Non-Apple device support landed (Ken, Mario, Florian); big platform expansion
- New website with embedded SDK docs published; improves discoverability and adoption

## Merge Process (Rebase Merges)
- Squash-only workflow breaks release-branch tagging; enabling rebase merges alongside squash as a fix
- Default stays squash; rebase reserved for clean, logically-split commits
- **Action:** Enable rebase merges as a trial next cycle (Mario has admin); maintainers check squash-vs-rebase before merging, don't blindly click

## Versioning System
- Proposal to move from semver to date-based versioning (e.g. 2026.07.01) to avoid confusion and breaking-change flak
- Trade-off: loses marketing pop and semver signal, but less mental load given weekly releases
- **Action:** Mario to post a Discord poll (date-based vs semver), asking voters to justify their choice

## PR Backlog
- Open PRs up to 90–100; limited reviewer bandwidth, plus duplicate issues/PRs, missing issue-links, and stale PRs (oldest ~4 months)
- Direction: automate cross-linking, auto-close on merge, flag large/new-contributor PRs, auto-tag maintainers, "stand down" tag for intentionally-open PRs; direct complex feature PRs to Discord
- **Action:** Krishna to expand the issue-labeling framework to handle these cases; issue-linking becomes part of review criteria

## Backend Refactor & Policy
- Merged ~7000-line refactor cutting backend touch points from ~30 to ~5; enables adding ~10 more backends quickly
- Inclusion criteria now needed: value, usability, reachability, maintainability
- **Action:** Apply value/reach/maintainability basis for backend inclusion; formalize later

## Beta Backends / Channels
- Consensus on one source tree with a beta toggle (disabled by default, own folder) instead of forks, which tend to die
- New backends land as beta, get bumped to stable later
- **Action:** Jeremy to open a PR integrating MLX behind a beta toggle; coordinate with Florian's existing MLX PR

## Cross-Vendor / Edge Expansion
- Kyle wiring stable CDNA on Hot Aisle so Lemonade scales Strix Halo → CDNA and runs large models (GLM 5.2)
- Exploring Lemonade as a LiteRT stand-in and an Android backend for edge/telecom developers
- **Action:** Kyle to hand CDNA/Hot Aisle wiring to agents (targeting Thursday); chat offline with Krishna on VLLM + CDNA

## CLI / TUI (Launch, Run, Pull)
- Building terminal UI for launch/run/pull; wants design feedback; heavy config should go through a dedicated `onboard` flow, not launch
- Mesh integration into the TUI requested as first-class
- **Action:** Open draft PRs for run and pull; gather feedback; coordinate with networking on mesh onboarding

## GUI 3 (Merge Readiness)
- Strong baseline but scope creep risk (database, user accounts, auto-optimization)
- Strategy: define core launch feature set, disable/hide immature features rather than delay, land MVP sooner; defer database until mesh lands (local JSON for now)
- User accounts debated as arguably Open Web UI's lane; not freezing existing UI yet
- **Action:** Race GUI 3 to merge readiness; Florian to hide auto-optimization work until it functions; circle back on landing the MVP
