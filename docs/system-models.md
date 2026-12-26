# IKAI System Models

**Status:** FOUNDATIONAL RESEARCH / VERSION 0.1  
**Purpose:** Define shared models for describing system boundaries, interfaces, behaviour, evidence and authority.

## 1. Why models

A model is a selective representation made for a purpose. It is not the system itself. Every model should state its purpose, scope, assumptions, omissions, units, version and validation method.

IKAI should use the simplest model that supports the decision being made. Avoid creating a universal meta-model before real integration needs justify one.

## 2. Core system models

### 2.1 Context and boundary model
Identifies the system of interest, external actors, environment, dependencies and exclusions.

Minimum elements:
- purpose and intended context;
- system boundary and external interfaces;
- people and organisations with authority;
- physical environment and operating conditions;
- assumptions, constraints and non-goals.

### 2.2 Functional and data-flow model
Shows what functions occur and how material, energy, signals and information move.

Record:
- sources and sinks;
- transformations and processing stages;
- data formats, units and rates;
- ownership and lifetime;
- network or physical transfer boundaries;
- failure and back-pressure behaviour.

Keep the information/data plane distinct from the control plane. The data plane carries samples, frames, geometry and output. The control plane handles configuration, permissions, state, commands, policies and lifecycle.

### 2.3 Interface and contract model
An interface defines an externally visible contract, not the internal implementation.

Specify:
- operation and responsibility;
- input/output schema and version;
- units, coordinate frame and time base;
- preconditions and postconditions;
- lifecycle and resource ownership;
- timing, ordering and concurrency guarantees;
- errors, timeouts, cancellation and recovery;
- permissions, privacy and security;
- conformance tests.

### 2.4 Spatial model
Every spatial quantity belongs to a named coordinate frame with defined origin, axes, handedness, units and calibration provenance.

For reflective and projected systems, distinguish at minimum:
- world / room frame;
- physical object frame;
- mirror surface frame;
- camera frame;
- projector frame;
- virtual-image or reflected-scene frame;
- display or projection-surface frame;
- participant viewing region / eye-box frame.

Transforms must state direction (for example, camera-to-world), convention, units, uncertainty and validity conditions. Do not compose transforms with incompatible conventions.

### 2.5 Temporal model
Every timestamp should identify its clock domain and semantics.

Distinguish:
- capture time;
- processing start and completion;
- presentation / display time;
- wall-clock time;
- monotonic time;
- device-local clock;
- synchronisation offset and drift.

Measure latency as a distribution, not only a mean. Report percentiles, dropped samples, jitter, clock drift and measurement uncertainty where relevant. Do not compare timestamps from different clocks without an established mapping.

### 2.6 State and lifecycle model
A state model defines valid states, transitions, guards, effects and failure paths.

For the Compute Mirror, a conceptual state model includes:
- CLASSIC: passive optical function; digital subsystems physically isolated.
- DIGITAL: explicitly enabled local digital operation.
- LIGHT OUT: controlled optical projection/output.
- FAULT / DEGRADED: one or more digital capabilities unavailable.
- MAINTENANCE: safe configuration for inspection or service.

The exact transition rules and hardware interlocks require engineering validation. A software label alone does not prove physical isolation.

### 2.7 Resource and power model
Track power domains, energy sources, peak and steady-state loads, thermal limits, storage, memory, bandwidth and compute capacity.

Distinguish software suspension from physical power isolation. Define safe startup, shutdown, brownout, over-temperature and loss-of-power behaviour.

### 2.8 Trust, privacy and authority model
Map who can observe, configure, command, access, retain, export and delete each class of data.

Include:
- participant and operator roles;
- component permissions and least authority;
- data classification and minimisation;
- local processing and external transfer;
- consent, stop and withdrawal paths;
- retention, export and verified deletion;
- audit and incident handling.

No model should assign biometric identity or judgement authority to a sensor or algorithm.

### 2.9 Evidence and traceability model
Link each claim to:
- originating need or research question;
- requirement and design decision;
- implementation and exact version;
- experiment, method and instruments;
- raw observations and analysis;
- uncertainty, limitations and reviewer;
- decision and permitted public claim.

A requirement without a verification method is incomplete. A claim without supporting evidence must remain qualified.

## 3. Composition and decomposition

Decompose a system by responsibility and change boundary, not merely by hardware count or software package.

A component boundary is useful when it:
- has one coherent responsibility;
- has a stable, testable contract;
- can be replaced without rewriting unrelated components;
- has explicit resource and authority limits;
- can fail without silently corrupting unrelated functions.

Do not split components so finely that coordination cost exceeds the value of isolation. Do not merge components merely to simplify a diagram.

## 4. Reference decomposition: IKAI Compute Mirror

Conceptual only:

1. Physical optical subsystem — passive mirror and optical path.
2. Sensing subsystem — optional camera/sensor acquisition.
3. Media transport — formats, buffers, timestamps and delivery.
4. Geometry and calibration — coordinate frames and transforms.
5. Compute and processing — bounded local transformations.
6. Rendering and output — projector/display pipeline.
7. Mode and safety control — explicit authority, interlocks and lifecycle.
8. Data and provenance — configuration, calibration, evidence and retention.
9. Human interaction — visible controls, status and participant decisions.

The passive optical path is not subordinate to the digital architecture. Digital failure must not remove ordinary mirror operation.

## 5. Model review checklist

- [ ] Purpose, boundary, context and non-goals are stated.
- [ ] Actors, ownership and decision authority are explicit.
- [ ] Physical and digital paths are distinguished.
- [ ] Units, formats, coordinate frames and clock domains are named.
- [ ] Data/control planes are distinguished where useful.
- [ ] Lifecycle, faults, degraded modes and recovery are represented.
- [ ] Resource and power assumptions are recorded.
- [ ] Privacy, permissions and retention are addressed.
- [ ] Assumptions, uncertainty and omitted behaviour are visible.
- [ ] Claims map to tests or other evidence.

## 6. Relationship to implementation

These models do not mandate a programming language, framework, database, message bus or hardware platform. Candidate technologies must be assessed against the model contracts and IKAI's technology policy. Reuse established standards before creating project-specific interfaces.
