# Architecture

Living architecture reference for `monjaro-driver-screen` (`generic`).
Update this document in the same commit whenever module boundaries, runtime components, data flows, or top-level directories change.

## System overview

Driver-screen companion app for the Geely Monjaro (KX11): shows the next turn, arrival time and song around the car's own readings while DiPlay shows the CarPlay map.

This repository holds one Android app for the driver screen of the Geely Monjaro (KX11).

## Module and package boundaries

Define each logical module's public entry points and private internals explicitly as code is added:

- **Public surface:** exported interfaces, handlers, commands, or API types that other modules may depend on.
- **Private internals:** domain models, persistence adapters, and helpers that stay encapsulated inside the module.
- **Feature invariants:** each module with real code owns a `docs/features/<module>.md` file opening with `## Invariants`.

## Runtime topology

- **App:** no app code exists yet.
- **External dependencies:** document databases, caches, message brokers, and third-party APIs here as they are introduced.

## Request and data flow

```text
Client / Caller
  |
  +--> Ingress / Entrypoint (validation, auth, correlation)
         |
         +--> Application / Domain Module (business rules)
                |
                +--> Persistence / External Adapters
```

## Source tree

| Path | Purpose |
| --- | --- |
| `CLAUDE.md` | Concise agent guide, non-negotiables, and definition of done |
| `docs/` | Living reference documentation and `docs/features/` |
| `docs/dev/` | Point-in-time specs, plans, test-run reports, and ADRs |
| `.githooks/` | Local git hooks (`post-checkout`, `pre-commit`, `pre-merge-commit`, `pre-push`) |
| `.github/` | Issue forms (`ISSUE_TEMPLATE/`) and CI/CD workflows (`workflows/`) |
| `scripts/` | Repository guardrails, flow checks, comment scanner, and labels |
