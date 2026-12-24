# IKAI — Reflective Spatial Interface (RSI) Architecture

**Date:** 2026-12-14  
**Status:** RESEARCH / CONCEPTUAL INTERFACE SPECIFICATION  
**Authority:** IKAI = NAKEBUSEN + WARENA. NAKEBUSEN grounds human practice, craft, participant relationships and practice requirements; it retains authority over its own services and transactions. WARENA owns technical policy and systems/device/graphics/runtime/packaging/reproducibility engineering. IKAI integrates these domains and owns this research specification, its integration questions and evaluation evidence. GENJE remains independent in movement and creative practice and may collaborate by agreement. FELOH Corpus owns shared canon, cross-domain governance and provenance.  
**Maturity:** Conceptual architecture only. No mirror assembly, sensor pipeline, calibration, tracking accuracy, software prototype or deployment is claimed.

## 1. Governing proposition

**IKAI = NAKEBUSEN + WARENA. The mirror is one possible interface; the physical environment is the canvas.**

IKAI investigates reflective computing as an integration of NAKEBUSEN-grounded human practice and WARENA technical capability, including reflective optics, optional sensing, local computation, spatial representation and human-directed action. A mirror is an initial research embodiment, not the definition or limit of IKAI. Every proposed interface must trace to a human-practice need and a feasible, maintainable technical capability.

IKAI remains a mirror, not a judge. The system must not identify, rank, diagnose, score or covertly monitor a person. The system is not a medical device or an authority over a participant's appearance, identity, emotion, health or ability.

## 2. RSI definition

**Reflective Spatial Interface (RSI)** is a proposed device-independent abstraction for applications that relate physical space, a reflective surface, the reflected scene and virtual content.

RSI is not an existing Khronos, W3C or ISO standard. It is a WARENA/IKAI research proposal. It must not be represented as implemented or as a new proprietary protocol before the interface is reviewed and tested.

