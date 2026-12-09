---
goal: "Shared, domain-neutral evidence layer (Observation.Core NuGet package): observations, confidence, provenance, disagreement, fusion and bounded cache reuse."
status: active
owner: lancer1977
updated: "2026-12-08"
scope: repo
---

# Goal

Observation Core is the shared, domain-neutral evidence library that consumers build on. It represents observations, confidence, provenance, disagreement, fusion and bounded reuse, and it is published as the `Observation.Core` package. Observation produces knowledge; consumers decide actions ([README.md](README.md), [AGENTS.md](AGENTS.md)).

## Now

- No open issue, milestone or pull request exists on 2026-12-08. The latest merged work is maintenance: a test SDK and xunit refresh (PR #42), Serena project config (PR #41) and the dev-first branching policy.
- The AgenticGameHarness migration to this package is recorded as completed ([docs/migration-agh.md](docs/migration-agh.md)). SmartTVRelay adoption is proposed and tracked outside this repo ([docs/adopt-smarttvrelay.md](docs/adopt-smarttvrelay.md)).

## Done when

- No completion bar is written in the repo's documents; unknown. The package is `0.x` preview software and the latest tag is `v0.1.0-preview.2` ([docs/versioning.md](docs/versioning.md)).

## Not now

- Game, TV or media concepts; OCR, VLM, OpenCV, FFmpeg, HDHomeRun, emulator or device dependencies; action authorization, stream switching or consumer policy; hidden network or service calls ([AGENTS.md](AGENTS.md), [docs/guardrails.md](docs/guardrails.md)).

## References

- [README.md](README.md), [docs/contracts.md](docs/contracts.md), [docs/consumers.md](docs/consumers.md), [docs/versioning.md](docs/versioning.md)
- Hub: none. The `~/projects/agh` hub lists this repo under `excluded:` as a dependency, not an AGH repo.
