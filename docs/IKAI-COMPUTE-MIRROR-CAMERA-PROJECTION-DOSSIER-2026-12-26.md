# IKAI Compute Mirror — Camera, Projection and Calibration Dossier

**Date:** 26 December 2026  
**Status:** RESEARCH / WORK IN PROGRESS  
**Scope:** Architecture C platform research; calibration methods may inform A/B but do not validate them.

## 1. Purpose and system boundary

This dossier studies the camera–compute–projector chain required for local surrounding-space projection. The mirror remains passive and independently functional. The camera observes a scene; the computer estimates geometry and renders content; the projector illuminates a target surface.

The system must distinguish:
- camera intrinsics and lens distortion;
- camera pose relative to the world or mirror;
- projector intrinsics and optical distortion;
- projector pose relative to the camera/world;
- target-surface geometry;
- time-dependent changes caused by movement, focus, zoom or thermal drift.

A calibration is valid only for its recorded configuration and conditions. Moving the camera, projector, mirror or target may require recalibration.

## 2. Published calibration lead: planar-mirror non-overlapping FOV

Vanherck, Jorissen, Zoomers and Michiels (2025), “Projector-camera calibration with non-overlapping fields of view using a planar mirror,” *Virtual Reality*, published 8 January 2025.

The method uses a planar mirror to establish geometric correspondences when camera and projector fields of view do not overlap directly. It is relevant where camera and projector are mounted in different positions or cannot observe the same calibration target directly.

- Publication: https://link.springer.com/article/10.1007/s10055-024-01089-7
- Open-source implementation lead: https://github.com/EDM-Research/ProcamCalib

**Limits:** This is a method to evaluate, not a guarantee that every mirror construction, camera, lens, projector or room geometry will calibrate successfully. The published experimental setup and its assumptions must be read from the paper and reproduced as closely as practical before adaptation. A planar first-surface mirror and a household rear-surface mirror are not optically interchangeable calibration references.

## 3. Calibration approaches to compare

### 3.1 Direct overlapping-FOV calibration
Place camera, projector and calibration target so that both devices can observe the same target. Establish camera-projector correspondences and estimate the mapping.

Advantages: conceptually straightforward; useful baseline.  
Limits: requires overlapping view and projector visibility; geometry may be awkward in a compact assembly.

### 3.2 Planar-mirror non-overlapping-FOV calibration
Use a known planar mirror to create a virtual view or reflected target geometry, allowing camera and projector correspondences to be related despite non-overlapping physical fields of view.

Advantages: relevant to separated device placement.  
Limits: mirror plane pose and optical construction become part of the calibration model; uncertainty propagates into the result.

### 3.3 Surface-specific projection mapping
Estimate a planar homography for a flat target, or use a calibrated camera and a measured/estimated surface model for non-planar targets. More complex surfaces require depth or multi-view geometry and should not be assumed from a single planar calibration.

### 3.4 Dynamic tracking and recalibration
For moving targets or devices, investigate pose estimation and projection correction. Fraunhofer HHI's projector-camera tracking research is a relevant technical lead, not an IKAI implementation.

Reference: https://www.hhi.fraunhofer.de/en/departments/vit/research-groups/computer-vision-graphics/research-topics/tracking-for-projector-camera-systems.html

## 4. Hardware selection criteria

### Camera
A global-shutter USB RGB camera is a preferred candidate for initial moving-scene experiments, but not an unconditional requirement. Record:
- sensor and exact module;
- native resolution and frame rate;
- shutter type and exposure control;
- lens, focal length and distortion;
- interface, bandwidth and Linux driver support;
- timestamp behaviour and dropped-frame reporting;
- low-light response and dynamic range.

A rolling-shutter camera may be adequate for static calibration and low-motion work. Test before upgrading.

