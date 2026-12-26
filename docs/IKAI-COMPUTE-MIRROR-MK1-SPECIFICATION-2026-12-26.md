# IKAI Compute Mirror MK1 — Preliminary Bench Specification

**Date:** 26 December 2026  
**Status:** PRELIMINARY SPECIFICATION / RESEARCH  
**Architecture:** C — surrounding-space projection  
**Purpose:** A controlled laboratory demonstrator, not a consumer product specification.

## 1. Demonstrator objective

Demonstrate that a conventional passive mirror, local computer vision and an independent optical projection system can coexist while preserving ordinary mirror function when all digital power is disconnected.

MK1 is a platform and measurement exercise. It does not prove mirror-surface output (A), virtual-image output (B), full-size integration, participant benefit or product-market fit.

## 2. System boundary

### Included
- conventional optical-quality mirror sample;
- camera suitable for repeatable image capture;
- Linux-compatible compute unit;
- projector capable of displaying calibration patterns;
- adjustable mounts and a stable bench;
- independent power controls and physical isolation;
- offline capture, calibration, mapping and rendering software;
- documented test targets and measurement procedure.

### Excluded
- custom full-size HOE mirror;
- concealed rear display as the defining architecture;
- mandatory touchscreen or voice assistant;
- cloud account, cloud processing or telemetry;
- face recognition or biometric profiling;
- laser projection in the first build;
- custom motherboard or bespoke operating system;
- production enclosure or consumer certification.

## 3. Preliminary component requirements

| Subsystem | Preliminary requirement | Evidence needed before purchase |
|---|---|---|
| Mirror | Flat, conventional optical-quality mirror sample; construction documented | Supplier datasheet, dimensions, coating/construction, visual inspection and baseline metrology |
| Camera | USB RGB; global shutter preferred for motion tests; manual exposure/focus control | Exact sensor/module, lens, Linux support, timestamp and frame-drop behaviour |
| Compute | Linux-compatible mini-PC; sufficient USB bandwidth and graphics for chosen pipeline | CPU/GPU, RAM, storage, interfaces, thermal and power data |
| Projector | 720p native or better; stable focus; suitable structured-pattern contrast | Native resolution, measured brightness, throw ratio, technology, illumination source, input and distortion |
| Mounts | Rigid adjustable mounts with repeatable position marks | Stability and repositioning repeatability |
| Power | Separate, labelled supply/control for camera, compute and projector | Wiring diagram and isolation test |
| Test target | Printed or rigid calibration target with known geometry | Dimensional verification and flatness |

Global-shutter USB camera pricing around KES 13,000–20,000 and a total preliminary envelope around KES 39,000–118,000 are unverified planning leads only. They are not quotations, current market prices or procurement approval. Obtain dated supplier quotes and record shipping, taxes, warranty and local availability before purchase.

## 4. Mode model

| Mode | Camera | Compute | Projector | Required behaviour |
|---|---|---|---|---|
| CLASSIC | Off / isolated | Off | Off / isolated | Passive mirror operates normally |
| DIGITAL | On when explicitly enabled | On | Off unless required | Local capture and processing only |
| LIGHT OUT | As explicitly required | On | On | Local projection to a defined nearby surface |

Mode names describe intended behaviour, not implementation proof. The physical control design must prevent software alone from being the only means of disabling optical capture/output.

## 5. Power and isolation requirements

- Passive mirror reflection must not depend on any electrical subsystem.
- Camera and projector must have independently interruptible power.
- CLASSIC must be testable with all digital power physically disconnected.
- Indicate camera and projector state clearly.
- A software shutdown is not equivalent to physical isolation.
- Record wiring, supply ratings, switch ratings, grounding and any relevant electrical safety review before operation.

## 6. Software environment

Preferred stack candidates:
- GNU/Linux with GNU Guix for reproducible environment definition;
- V4L2 or libcamera for camera acquisition, subject to device support;
- GStreamer for media transport and timing;
- OpenCV for calibration and image processing;
- Open3D for optional spatial geometry;
- Vulkan or a simpler graphics path if adequate.

Nix interoperability may be documented where useful. Reuse upstream tools; do not build a new framework where existing components satisfy the requirement. Flecs is optional for coordinating application entities/state, not a core requirement for the optical pipeline.

## 7. Acceptance criteria

MK1 may be described as a working bench demonstrator only after the following are recorded:

1. Passive reflection works with camera, compute and projector physically disconnected.
2. Camera captures a calibration target locally with documented configuration.
3. The compute pipeline operates without network access.
4. Projector displays a known test pattern onto a defined target surface.
5. Camera/projector calibration is evaluated using held-out validation points.
6. Projection mapping error and repeatability are measured against predefined task-specific criteria.
7. Moving a device or mirror invalidates or triggers recalibration as designed.
8. Physical mode switching and isolation are verified.
9. Thermal behaviour, frame loss and failure recovery are recorded.
10. Build instructions, software revisions, configuration and raw test evidence are reproducible.

Passing these tests validates only the tested MK1 configuration and Architecture C functions.

## 8. Risks and mitigations

| Risk | Mitigation |
|---|---|
| Projector output not visible in mirror | Keep Architecture C output on independent target surfaces; do not assume reflection creates a visible virtual image |
| Calibration drift | Rigid mounts, reference marks, held-out tests and explicit recalibration |
| Ambient light washes out patterns | Measure under recorded lighting; define operating envelope |
| Mirror construction changes calibration | Characterise mirror type and include it in the optical model |
| USB bandwidth or frame drops | Test sustained capture; log timestamps and dropped frames |
| Thermal drift | Warm-up protocol and repeated measurements |
| Price assumptions wrong | Dated local supplier quotations; no procurement on estimates |
| Privacy creep | Offline default, physical camera isolation, synthetic targets, no biometric functions |

## 9. Procurement gate

No purchase should be approved solely from this document. Before procurement, prepare a component register with exact manufacturer/model, supplier, quote date, currency, taxes, warranty, shipping, return terms, Linux support and substitution criteria. Borrowed equipment may be used if its exact configuration and limitations are recorded.

## 10. Release language

Before tests pass: **“MK1 is a proposed laboratory demonstrator.”**  
After tests pass: describe only the tested functions and measured results.  
Do not call it a product, smart mirror, validated optical interface or participant-ready system without separate evidence and review.

**Maturity:** Preliminary engineering specification (U). No assembly, procurement, prototype or validation is claimed.
