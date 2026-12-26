# IKAI Compute Mirror — Experimental Protocol and Test Matrix

**Date:** 26 December 2026  
**Status:** PROPOSED PROTOCOL / RESEARCH  
**Parent:** Compute Mirror Master Research and MK1 Preliminary Specification

## 1. Purpose

Define repeatable, low-risk experiments for passive mirror baselines, camera/projector calibration and independent optical output. The protocol separates measured results from hypotheses and prevents a successful surrounding-space projection test from being misrepresented as mirror-integrated optical output.

## 2. Experiment record template

Every run must record:
- experiment ID, date/time, operator and reviewer;
- question, hypothesis and decision sought;
- requirement and architecture under test;
- hardware manufacturer/model/serial or stable identifier;
- software, firmware, driver and configuration revisions;
- physical geometry, distances, angles and target dimensions;
- environmental conditions, including ambient illumination and temperature;
- instruments, calibration status and uncertainty;
- method, raw observations, exclusions and failed runs;
- predefined acceptance criteria and measured result;
- limitations, deviations and alternative explanations;
- privacy/safety review and data retention/deletion decision;
- reproducibility instructions and next decision.

Do not retrospectively change acceptance criteria to make a failed run pass. Amendments must be dated and justified.

## 3. Proposed experiment matrix

| ID | Experiment | Core question | Minimum evidence |
|---|---|---|---|
| EXP-001 | Passive mirror baseline | Does the sample function as a mirror with all power disconnected? | Construction record, geometry, reflectance/appearance baseline and repeatable setup |
| EXP-002 | Mirror construction comparison | How do first-surface and rear-surface samples differ for the intended geometry? | Sample provenance, parallax/ghosting observations and measured optical properties |
| EXP-003 | Camera intrinsic calibration | Can camera parameters be estimated repeatably? | Calibration target, image coverage, reprojection residuals and held-out check |
| EXP-004 | Projector characterization | Is the projected pattern sufficiently stable and measurable? | Native resolution, focus, distortion, brightness and pattern contrast |
| EXP-005 | Overlapping-FOV calibration | What is the baseline camera-projector calibration performance? | Calibration method, residuals and held-out target error |
| EXP-006 | Planar-mirror non-overlapping-FOV calibration | Can the Vanherck et al. method be reproduced/adapted? | Mirror plane model, implementation revision, residuals, uncertainty and held-out error |
| EXP-007 | Projection mapping | What physical target error is achieved? | Pixel and physical error over a defined target area |
| EXP-008 | Repositioning repeatability | How much error follows controlled device/mirror movement? | Before/after pose, calibration validity and recalibration results |
| EXP-009 | Ambient-light sensitivity | Under what lighting does the projection remain legible/measurable? | Recorded illuminance, projector settings and contrast/error |
| EXP-010 | HOE coupon screening | Does a candidate coupon produce useful controlled output? | Coupon provenance, wavelength/angle, reflectance, haze and diffraction/output data |
| EXP-011 | Virtual-image relay bench | Can Architecture B form a stable image in a defined eye-box? | Optical layout, eye-box, focus, aberration and safety observations |
| EXP-012 | CLASSIC physical isolation | Does passive operation persist with digital power physically removed? | Wiring diagram, isolation checklist and passive baseline comparison |

## 4. Measurement notes

### Passive mirror
Measure or document reflectance, haze, flatness/distortion and spectral/colour response where appropriate instruments are available. If a property cannot be measured, label it as an observation or unknown; do not substitute a visual impression for a numerical result.

### Camera/projector
Use a calibration target with verified dimensions. Separate fitting points from held-out validation points. Report distributions and outliers, not only a single RMS figure. Record lens focus, exposure, resolution, projector focus and all relevant geometry.

### Projection mapping
Report both image-space error (pixels) and target-plane error (mm) where target dimensions and geometry support conversion. Define the target area and coordinate convention. State whether the target is planar or non-planar.

### Timing
Measure end-to-end capture-to-output latency with a documented method. Report median, high percentiles, maximum observed and dropped-frame rate. Averages alone conceal jitter.

### Optical coupons
Record wavelength band, incidence angle, polarization if relevant, sample orientation and ambient conditions. An isolated diffraction effect does not prove acceptable mirror quality or a viable full-size construction.

## 5. Proposed initial pass/fail logic

- **EXP-001 / EXP-012:** PASS only if the passive mirror remains functional with digital power physically disconnected and no digital optical path required.
- **EXP-003–007:** PASS only against tolerances declared before the run for a defined task, target and geometry.
- **EXP-008:** PASS only if movement is detected as calibration-invalidating or the system demonstrably recalibrates within predefined limits.
- **EXP-009:** PASS only within a declared illumination envelope.
- **EXP-010:** No universal reflectance threshold is adopted yet. The ≥85% visible-reflectance figure in the master research register is provisional and must be justified by task, baseline and instrument capability before becoming a requirement.
- **EXP-011:** PASS only for a defined eye-box and optical configuration; do not generalise beyond the tested setup.

A failed test is a useful result. Record it and revise the hypothesis or architecture rather than hiding the failure.

## 6. Data governance

- Use synthetic calibration targets and non-person scenes by default.
- Process locally; no network is required for calibration.
- Do not retain identifiable participant imagery as a side effect of engineering tests.
- If human participants are later involved, create a separate participant protocol with consent, withdrawal, purpose limitation, access, retention and deletion controls, plus any required ethics review.
- Calibration datasets must not be repurposed for identification, ranking, diagnosis or profiling.

## 7. Evidence maturity

Use the repository evidence labels:
- **S:** established source-backed fact;
- **P:** published research or patent evidence;
- **C:** IKAI experiment with traceable method and results;
- **U:** unverified hypothesis or proposed design.

A source-backed method is not an IKAI experimental result. A working demonstration is not automatically validation. A test result applies only to the recorded configuration and conditions.

## 8. Sources and method leads

- Vanherck et al. (2025), projector-camera calibration with non-overlapping FOVs using a planar mirror: https://link.springer.com/article/10.1007/s10055-024-01089-7
- ProcamCalib: https://github.com/EDM-Research/ProcamCalib
- Jackin et al. (2018), digitally designed HOE for light-field displays: https://pubmed.ncbi.nlm.nih.gov/30067668/
- NVIDIA US20170227764A1: https://patents.google.com/patent/US20170227764A1/en

**Maturity:** This document defines proposed methods only. No experiments are reported as completed.
