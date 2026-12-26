# IKAI Foundations — Learning Path

**Status:** CURRICULUM PROPOSAL  
**Audience:** Researchers, engineers and collaborators entering IKAI systems work.  
**Purpose:** Connect foundational knowledge to practical research without requiring mastery of every discipline before experimentation.

## 1. Learning approach

Use a spiral rather than a rigid prerequisite ladder:
1. Learn the concept and vocabulary.
2. Apply it to a simple physical or computational example.
3. Measure or model the result.
4. Record uncertainty and limitations.
5. Revisit the concept when a real project needs greater depth.

The aim is engineering literacy and sound judgement, not an encyclopaedic checklist.

## 2. Core learning domains

| Domain | Essential basics | IKAI application |
|---|---|---|
| Mathematics | Algebra, functions, trigonometry, vectors, matrices, probability, statistics | Optics, calibration, uncertainty, performance |
| Physics | Mechanics, waves, geometric optics, electromagnetism, thermodynamics | Mirrors, illumination, sensors, power and heat |
| Electronics | Voltage, current, resistance, digital logic, sensors, power conversion | Device interfaces, safe power, measurement |
| Signals and systems | Sampling, bandwidth, noise, filtering, latency, feedback | Camera capture, media transport and synchronisation |
| Computer science | Algorithms, data structures, complexity, numerical methods | Processing, geometry and data representation |
| Computer architecture | CPU/GPU, memory, buses, interrupts, DMA, storage | Local compute and buffer transport |
| Operating systems | Processes, scheduling, drivers, permissions, filesystems, device lifecycle | GNU/Linux integration and reproducibility |
| Graphics and imaging | Pixels, colour, projection, rasterisation, optics | Display, projector and image pipeline |
| Systems engineering | Requirements, boundaries, interfaces, reliability, verification, validation | Architecture and experiment gates |
| Human-centred practice | Observation, task analysis, ergonomics, accessibility, consent | NAKEBUSEN-grounded requirements and participant authority |
| Research methods | Hypotheses, experimental design, controls, sampling, uncertainty, reproducibility | Evidence quality and honest claims |

## 3. Suggested sequence

### Stage A — Systems literacy
- System, component, boundary, environment and stakeholder.
- Input, output, transformation, feedback and state.
- Requirements, constraints, assumptions and non-goals.
- Difference between a model and the real system.

**Practical exercise:** draw a context diagram for a conventional mirror and list what remains functional without electricity.

### Stage B — Measurement and physical foundations
- Units and dimensional analysis.
- Measurement error, repeatability, calibration and uncertainty.
- Geometric optics, reflection, transmission and scattering.
- Electrical power, isolation and thermal limits.

**Practical exercise:** specify a measurement plan for comparing two mirror samples without making claims beyond the instrument's capability.

### Stage C — Signals, computation and operating systems
- Sampling, aliasing, frame rates and timestamps.
- Buffers, memory ownership and data formats.
- Processes, drivers, device discovery and permissions.
- CPU/GPU data paths and performance measurement.

**Practical exercise:** inspect a camera's reported formats and frame rates on a GNU/Linux system; record exact hardware, kernel and driver versions. Do not assume a device is supported until tested.

### Stage D — Geometry, time and media systems
- Coordinate frames, homogeneous transforms and calibration.
- Clock domains, latency, jitter and synchronisation.
- Media pipelines and failure recovery.
- Projection geometry and viewing constraints.

**Practical exercise:** use synthetic points with known transforms to test coordinate conversion before collecting real camera data.

### Stage E — Architecture, safety and evidence
- Interface contracts and lifecycle models.
- Fault trees, interlocks and degraded operation.
- Threat modelling, data minimisation and authority.
- Verification, validation and traceability.

**Practical exercise:** write acceptance criteria for passive CLASSIC operation and define how physical isolation will be verified.

## 4. Study method and source quality

Prefer:
1. Primary standards and specifications.
2. Official operating-system and tool documentation.
3. Peer-reviewed research with methods and limitations.
4. Textbooks for foundational theory.
5. Reproducible implementations and issue histories.
6. Vendor material only for vendor-specific claims, clearly labelled.

For every source, record title, author or issuing body, version/date, URL or identifier, access date, relevant claim and limitations. Distinguish a standard's normative requirements from an implementation's actual support.

## 5. Learning evidence

A learning record should include:
- concept and source;
- worked example or derivation;
- practical exercise;
- assumptions and units;
- measured or calculated result;
- uncertainty and limitations;
- review questions and unresolved gaps.

Completion of a learning exercise is not evidence that a product capability is validated.

## 6. Tailoring by programme

- **Compute Mirror:** optics, imaging, calibration, projection, timing, power and physical isolation.
- **Reflective Spatial Interface:** geometry, coordinate frames, interaction, accessibility and spatial standards.
- **Local systems:** Linux device architecture, media, graphics, reproducible environments and lifecycle management.
- **Knowledge and governance:** epistemology, provenance, consent, data governance and research methods.

## 7. First recommended study set

Start with dimensional analysis, geometric optics, vectors and coordinate frames, sampling and timestamps, Linux device interfaces, requirements engineering, and measurement uncertainty. These provide a shared base for the current mirror and systems research without committing IKAI to a particular implementation.
