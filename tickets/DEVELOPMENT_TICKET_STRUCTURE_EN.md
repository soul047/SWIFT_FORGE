# SWIFT FORGE — Development Ticket Structure

- Status: Proposed workflow and planning catalogue.
- Applies to: Architecture Baseline v1.0 and proposed v2.0/v3.0 roadmap.
- The planning keys below are not GitHub issue numbers. This document does not create or assign issues.

## 1. Purpose

Turn the roadmap into reviewable, testable work while keeping scientific assumptions, engineering tasks, and evidence separate. Every ticket states what changes, why, exclusions, and completion evidence.

## 2. Hierarchy and identifiers

Types:
- Epic: coherent outcome spanning multiple tickets.
- Task: bounded implementation or documentation activity.
- Bug: reproducible deviation from an accepted requirement.
- Spike: time-boxed research ending in a recommendation or ADR proposal.
- Validation: test, comparison, or evidence-gathering activity.
- ADR: architectural decision record linked from the ticket.

Suggested project key: FORGE-AREA-NNN.

| Area code | Scope |
|---|---|
| GOV | Governance, documentation, ADR |
| ENV | Build and runtime environment |
| IC | Initial conditions and HDF5 |
| IMP | Impact scenario and collision execution |
| ANA | Diagnostics and debris analysis |
| DUST | Debris-to-dust representation and dust evolution |
| PLAN | Planetesimal formation |
| VAL | Validation and regression |
| INT | Integration and orchestration |

These are human-readable project keys. GitHub issue numbers remain platform identifiers.

## 3. Required ticket fields

1. Title and concrete outcome.
2. Phase: v1 baseline maintenance, v2 proposal, or v3 proposal.
3. Type: task, bug, spike, or validation.
4. Objective and context.
5. Links to architecture sections, evidence, and related tickets.
6. Scope and non-goals.
7. Dependencies and required approvals.
8. Scientific assumptions and their approval state.
9. Implementation plan and expected components.
10. Validation plan: structural, numerical, scientific, operational as applicable.
11. Observable acceptance criteria.
12. Artifacts to retain: logs, hashes, reports, plots, snapshots, ADRs.
13. Risks, rollback, status, and owner.

## 4. Lifecycle

Proposed → Ready for Review → Approved → In Progress → In Review → Validating → Done.

Use Blocked when a dependency or approval prevents progress. Use Rejected / Not Planned when intentionally not pursued.

Rules:
- A proposed ticket is not authorization to execute.
- Physical assumptions require a scientific review record before approval.
- Data-format or cross-stage interface changes require an ADR or explicit contract revision.
- Done requires acceptance criteria and evidence to be attached or linked.
- A passing build does not close a simulation or scientific-validation ticket.

## 5. Suggested labels

- Type: type:task, type:bug, type:spike, type:validation
- Phase: phase:v1, phase:v2, phase:v3
- Area: area:gov, area:env, area:ic, area:impact, area:analysis, area:dust, area:planetesimal, area:validation, area:integration
- State: status:proposed, status:blocked, status:needs-adr
- Risk: risk:data-loss, risk:scientific-assumption, risk:interface-change

Labels do not replace acceptance criteria.

## 6. Initial planning catalogue

These are candidate work packages, not created GitHub issues.

| Planning key | Phase | Candidate outcome | Main gate |
|---|---|---|---|
| FORGE-GOV-001 | v1 | Maintain baseline, bilingual docs, ADR index | Baseline accepted |
| FORGE-ENV-001 | v1/v2 | Record reproducible Impact/Settling build environment | Recheck current trees/build evidence |
| FORGE-IC-001 | v2 | Define versioned initial-condition/HDF5 contract | Required fields and units reviewed |
| FORGE-IC-002 | v2 | Harden dry-run and write-guard validation | Contract approved |
| FORGE-IMP-001 | v2 | Approve target/impactor scenario and geometry | Scientific parameter review |
| FORGE-IMP-002 | v2 | Define controlled SWIFT impact-run manifest | Scenario and execution policy approved |
| FORGE-ANA-001 | v2 | Define snapshot diagnostics and debris classification | Output contract and scientific definitions |
| FORGE-VAL-001 | v2/v3 | Establish stage and end-to-end validation cases | Reference cases and tolerances reviewed |
| FORGE-DUST-001 | v3 | Select debris-to-dust representation | Debris model reviewed |
| FORGE-DUST-002 | v3 | Define dust evolution model/interface | Solver/coupling decision |
| FORGE-PLAN-001 | v3 | Define planetesimal formation criteria/outputs | Dust model and scientific approval |
| FORGE-INT-001 | v3 | Integrate stages with provenance/restartable boundaries | Stable stage contracts |

Review work packages and gates before creating issues.

## 7. Acceptance-criteria patterns

**Build/environment**
- Exact repository, commit, build configuration, and environment recorded.
- Required commands and exit statuses captured.
- Logs and binary metadata retained.
- Outstanding checks remain explicitly open.

**Initial-condition/data**
- Required datasets, types, shapes, units, and header values checked.
- Particle/material IDs satisfy the approved contract.
- Read-only validation does not change input hashes.
- Dry-run writes no output.
- Write mode is explicit and targets only an approved new path.
- Machine-readable report records PASS/FAIL/WARN and input/output identity.

**Simulation**
- Scenario parameters have an explicit approval reference.
- Manifest captures code, configuration, inputs, units, and output path.
- Logs and snapshots retained.
- Run reproducible from manifest.
- Engineering success and scientific acceptance reported separately.

**Physics/analysis**
- Model and assumptions documented and reviewed.
- State variables and lineage defined.
- Conservation/consistency diagnostics specified.
- Tests compare against reviewed reference cases.
- Numerical tolerances approved rather than guessed.

## 8. ADR policy

Create an ADR for decisions affecting physics or interpretation; HDF5 schema, units, IDs, or lineage; SWIFT/component interfaces; solver, coupling cadence, or numerical method; reproducibility, restart, or retention policy.

An ADR includes title, status, context, decision drivers, options, decision, consequences, validation plan, and ticket links.

## 9. Safety and repository policy

- SWIFT_FORGE owns project architecture and ticket documentation.
- SWIFT_0 remains the existing SWIFT source/research repository.
- Do not commit generated simulation outputs, large HDF5 files, private data, credentials, or local build products by default.
- Preserve existing run directories and source inputs.
- Require explicit approval before destructive operations or production simulation writes.
- Keep English and Korean ticket policies semantically aligned.

**End of ticket structure.**
