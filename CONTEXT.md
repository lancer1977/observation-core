# Observation Core: durable context

Last updated: 2026-12-08. Keep this file current so the discussion does not
restart from zero. Each session appends to "Decisions" and "Open" rather than
rewriting history.

## What this covers

`lancer1977/observation-core` (solution `ObservationCore.slnx`) holds `src/Observation.Core` (the package), `tests/`, `benchmarks/` (kept out of the solution) and `docs/` (contracts, guardrails, consumer guide, versioning, fusion, cache, compatibility fixtures, mutation testing, benchmarks). The default branch is `dev`; `main` is the release branch and only a human merges into it (`AGENTS.md`). Source notes: `README.md`, `AGENTS.md`, `docs/`.

## Repos

| Repo | Where | Role |
| --- | --- | --- |
| observation-core | `~/code/observation-core` (GitHub `lancer1977/observation-core`) | This repo |
| agentic-game-harness | `lancer1977/agentic-game-harness` | First consumer: fusion (#345) and cache (#346) run on this package (`docs/migration-agh.md`) |
| SmartTVRelay | `lancer1977/SmartTVRelay` (`~/projects/smarttv` hub) | Proposed consumer, tracked in SmartTVRelay#1 (`docs/adopt-smarttvrelay.md`) |

No `~/projects` hub carries this repo. `~/projects/agh/workspace.yaml` lists it under `excluded:` (a dependency of the family, not an AGH repo), and the `smarttv` hub README names it as a related repo outside the hub.

## Decisions

- 2026-09-30: NuGet publishing to the internal BaGet feed was added (PR #31, issue #30). The tag `v0.1.0-preview.2` exists.
- 2026-09-24: architecture guardrails, an API-compatibility check, BenchmarkDotNet baselines and a Stryker mutation baseline landed (PRs #25 to #28); mutation testing is on demand, not a CI gate (`docs/mutation-testing.md`).
- 2026-11-08: `dev` became the integration branch and repository default; agents may merge their own green PRs into `dev`, and only a human merges into `main` (`AGENTS.md`).

## Open

- There are no open issues, milestones or pull requests, so there is no recorded next slice.
- SmartTVRelay adoption is proposed and lives in another repository.
- No `CODEOWNERS` file and no `.mfd/project.yaml` exist; the owner in `GOAL.md` is the GitHub owner login.