### Projector
LED is an illumination-source description; DLP is an image-modulation technology. They are not synonyms. Record:
- projection technology (DLP, LCD, LCoS or other);
- illumination source (LED, laser, lamp or hybrid);
- native resolution, brightness and contrast;
- throw ratio, focus range and keystone controls;
- pattern sharpness, distortion and refresh behaviour;
- thermal stability, power and Linux-compatible input path.

For MK1, prefer an LED-illuminated DLP projector if it meets the measured requirements. Do not select laser illumination by default; speckle, eye safety and thermal behaviour require separate assessment.

### Compute and software
Candidate software components:
- V4L2 / libcamera for capture where supported;
- GStreamer for media pipelines and timing;
- OpenCV for calibration and image processing;
- Open3D for optional geometry workflows;
- Vulkan or another suitable renderer where needed;
- GNU Guix as the preferred reproducible environment; Nix interoperability may be documented.

Flecs may be evaluated for application state/entity coordination. It is not a substitute for camera acquisition, calibration mathematics, image processing or rendering.

## 5. Proposed calibration workflow

1. Freeze and record the physical geometry, lens focus, zoom and device settings.
2. Calibrate camera intrinsics using a suitable target and repeated captures.
3. Characterise projector geometry and pattern output independently.
4. Establish an overlapping-FOV baseline where feasible.
5. Implement the planar-mirror method from Vanherck et al. and compare results where FOVs do not overlap.
6. Measure reprojection error on held-out points not used for fitting.
7. Repeat after controlled camera, projector and mirror displacement.
8. Quantify drift, uncertainty, outliers and failure detection.
9. Store calibration metadata and test results locally with explicit versioning.
10. Require an explicit recalibration state after relevant geometry changes.

## 6. Metrics and acceptance evidence

| Metric | Record |
|---|---|
| Intrinsic calibration | RMS and per-point reprojection error; image coverage |
| Extrinsic calibration | Pose estimate, residuals and uncertainty |
| Projection accuracy | Pixel error and physical target-plane error |
| Repeatability | Variation across independent calibration runs |
| Drift | Error after defined thermal and mechanical intervals |
| Timing | Capture-to-render latency distribution, not only average |
| Robustness | Detection of invalid calibration, occlusion and target change |
| Reproducibility | Hardware IDs, software revisions, configuration and procedure |

Thresholds must be set from the task and target geometry before testing. Do not invent a universal acceptable pixel or millimetre tolerance.

## 7. Proposed software entities

These are conceptual data-model candidates, not a committed API:

- `CameraDevice`
- `ProjectorDevice`
- `MirrorPlane`
- `CalibrationTarget`
- `CameraIntrinsics`
- `ProjectorIntrinsics`
- `CameraProjectorExtrinsics`
- `OpticalCalibration`
- `SurfaceModel`
- `ProjectionMapping`
- `CalibrationValidity`
- `PowerIsolation`
- `OperatingMode`

Each calibration record should include device identity, configuration hash, timestamp, method, target, environment, estimated uncertainty, held-out validation result and invalidation conditions.

## 8. Privacy and operational boundaries

- Default processing is local and offline.
- Camera power and capture state must be physically or clearly controllable.
- No face identification, biometric matching, emotion inference, diagnosis, ranking or hidden profiling.
- Do not retain raw frames unless a defined experiment requires them and the consent/data plan permits it.
- Synthetic targets and non-person scenes are preferred for calibration.
- Calibration data should not silently become participant records.

## 9. Sources

1. Vanherck et al. (2025), *Virtual Reality*. https://link.springer.com/article/10.1007/s10055-024-01089-7
2. ProcamCalib implementation. https://github.com/EDM-Research/ProcamCalib
3. Fraunhofer HHI, Tracking for Projector-Camera Systems. https://www.hhi.fraunhofer.de/en/departments/vit/research-groups/computer-vision-graphics/research-topics/tracking-for-projector-camera-systems.html

**Maturity:** The calibration method is published research (P); candidate hardware/software and workflow are proposed IKAI engineering (U). No calibration accuracy or working pipeline is claimed.
