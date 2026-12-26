# IKAI Compute Mirror — Master Research Dossier

**Date:** 26 December 2026  
**Status:** RESEARCH / WORK IN PROGRESS  
**Governing proposition:** IKAI = NAKEBUSEN + WARENA  
**Central research question:** How can a conventional reflective surface become an optional, programmable optical interface without losing its fundamental ability to function as a passive mirror?

## 1. Doctrine

### Operating principles

| Mode | Description |
|------|-------------|
| **CLASSIC** | Ordinary passive reflection. No electricity, camera, projector, software, firmware, network or cloud required. |
| **± DIGITAL** | Optional optical input, local computation, image processing, calibration, spatial awareness and rendering. |
| **LIGHT OUT** | Controlled optical output at the mirror surface, within the reflected scene, or in surrounding physical space. |

### Non-negotiable design principles

- The passive mirror remains fully functional without power.
- Digital subsystems are independent and replaceable.
- CLASSIC OFF physically disables camera and projector (or equivalent optical output).
- No compulsory cloud, subscription or internet connection.
- No compulsory facial recognition or biometric profiling.
- No concealed rear display as the central optical architecture.
- Optical quality must be measured and validated.
- Existing technologies and libraries should be reused wherever possible.
- Software environments should be reproducible (GNU Guix preferred).
- Privacy, repairability and user control are architectural requirements.

These principles extend, rather than replace, the existing IKAI research boundaries (human authority, physical-first, local-first, no biometric authority, evidence-led maturity honesty).

## 2. Optical architectures

Three distinct engineering research directions are recognised. They are not interchangeable.

| ID | Architecture | Research priority | Difficulty | Key challenge |
|----|--------------|-------------------|------------|---------------|
| A | Mirror-surface output (HOEs, directional diffraction, engineered reflective structures) | High (parallel) | High | Maintain reflection quality while introducing controlled optical output |
| B | Reflected-scene / virtual-image output (projector + DHOE + concave / freeform relay) | High (advanced) | Very high | Optical relay, viewing zone, alignment, eye-box |
| C | Surrounding-space projection (local camera–compute–projector onto walls / surfaces) | First demonstrator | Moderate relative to A/B | Geometric calibration, surface tracking, ambient light |

**Recommended sequence:** Establish the camera–compute–projector platform via Architecture C first. Investigate Architecture A through small optical coupons in parallel. Advance Architecture B as a controlled virtual-image research programme. Success in C does not prove mirror-integrated projection.

## 3. Relationship to existing M1 work

The original M1 Engineering Validation and Optical Bench records remain historical research artefacts. An Architectural Decision Record (IKAI-COMPUTE-MIRROR-ADR-RECONCILIATION-WITH-M1-2026-12-26.md) explains the expansion from a semi-transparent rear-display candidate to the passive-first doctrine. The earlier optical trade-off analysis remains relevant and must not be erased.

## 4. Research questions (initial register)

| ID | Question |
|----|----------|
| CM-R01 | Can passive mirror quality remain independent of digital power? |
| CM-R02 | Can non-overlapping camera–projector FOVs be calibrated through a planar mirror (see Vanherck et al., 2025 / ProcamCalib)? |
| CM-R03 | Which mirror construction best supports optional optical integration? |
| CM-R04 | Can a HOE or engineered coating provide useful digital output while preserving ≥85 % visible reflectance and low haze? |
| CM-R05 | Can a virtual image be formed within the reflected scene with acceptable eye-box and aberration performance? |
| CM-R06 | What is the simplest reliable surrounding-space projection system that operates offline? |
| CM-R07 | Can the complete local software stack rebuild and operate reproducibly under GNU Guix? |
| CM-R08 | Which East African customer segments (salons, hospitality, residential) show demonstrated interest under the passive-first product family? |

## 5. Evidence classification

All statements must carry one of the existing IKAI evidence labels:

- **S** — Source-backed established fact
- **P** — Published research or patent evidence
- **C** — IKAI experimental confirmation
- **U** — Unverified hypothesis or proposed design

Conceptual designs and market figures remain U or P until measured confirmation is recorded.

## 6. Key prior art and references (selected)

