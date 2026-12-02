# SWIFT FORGE

**Architecture baseline:** v1.0  
**Baseline date:** 2026-12-02 (KST)  
**Status:** v1.0 records the current baseline. v2.0 and v3.0 are proposals.

SWIFT FORGE is the project framework for developing a reproducible planetary-formation research workflow on the existing SWIFT scientific-simulation foundation.

Long-term scientific objective:

**Collision → Debris → Dust → Planetesimals**

This is the target direction, not a claim that every stage is already implemented or validated.

## Start here

- [Architecture Baseline v1.0 — English](docs/architecture/ARCHITECTURE_BASELINE_v1.0_EN.md)
- [아키텍처 기준선 v1.0 — 한국어](docs/architecture/ARCHITECTURE_BASELINE_v1.0_KO.md)
- [Architecture Roadmap v2.0–v3.0 — English](docs/roadmap/ARCHITECTURE_ROADMAP_v2_v3_EN.md)
- [아키텍처 로드맵 v2.0–v3.0 — 한국어](docs/roadmap/ARCHITECTURE_ROADMAP_v2_v3_KO.md)
- [Development Ticket Structure — English](tickets/DEVELOPMENT_TICKET_STRUCTURE_EN.md)
- [개발 티켓 구조 — 한국어](tickets/DEVELOPMENT_TICKET_STRUCTURE_KO.md)

## Repository responsibilities

| Repository | Responsibility |
|---|---|
| soul047/SWIFT_FORGE | Project architecture, roadmap, decisions, ticket policy, and project-level documentation |
| soul047/SWIFT_0 | Existing SWIFT source/research repository and project evidence |

SWIFT_FORGE does not replace or silently rewrite SWIFT_0. Source migration, repository consolidation, and changes to existing working trees require separate explicit decisions.

## Baseline snapshot

The v1.0 documents preserve the observed state as of 2026-12-02:

- Impact build: actual compile and link succeeded; the general make query check was verified.
- Settling build: fixed-entropy build and executable confirmed; a subsequent make reported “nothing to do”. The general make query check remains an open T1 item.
- Planetary material identifiers observed in source: 400 = forsterite; 402 = Fe85Si15.
- Latest T4 combined-initial-condition audit was a dry run: 38 PASS, 0 FAIL, 3 WARN. Geometry values remained unapproved assumptions and no output HDF5 was written.
- Actual collision simulation and Settling calculation were outside the T1 handover execution scope.

These are dated handover facts, not a substitute for rerunning checks before a new execution.

## Governance

Confirmed behavior, proposed design, and unresolved questions must be labelled separately. New scientific assumptions, data-contract changes, destructive operations, and changes to SWIFT_0 working trees require explicit review. Record material architectural decisions as ADRs and link them from relevant tickets.

English and Korean documents should remain semantically aligned and be updated together.
