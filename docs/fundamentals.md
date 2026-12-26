# IKAI Systems Fundamentals

**Status:** FOUNDATIONAL RESEARCH / VERSION 0.1  
**Scope:** Technology-independent principles for IKAI research and engineering.  
**Governing proposition:** IKAI = NAKEBUSEN + WARENA.

## 1. Purpose

This document defines the questions and principles that should be understood before selecting components, frameworks or implementation architectures. It is not a textbook, a complete theory of systems, or an assertion that IKAI has implemented the systems described here.

IKAI integrates human practice and technical capability. Its foundations must therefore include physical, informational, computational, social and epistemic dimensions. A technically possible capability is not automatically a justified requirement.

## 2. Working vocabulary

- **Fundamentals:** governing principles, constraints and phenomena that remain relevant across implementations.
- **Basics:** introductory knowledge needed to understand a subject. Basics are a learning level, not an architectural layer.
- **Primitive:** a small, reusable concept or operation from which more complex models can be composed.
- **Foundation:** an agreed model, invariant, interface or method on which multiple implementations can rely.
- **Component:** a bounded implementation of one or more responsibilities.
- **System:** interacting components and people organised to achieve a stated purpose within a defined boundary.
- **Architecture:** the explicit arrangement of responsibilities, interfaces, constraints and decisions.
- **Validation:** evidence that the resulting system meets the intended need in its intended context. Verification against a specification alone is not validation.

## 3. Fundamental domains

### 3.1 Physicality and material systems
Objects have material properties, dimensions, tolerances, interfaces, wear, fragility and environmental limits. Models must not erase the difference between a physical object and its digital representation.

Questions: What exists physically? What can move, deform, reflect, transmit, absorb, heat, fail or be maintained?

### 3.2 Energy and power
Every active process has an energy source, a conversion path, losses and operating limits. Power state is not merely a software variable.

Questions: What supplies energy? What is isolated? What are peak and steady-state loads? What happens on loss or restoration of power?

### 3.3 Signals, waves and measurement
Signals are physical phenomena that can carry information. They are affected by noise, attenuation, bandwidth, interference, sampling and measurement uncertainty.

Questions: What is emitted or received? What is the medium? What does the sensor actually measure? What is the instrument's uncertainty?

### 3.4 Space and geometry
Spatial claims require reference frames, units, transformations, handedness, origin definitions and uncertainty. A coordinate is meaningless without its frame and conventions.

Questions: Relative to which frame? At what scale? With what calibration? Under which conditions is the transform valid?

### 3.5 Time and causality
Systems have clocks, delays, ordering, concurrency and asynchronous events. A timestamp is not automatically a globally comparable time.

Questions: Which clock? What is its resolution and drift? What ordering is guaranteed? What latency and jitter are acceptable?

### 3.6 Information and representation
Information is represented through symbols, encodings, structures and conventions. Representation is not the same as the thing represented. Loss, ambiguity, provenance and context matter.

Questions: What is encoded? What is omitted? Who defines the schema? Can the representation be interpreted without its context?

### 3.7 Computation and transformation
Computation transforms representations under defined rules and resource constraints. It may be deterministic or stochastic, exact or approximate.

Questions: What are inputs and outputs? What assumptions are made? What are complexity, resource and failure bounds? Can results be reproduced?

### 3.8 Control and feedback
Control changes system behaviour through commands, policies and feedback. Observability does not imply authority to act. Control authority must be explicit.

Questions: Who or what may issue commands? What is the safe state? Can actions be stopped, reversed or audited?

### 3.9 Human practice and interaction
People have agency, situated knowledge, varied abilities, preferences and rights. A system changes the environment in which people act; interaction must be evaluated in context.

Questions: Whose task is being supported? Who benefits? Who bears risk? Can a person decline, stop, correct or leave?

### 3.10 Knowledge, evidence and uncertainty
Claims require sources, methods, observations and limits. Evidence can support a bounded claim; it rarely proves a universal claim.

Questions: What is observed versus inferred? What alternative explanations exist? What would falsify the hypothesis? What remains unknown?

## 4. Cross-cutting principles

1. **Purpose before technology.** State the human or research need before proposing an implementation.
2. **Boundary before detail.** Define what is inside and outside the system.
3. **Interfaces before coupling.** Make responsibilities and exchanged information explicit.
4. **Measure before optimise.** Establish a baseline and instrumentation before performance claims.
5. **Uncertainty is data.** Preserve error bounds, confidence limits and unknowns rather than hiding them.
6. **Failure is a normal state.** Specify detection, containment, recovery and degraded operation.
7. **Physical and digital states differ.** Software status cannot stand in for physical isolation or safety.
8. **Local control by default.** Network dependence, remote processing and data retention require explicit justification.
9. **Least authority.** Each component receives only the permissions and control authority needed for its function.
10. **Reuse before reinvention.** Evaluate established standards and implementations before creating new abstractions.
11. **Reproducibility.** Record sources, versions, configuration, instruments, environment and procedure.
12. **Human authority.** A system may inform or assist; it must not silently assume decisions reserved to people.

## 5. A disciplined reasoning sequence

For each proposed capability, answer in this order:

1. What practice or research question motivates it?
2. What is the system boundary and operating context?
3. What physical phenomena and constraints apply?
4. What information is required, and what can be omitted?
5. What transformations and control actions are needed?
6. What are the smallest useful primitives?
7. Which existing standards, components and tools already solve parts of the problem?
8. What interfaces and invariants must hold?
9. How can it fail, degrade, stop and recover?
10. What measurement would support or reject the hypothesis?
11. What data is produced, who controls it, and how is it deleted?
12. What evidence would justify advancing maturity?

## 6. IKAI-specific invariants

- The physical practice must remain meaningful when computation is disabled.
- For the Compute Mirror, CLASSIC operation must preserve ordinary passive reflection with digital power disconnected.
- Sensing is optional, visible, purpose-limited and stoppable.
- No face identification, biometric identity matching, beauty or appearance scoring, diagnosis, emotion inference, hidden profiling or covert surveillance.
- Local-first operation is preferred; external transfer and cloud dependency require explicit need and review.
- Separate observation, measurement, estimate, interpretation and human-authored meaning.
- NAKEBUSEN remains the sole commercial and transaction authority. WARENA contributes engineering capability. IKAI conducts integration research.
- Candidate technology is not an approved dependency merely because it appears in research.

## 7. Maturity and evidence

Use the repository's established status vocabulary: PROPOSED, RESEARCH, PROTOTYPE, LIVE, SUPERSEDED, HISTORICAL, ABANDONED and UNKNOWN. A document describing an architecture or experiment does not establish that it has been implemented or tested.

## 8. Open questions

- Which fundamentals need formal mathematical treatment for each IKAI programme?
- Which terms require a normative glossary and controlled units?
- How should uncertainty propagate across optical, spatial and temporal transformations?
- Which system invariants can be tested automatically, and which require human review?
- How should requirements trace through research questions, interfaces, experiments and release claims?

## References and further study

This document defines an internal conceptual framework rather than claiming a new scientific theory. Programme-specific primary sources and standards belong in the corresponding research dossiers. See [Primitives](primitives.md), [System Models](system-models.md), [Foundations](FOUNDATIONS.md), and the [research evidence and release criteria](research-evidence-and-release-criteria.md).
