# 0002: One repository per service

**Status:** accepted

## Context

RepoSettle has one Daml package and up to six off-ledger services in three languages (Go, Java, TypeScript). In a real deployment each bank runs its own participant and its own copy of some services, and the services ship on their own schedules.

## Decision

Keep each service in its own repository, named `reposettle-<service>`. This repository holds what they share: the overview, design records and the LocalNet setup. A service's repository is created when its first code lands.

## Consequences

- Each service has its own build, CI and releases, and can be read on its own.
- A change that crosses services needs a pull request in each repository. The ledger contract (Daml package and its version) is the shared interface between them.
- Local development runs everything from the LocalNet setup in this repository.
