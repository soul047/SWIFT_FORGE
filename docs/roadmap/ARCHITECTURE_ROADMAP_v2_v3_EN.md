# SWIFT FORGE — Architecture Roadmap v2.0–v3.0

- Status: Proposal for planning; not approved architecture.
- Reference: Architecture Baseline v1.0, 2026-12-02.
- Scientific destination: Collision → Debris → Dust → Planetesimals.

This roadmap does not authorize execution, settle scientific assumptions, or claim proposed components already exist.

## 1. Principles

1. Preserve the SWIFT foundation and existing evidence.
2. Make each stage independently testable and reproducible.
3. Define data contracts before coupling stages.
4. Obtain scientific approval for physical assumptions and numerical thresholds.
5. Separate engineering readiness from scientific validity.
6. Record interface- or physics-constraining decisions as ADRs.
7. Do not implicitly move or modify SWIFT_0 source trees.

## 2. v2.0 proposal — Reproducible Impact Workflow

Objective: a repeatable, auditable workflow from approved target/impactor models to validated simulation outputs and first-stage debris diagnostics.

Proposed flow:

**Scenario definition → Initial-condition preparation → Input validation → SWIFT impact execution → Snapshot/provenance capture → Debris diagnostics**

The actual collision simulation is a future v2 work item; it was not part of the T1 handover.

### Workstreams

**A. Environment and build reproducibility**
- Record source commit, build flags, compiler, MPI/OpenMP configuration, and linked-library versions.
- Complete the outstanding Settling general make query check if that build remains supported.
- Document build verification for Impact and Settling and preserve the distinction between their working trees.
- Exit evidence: reproducible build records and reviewed environment manifest.

**B. Initial-condition contract**
- Specify required HDF5 datasets, shapes, types, header fields, units, and coordinate conventions.
- Define particle-ID uniqueness/remapping and material-ID validation.
- Capture input hashes and machine-readable audit reports.
- Separate dry-run validation from explicit output writing.
- Exit evidence: versioned contract, test fixtures, passing structural checks, traceable report.

**C. Physical scenario approval**
- Define target/impactor masses, structure, composition, separation, relative velocity, impact parameter, and impact angle.
- Record source and rationale for every parameter.
- Mark provisional assumptions and require explicit approval before production execution.
- Review scientific acceptance criteria and conservation tolerances.
- Exit evidence: approved scenario specification and linked ADR or experiment record.

**D. Controlled SWIFT execution**
- Define a run manifest and unique run-directory convention.
- Capture input hashes, code revision, configuration, logs, and snapshots.
- Specify restart/failure behavior and prevent accidental overwrite of preserved runs.
- Exit evidence: reproducible impact run with provenance.

**E. First-stage debris diagnostics**
- Define snapshot selection and time metadata.
- Produce appropriate mass, energy, momentum, angular-momentum, and material diagnostics.
- Propose a debris-identification method and document assumptions.
- Distinguish remnant, bound debris, and unbound ejecta only after scientific definitions are approved.
- Exit evidence: documented diagnostics and reviewed debris-classification method, without claiming a dust model.

### v2.0 release gate

Do not declare v2.0 complete until the supported build path is reproducible; the initial-condition contract is versioned and tested; the physical scenario is approved; a controlled impact run is reproducible from its manifest; provenance and diagnostics are complete; and debris-analysis assumptions and validation are documented. Compile or dry-run success alone is insufficient.

## 3. v3.0 proposal — Debris-to-Dust-to-Planetesimal Evolution

Objective: extend the validated impact workflow into a physically defensible pipeline connecting post-impact debris to dust and ultimately planetesimals.

Proposed flow:

**Impact outcome → Debris population → Dust representation → Dust evolution → Planetesimal formation**

### Workstreams

**A. Debris population model**
- Define state variables and provenance for each debris component.
- Establish criteria for remnant, bound debris, and escaping material.
- Quantify mass and relevant conserved quantities across transformations.
- Define representation of unresolved/sub-resolution material.

**B. Debris-to-dust representation**
- Review candidate fragmentation and size-distribution models.
- Define retained material, mass, size, velocity, and spatial information.
- Define uncertainty and resolution limits.
- Preserve traceability to the originating simulation and debris population.
- No fragmentation law or size distribution is selected by this roadmap.

**C. Dust evolution**
- Evaluate required processes such as orbital transport, collisions, sticking, fragmentation, and loss.
- Decide between extending the existing engine, a separate solver, or a coupled tool.
- Define time stepping, coupling cadence, stability requirements, and conservation checks.
- These remain design questions.

**D. Planetesimal formation**
- Define the physical mechanism(s) to represent.
- Specify formation criteria and state passed from the dust stage.
- Define tracking and validation of mass/number distributions.
- Compare against reviewed analytical, published, or reference cases.

**E. Orchestration and provenance**
- Define stable stage-to-stage data contracts.
- Record software versions, parameters, relevant random seeds, units, and transformation history.
- Support restartable, inspectable stage boundaries.
- Provide end-to-end diagnostics without hiding stage-specific uncertainty.

### v3.0 release gate

Require reviewed physical models; stable versioned stage contracts; verified mass accounting and relevant consistency checks; stage-level reference tests and end-to-end regression cases; documented numerical limits and uncertainty; and reproducible orchestration from impact input to planetesimal output. A visually plausible result alone is not scientific validation.

## 4. Dependency order

1. Maintain the v1.0 baseline.
2. Reconfirm build/environment state before new runs.
3. Approve initial-condition schema and scenario parameters.
4. Implement and validate controlled impact execution.
5. Establish debris diagnostics/classification.
6. Select and validate debris-to-dust model.
7. Select and validate dust-evolution physics.
8. Select and validate planetesimal-formation criteria.
9. Integrate stages under versioned contracts and end-to-end tests.

## 5. Cross-cutting requirements

Reproducibility; data integrity; explicit units and conversions; identity and lineage across particles/debris/dust/planetesimals; structural, numerical, and scientific validation; retained logs and failure states; ADR review for physical assumptions and breaking interface changes; bilingual documentation maintained together.

## 6. Unresolved choices

The production impact scenario and final parameters; fragmentation law and size distribution; debris thresholds; dust dynamics/solver; dust collision, sticking, and fragmentation prescriptions; planetesimal mechanism/threshold; SWIFT coupling architecture; numerical tolerances, reference datasets, and performance targets remain undecided. Each choice requires scientific rationale, tests, and an ADR.

## 7. Approval

v2.0 and v3.0 remain proposals until reviewed and explicitly approved. A roadmap revision does not authorize a simulation or data write. Break workstreams into tickets with measurable acceptance criteria. Tickets changing scientific assumptions must link to an ADR or explicit experiment approval. Architecture document versions are independent of software release versions.

**End of proposed roadmap.**