Research precedents:
- [Reflected Reality, ACM UbiComp 2024](https://doi.org/10.1145/3631431) — research into interaction with a physical environment and its mirror reflection.
- [Mirror-transcending aerial imaging research, 2026](https://doi.org/10.1002/jsid.70045) — an optical research direction for imagery that appears to extend beyond a mirror plane.
- [IKAI reflective surfaces, water mirrors and portal metaphors (12 December 2026)](IKAI-REFLECTIVE-SURFACES-WATER-MIRRORS-AND-PORTAL-METAPHORS-2026-12-12.md) — existing IKAI comparative research and cultural/epistemic boundaries.

These sources establish research precedents, not a ready-to-build WARENA/IKAI device.

## 3. Device classes — keep optical architectures distinct

| Class | Mechanism | What must be investigated |
|---|---|---|
| Conventional smart mirror | Display behind or integrated with a reflective surface | Viewing angle, luminance, contrast, heat, serviceability and whether the display obscures reflection |
| Optical AR mirror | Optical combination of reflected light and virtual imagery | Optical alignment, eye box, field of view, ghosting, brightness and calibration |
| Reflected Reality | Spatially relates physical and reflected environments | Coordinate registration, tracking, interaction mapping and latency |
| Aerial imaging | Optical elements form an image apparently beyond a surface | Optical element, viewing zone, brightness, safety, alignment and cost |
| Head-mounted XR | Wearable display and tracking system | Separate comparator; not a prerequisite for IKAI |

Do not use “smart mirror”, “AR mirror”, “aerial display” and “reflected reality” interchangeably. Each has different optical and sensing requirements.

## 4. Spatial coordinate model

A reflective device must not collapse all observations into one scene frame.

Required logical frames:
- **W — Physical world:** room and object coordinates.
- **M — Mirror frame:** calibrated plane and orientation.
- **R — Reflected world:** geometrically reflected coordinates.
- **Sᵢ — Sensor frames:** each camera, depth sensor or other instrument.
- **V — Virtual/application frame:** authored digital objects and interactions.
- **D — Display/optical frame:** projector, display or optical output coordinates.

Every transform must state its source frame, destination frame, units, handedness, timestamp and uncertainty.

### 4.1 Planar reflection

For a plane passing through (p_0) with unit normal (n), a point (p) reflects to:

[
p' = p - 2n[n^T(p-p_0)]
]

The linear component is:

[
H = I - 2nn^T
]

and (det(H)=-1). This is an orientation-reversing transformation. It is not a conventional rotation and cannot be represented by a unit quaternion alone.

Implementation implications:
- Track reflection parity explicitly.
- Validate transform direction and handedness.
- Correct mesh triangle winding where required.
- Transform normals and tangents consistently.
- Define how skeleton and joint coordinate frames are reflected.
- Test rays, gestures and object manipulation across the mirror plane.
- Keep optical distortion and calibration correction separate from the ideal geometric reflection.

This mathematical model covers an ideal planar mirror. Curved, segmented, warped or moving reflective surfaces require additional geometry and calibration models.

## 5. RSI service contract

| Service | Minimum contract |
|---|---|
| Calibration | Procedure, target, intrinsics/extrinsics, mirror plane, residual error and recalibration trigger |
| Coordinate transforms | Named frames, units, handedness, transform direction and uncertainty |
| Observation | Sensor identity, timestamp, raw/derived distinction and retention class |
| Tracking | Pose, confidence, timestamp, prediction horizon, tracking-loss and reacquisition state |
| Spatial mapping | Geometry type, resolution, coverage, provenance, update cadence and expiry |
| Anchors | Local/session scope, persistence, drift, invalidation and user reset |
| Scene semantics | Label, source, confidence, correction path and whether human-authored |
| Rendering | Optical/display path, field of view, luminance, occlusion, latency and distortion |
| Interaction | Explicit modality, activation state, permission and accessible alternative |
| Data governance | Purpose, processing location, access, retention, export and deletion |

A service must return an explicit unavailable, stale or uncertain state rather than silently returning a plausible-looking but invalid result.

## 6. Data and state ownership

Separate these record classes:

1. **Sensor observations:** camera/depth or other raw inputs; ephemeral by default.
2. **Estimated state:** tracked pose and mapped geometry with confidence and timestamp.
3. **Interpretation:** semantic labels, scene understanding and inferred relationships.
4. **Authored content:** user-created objects, notes, arrangements and application state.
5. **Participant records:** personal or movement information with explicit purpose and retention.
6. **Cultural records:** community-authorised materials with provenance, attribution, licence and access restrictions.

Do not treat a model's inferred scene label as ground truth. Do not merge a participant's authored movement record with the system's estimated skeleton without provenance.

Persistent spatial maps should be opt-in, inspectable and deletable. Applications should be able to export their authored records in documented formats without requiring a cloud account.

## 7. Privacy and participant authority

The following constraints are inherited from IKAI governance and are mandatory for research planning:

- No face identification or biometric identity matching.
- No appearance, attractiveness, health, emotion or capability scoring.
- No diagnosis or clinical claims.
- No covert capture or undisclosed external transfer.
- No mandatory cloud service or cloud identity.
- No always-on camera assumption.
- Visible sensor state and an accessible stop path.
- Explicit permission for each sensor and data purpose.
- Data minimisation and short retention by default.
- Participant access, export and deletion procedures.
- Separate consent for research participation, recording, analysis, retention and publication.

Before any participant study, record the research question, method, participants/data source, data classes, purpose, processing location, consent/opt-out, retention/deletion, risks, validation and stop procedure. Prefer synthetic scenes and non-personal calibration markers before collecting personal data.

## 8. Local-first and human-controlled operation

IKAI should remain useful when:
- the network is disconnected;
- no cloud account exists;
- no AI model is installed;
- tracking is unavailable;
- the camera is disabled;
- no headset is connected.

The deterministic optical/display path must not depend on AI. AI, if ever evaluated, is optional, local-first, permission-scoped and incapable of silently overriding participant intent.

## 9. Relationship to WARENA and OpenXR

WARENA is responsible for implementation choices: Linux media interfaces, device drivers, graphics, runtime integration, packaging, recovery and test evidence.

OpenXR is a headset application/runtime interface, not the RSI definition. Khronos OpenXR 1.1.65 (16 October 2026) adds ratified spatial entity, object, mesh and permission-related extensions. Spatial containers were ratified in 1.1.63; the 1.1.65 SDK adds a Hello XR sample mode for them. See:
- [OpenXR specification changelog](https://github.com/KhronosGroup/OpenXR-Docs/blob/main/CHANGELOG.Docs.md)
- [OpenXR SDK releases](https://github.com/KhronosGroup/OpenXR-SDK/releases)
- [Khronos runtime extension inventory](https://github.khronos.org/OpenXR-Inventory/runtime_extension_support.html)

These standards are useful for interoperability where implemented. They do not establish Monado support for every extension or make a headset mandatory for IKAI.

WebXR's 4 December 2026 publication is a Candidate Recommendation Draft ([W3C history](https://www.w3.org/standards/history/webxr/)). It remains a browser API and does not supersede IKAI's existing native-first policy.

## 10. Research and validation sequence

### RSI-0 — Geometry and terminology
- Define coordinate-frame names and transform direction.
- Validate ideal planar reflection with synthetic points and known solutions.
- Include handedness and parity tests.
- Keep curved/moving surfaces out of the first mathematical baseline.

### RSI-1 — Synthetic spatial scene
- Use synthetic geometry, synthetic poses and non-personal fiducials.
- Test coordinate conversion, tracking-loss states, stale data and recovery.
- Record transform residuals and uncertainty; do not invent target performance.

### RSI-2 — Optical bench research
- Compare conventional reflective display, optical AR and aerial-imaging approaches.
- Document optical components, eye box/viewing zone, brightness, contrast, distortion, safety, thermal and serviceability constraints.
- No purchase or assembly is implied by this specification.

### RSI-3 — Human interaction study
- Only after an approved protocol and privacy review.
- Participant-directed tasks, opt-in sensing and accessible non-camera alternatives.
- No identity, emotion, beauty or diagnostic inference.

### RSI-4 — Interoperability
- Compare native application interface, OpenXR headset path and asset interchange.
- Keep application-owned state independent of the engine/runtime.
- Record exact device, driver, firmware, runtime, software revision and test results.

## 11. Acceptance evidence

Do not claim a prototype or device capability until the evidence includes:
- exact hardware and optical configuration;
- sensor and display models;
- calibration method and repeatability;
- coordinate-frame tests and known-answer fixtures;
- tracking error, latency and loss/reacquisition measurements;
- frame timing, dropped frames and thermal observations;
- offline operation and failure behaviour;
- data-flow, permission, retention, export and deletion tests;
- source revisions, build instructions and reproducibility record;
- participant consent and publication permissions where relevant.

No performance target is asserted by this document. Proposed numerical thresholds must be justified by task analysis and measured in a defined protocol.

## 12. Open questions

1. Which optical class provides the best balance of reflection quality, viewing freedom, safety, repairability and local manufacturability?
2. How should RSI represent a curved or moving reflective surface?
3. How are uncertainty and calibration drift exposed to applications?
4. Can physical and reflected interaction remain usable when one sensor is occluded?
5. Which spatial data should persist, and which should expire at session end?
6. How can participants inspect and correct scene interpretation?
7. What non-camera interaction paths preserve utility and accessibility?
8. Which parts of the experience can be validated without collecting personal data?

## 13. Source register

- IKAI governance: https://github.com/donfelohke/Ikai/blob/main/GOVERNANCE.md
- IKAI research protocol: https://github.com/donfelohke/Ikai/blob/main/docs/RESEARCH-PROTOCOL.md
- WARENA spatial/XR architecture: https://github.com/donfelohke/WARENA/blob/main/docs/SPATIAL-COMPUTING-XR-AI-ARCHITECTURE-2026-11-20.md
- Reflected Reality: https://doi.org/10.1145/3631431
- Mirror-transcending aerial imaging: https://doi.org/10.1002/jsid.70045
- OpenXR specification changelog: https://github.com/KhronosGroup/OpenXR-Docs/blob/main/CHANGELOG.Docs.md
- Monado: https://monado.freedesktop.org/
- W3C WebXR: https://www.w3.org/TR/webxr/

**Status:** RESEARCH / CONCEPT. This specification does not authorise hardware procurement, participant sensing, software installation or deployment.