- Jackin et al. (2018), Digitally designed holographic optical element for light-field displays (Optics Letters).
- NVIDIA holographic reflective display family (US20170227764A1 / US10151924B2 and related).
- Vanherck, Jorissen, Zoomers & Michiels (2025), Projector-camera calibration with non-overlapping fields of view using a planar mirror (Virtual Reality); open-source ProcamCalib.
- Fraunhofer work on projector-camera tracking and dynamic projection mapping.

Full bibliographic and patent registers will be maintained in dedicated dossier files. Freedom-to-operate assessment is external professional work.

## 7. MK1 demonstrator direction (summary)

Objective: Demonstrate that a conventional optical-quality mirror, local computer vision and independent optical projection can operate together without compromising passive reflection.

- Mirror: conventional optical-quality substrate.
- Camera: USB global-shutter RGB preferred for initial work.
- Compute: Linux-compatible mini-PC under reproducible Guix environment.
- Projector: LED DLP (720p or better) for structured light and mapping.
- Control: physical switches and independent power domains supporting CLASSIC isolation.
- Output: surrounding physical surfaces (Architecture C).
- Software functions: mode switching, local capture, offline processing, geometric calibration, test patterns, no compulsory cloud or biometrics.

Acceptance tests must include passive operation with power disconnected, offline compute, calibrated projection, and physical isolation of camera/projector.

The companion MK1 Specification and Experimental Protocol are included in this research batch. They define a preliminary component envelope and proposed measurement procedure; neither is a validated bill of materials, completed calibration, or experimental result. Geometry, tolerances and uncertainty budgets remain to be established through sourced components and bench measurements.

## 8. Integration with broader IKAI programme

This Compute Mirror programme sits inside the existing Convergence Research Programme (NAKEBUSEN + WARENA), the Reflective Spatial Interface architecture, the privacy model, the OpenXR participant-authority research, and the Reflection± Light-In / Light-Out / Compute investigation. It does not displace those streams.

Commercial transaction authority remains exclusively with NAKEBUSEN. IKAI owns integration research only.

## 9. Immediate documentation and engineering priorities

1. Review and reconcile this master dossier, the M1 ADR and the companion optical, camera/projector, MK1 and experimental-protocol records as one research baseline.
2. Source traceable mirror, camera, projector and compute candidates; document actual availability, interfaces, power and costs before freezing a BOM.
3. Establish passive-mirror baseline metrology (reflectance, flatness, haze, spectral response) before any full-size custom optical construction.
4. Reproduce or adapt ProcamCalib / planar-mirror calibration on a controlled bench; record method, residuals and held-out error.
5. Maintain component, market and patent registers as dated research records with explicit uncertainty notes.

## 10. Maturity statement

No optical assembly, calibrated sensing pipeline, integrated prototype, validated tracking accuracy, participant study or commercial product is claimed. All statements are research questions, hypotheses, published prior art or proposed experimental designs unless explicitly labelled otherwise.

---

**Related records**

- [ADR — Reconciliation with M1](IKAI-COMPUTE-MIRROR-ADR-RECONCILIATION-WITH-M1-2026-12-26.md)
- [M1 Engineering Validation](IKAI-MIRROR-M1-ENGINEERING-VALIDATION-2026-11-18.md)
- [M1 Optical Bench Addendum](IKAI-M1-OPTICAL-AND-DISPLAY-BENCH-ADDENDUM-2026-11-24.md)
- [Reflection±](REFLECTION-PLUS-MINUS-LIGHT-IN-LIGHT-OUT-COMPUTE-RESEARCH-2026-11-21.md)
- [Reflective Spatial Interface Architecture](IKAI-REFLECTIVE-SPATIAL-INTERFACE-ARCHITECTURE-2026-12-14.md)
- [Convergence Research Programme](IKAI-NAKEBUSEN-WARENA-CONVERGENCE-RESEARCH-PROGRAMME-2026-12-24.md)
- [Privacy model](privacy-model.md)
- [Research evidence and release criteria](research-evidence-and-release-criteria.md)

**IKAI · INTEGRATION · REFLECTIVE COMPUTING**  
*A mirror, not a judge.*
