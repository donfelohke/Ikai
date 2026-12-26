# IKAI Compute Mirror — Architectural Decision Record
## Reconciliation of M1 Engineering Validation with Passive-First Compute Mirror Doctrine

**Date:** 26 December 2026  
**Status:** RESEARCH / DECISION RECORD  
**Classification:** Proposed architectural clarification (not a claim of completed implementation)

### Context

The existing M1 Engineering Validation Specification (2026-11-18) and M1 Optical and Display Bench Addendum (2026-11-24) investigate a semi-transparent reflective surface with a rear-mounted display as an initial optical candidate. Those records correctly emphasise measurement uncertainty, the distinction between optical reflection and display performance, and the absence of any completed optical assembly or calibration.

Subsequent research has refined the governing optical doctrine:

- A genuine passive mirror remains the foundation.
- Digital subsystems (camera, compute, projector or other optical output) are optional and independently powerable.
- CLASSIC mode must function fully when digital power is disconnected.
- Three distinct optical-output research architectures are recognised (mirror-surface, reflected-scene / virtual-image, surrounding-space projection).
- A concealed rear display is not treated as the defining or preferred central architecture.

These positions are complementary rather than contradictory. The original M1 work remains valuable as historical research and as a documented optical trade-off study. It must not be silently overwritten or presented as identical to the current Compute Mirror programme.

### Decision

1. Retain the original M1 Engineering Validation and Optical Bench Addendum records unchanged as historical research artefacts.
2. Treat the Compute Mirror programme (this ADR and the linked master research dossier) as the current governing optical-computing investigation direction.
3. Explicitly state that any future M1-derived bench or prototype must be evaluated against the passive-first requirements (independent CLASSIC reflection path, physical isolation of digital subsystems, no compulsory cloud or biometric functions).
4. Record that Architecture C (surrounding-space projection) is the recommended first demonstrator path; Architectures A and B remain parallel or advanced optical research streams.

### Consequences

- Documentation navigation and the research agenda must link both the historical M1 records and the new Compute Mirror records.
- Experimental protocols must preserve the ability to measure passive reflectance, haze, distortion and spectral response independently of any digital subsystem.
- Claims of optical integration or product readiness remain forbidden until experimental confirmation (evidence classification C or higher) is recorded.

### Related records

- [M1 Engineering Validation](IKAI-MIRROR-M1-ENGINEERING-VALIDATION-2026-11-18.md)
- [M1 Optical and Display Bench Addendum](IKAI-M1-OPTICAL-AND-DISPLAY-BENCH-ADDENDUM-2026-11-24.md)
- [Compute Mirror Master Research](IKAI-COMPUTE-MIRROR-MASTER-RESEARCH-2026-12-26.md)
- [Reflection± — Light In, Light Out, Compute](REFLECTION-PLUS-MINUS-LIGHT-IN-LIGHT-OUT-COMPUTE-RESEARCH-2026-11-21.md)
- [NAKEBUSEN + WARENA Convergence Research Programme](IKAI-NAKEBUSEN-WARENA-CONVERGENCE-RESEARCH-PROGRAMME-2026-12-24.md)

**Evidence note:** This ADR records a design and documentation decision. It does not constitute experimental validation of any optical construction.
