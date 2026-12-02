# SWIFT FORGE — Architecture Baseline v1.0

- Status: Baseline
- Date: 2026-12-02 (KST)
- Architecture version: v1.0
- v2.0 and v3.0 are proposals, not approved designs.

## 1. Purpose

SWIFT FORGE is the project framework for developing a reproducible planetary-formation research workflow on the existing SWIFT simulation foundation.

Scientific destination: **Collision → Debris → Dust → Planetesimals**.

This is the intended long-term path, not a claim that every stage is implemented or validated.

## 2. Scope

In scope:
- Preserve and document the existing SWIFT-based simulation foundation.
- Make build, runtime, input, output, and analysis workflows reproducible.
- Define contracts for initial conditions, particle/material identity, units, metadata, and provenance.
- Develop a staged path from impact simulation to debris analysis and later dust and planetesimal modelling.
- Track work through architecture documents, ADRs, and structured tickets.

Out of scope:
- Replacing the SWIFT hydrodynamics engine.
- Claiming complete collision, fragmentation, dust, or planetesimal solvers already exist.
- Treating build success or T1 handover as scientific validation.
- Migrating or rewriting SWIFT_0 as part of this documentation baseline.
- Claiming that an actual collision simulation or Settling calculation was completed in the T1 handover.

## 3. Repository and workspace boundaries

| Repository | Responsibility |
|---|---|
| soul047/SWIFT_FORGE | Project architecture, roadmap, decisions, ticket policy, project documentation |
| soul047/SWIFT_0 | Existing SWIFT source/research repository and project evidence |

No source-code copy, migration, or ownership transfer is implied.

Historical WSL working trees recorded in the T1 evidence:
- Impact: /home/soulm/SWIFT
- Settling: /home/soulm/SWIFT-settling-build

Both were recorded at detached HEAD with commit prefix 5a63f44eb in the 2026-12-01 snapshot. This is historical information; re-check current Git state before modifying or executing either tree.

## 4. Existing technical foundation

The observed SWIFT build/runtime environment includes MPI and OpenMP support, HDF5, GSL, FFTW, NUMA, and the associated C toolchain. This records observed dependencies, not a mandatory implementation choice for every future component.

Current source-level planetary material identifiers:
- 400 — forsterite
- 402 — Fe85Si15

These mappings and ANEOS table availability must be revalidated when material or equation-of-state policy is extended.

## 5. Verified handover snapshot

| Area | Observed result | Interpretation |
|---|---|---|
| Impact build | Actual compile/link succeeded; general make query check verified | Build handover evidence only |
| Settling build | Fixed-entropy build and executable confirmed; actual make reported “nothing to do” | General make query check remains open |
| Settling general make query | Not confirmed under strict T1 criterion | Open handover item |
| Collision simulation | Not executed in T1 handover scope | No completed simulation result |
| Settling calculation | Not executed in T1 handover scope | No completed scientific result |

The Settling T1 item remains open until the general make query check is run and recorded. A successful no-op make does not close that check.

### 5.1 T4 initial-condition dry-run evidence

The latest recorded T4 actual-input dry-run audit:
- 38 PASS, 0 FAIL, 3 WARN.
- Target and impactor final snapshots selected at simulation time t = 10000.
- Combined particle count in the dry-run report: 118,327.
- Proposed ID handling retained target IDs and remapped impactor IDs to obtain globally unique particle IDs.
- Unit metadata and key HDF5 fields were checked.
- Dry-run only: no combined output HDF5 was written.
- Impact geometry values remained assumptions awaiting approval.

This is a data-preparation milestone, not approval of the physical scenario and not evidence of an executed collision.

## 6. Conceptual architecture

These are planning layers, not a claim that all are implemented as independent modules.

1. Scientific engine — existing SWIFT foundation and supported configurations.
2. Scenario/initial conditions — target and impactor models, materials, units, IDs, geometry, HDF5 inputs.
3. Execution — controlled runs with explicit run directories and captured configuration.
4. Data/provenance — input references and hashes, code revision, configuration, units, metadata, output inventory.
5. Analysis — snapshot inspection, conservation diagnostics, morphology/material analysis, later debris classification.
6. Future evolution — proposed debris, dust, and planetesimal transformations and physical models.

Interfaces must be defined before being treated as stable APIs.

## 7. Reproducibility and safety

Every scientific run should record:
- Exact source repository and commit.
- Build configuration and compiler/library environment.
- Input files and cryptographic hashes.
- Scenario parameters and approval status of physical assumptions.
- Units and coordinate conventions.
- Particle and material IDs.
- Run directory, logs, snapshots, and analysis outputs.
- Validation results, warnings, and known limitations.

Initial-condition validation should cover required HDF5 datasets, shapes/types, header counts, units, unique particle IDs, valid material IDs, coordinate constraints, and appropriate mass/centre-of-mass/momentum/internal-state diagnostics. Numerical tolerances must come from reviewed scientific decisions, not guesses.

Prefer read-only inspection and dry runs before writing. Do not overwrite source inputs or preserved runs by default. Use a new explicit run directory. Distinguish build success, execution success, and scientific validation.

## 8. Governance and open decisions

v2.0 and v3.0 remain proposals until reviewed and explicitly approved. Record architectural decisions as ADRs with context, options, decision, consequences, and status. Link implementation tickets to architecture sections and validation evidence. Keep English and Korean documents aligned.

Unresolved topics include impact parameter policy and approval, collision/fragmentation physics, bound/unbound debris definitions, debris-to-dust conversion, dust transport/collision/growth/loss, planetesimal formation criteria, cross-stage schemas and coupling, reference datasets, conservation tolerances, and performance targets.

## 9. Baseline success

Contributors can identify the scientific destination and implementation limits; repository responsibilities; verified build/handover evidence and open items; reproducibility requirements; and how proposals become reviewed tickets and ADRs.

**End of Architecture Baseline v1.0.**
