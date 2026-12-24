# IKAI — OpenXR Spatial Interaction, Hand-Tracking Permissions and Participant Authority

**Date:** 2026-12-24  
**Status:** RESEARCH GOVERNANCE ADDENDUM  
**Implementation:** No headset, tracking pipeline, participant study or prototype is claimed.

## 1. Purpose

This record connects current OpenXR developments to IKAI's existing principles: a mirror, not a judge; local-first; participant authority; no biometric authority. It does not expand IKAI into a VR product or make XR a prerequisite for reflective computing.

## 2. Current standards evidence

The Khronos OpenXR documentation changelog records OpenXR Specification 1.1.65 on 16 October 2026. The release includes new ratified extensions and, among other changes, a standardized permission string for detailed hand-tracking data.

This is an API and ecosystem development, not an ethical permission model. A runtime permission prompt cannot by itself establish informed consent, purpose limitation, appropriate retention, cultural legitimacy or lawful processing.

Source: https://github.com/KhronosGroup/OpenXR-Docs/blob/main/CHANGELOG.Docs.md

## 3. Runtime boundary

OpenXR provides an application-facing API. An OpenXR loader selects a runtime. Monado is an open-source runtime candidate for GNU/Linux and other supported environments; device support and extension support vary by hardware, driver and implementation.

IKAI must therefore distinguish:
- the application requesting a capability;
- the loader and runtime exposing it;
- the headset/sensor collecting data;
- the operating system and driver handling device streams;
- the IKAI application deciding what to process or retain;
- the participant's informed decision about the specific use.

See WARENA's [XR Standards and Omniverse Evidence Update](https://github.com/donfelohke/WARENA/blob/main/docs/research/WARENA-OPENXR-OVXR-EVIDENCE-UPDATE-2026-12-24.md) and Monado's documentation: https://monado.freedesktop.org/.

## 4. Participant-authority requirements

Any future hand, body or spatial tracking experiment must satisfy all of the following:

1. **Specific purpose:** explain the exact interaction being studied and why tracking is necessary.
2. **Granular consent:** separate permission for hand tracking, body tracking, recording, storage, sharing, publication and model training.
3. **Visible state:** provide an obvious indication when sensors are active and when capture is occurring.
4. **Local-first processing:** no cloud transmission by default; disclose every external dependency.
5. **Data minimisation:** process only the signals needed for the declared task.
6. **Ephemeral default:** raw sensor streams should not be retained unless the participant explicitly requests and understands retention.
7. **Revocation and deletion:** provide an understandable way to stop sensing and dispose of retained data, subject to clearly explained legal or research-record constraints.
8. **No identity authority:** no face recognition, biometric identification, emotion inference, beauty scoring, diagnosis or hidden profiling.
9. **Human interpretation:** inferred pose or gesture is a fallible measurement/estimate, not a verdict about the participant's intention, identity or character.
10. **Accessibility and non-sensing mode:** the physical mirror and core interaction must remain useful with sensing disabled.

## 5. Threat and failure model

Review at minimum:
- unintended sensor activation and unclear capture indicators;
- permission fatigue and consent bundling;
- device/runtime logs retaining sensitive streams;
- application crashes leaving temporary data;
- network telemetry and vendor services;
- replay, spoofing and adversarial sensor inputs;
- model error, occlusion and demographic performance variation;
- bystander capture and shared-space consent;
- inability to revoke or delete a derived representation;
- accidental use of motion data as a biometric identifier.

A permission string is not a complete privacy control. Audit the entire data path from sensor to application, logs, temporary storage, backups and any remote service.

## 6. Research protocol

Before participant work:
- use synthetic or self-authored test data;
- document the device, firmware, runtime, extension and application versions;
- enumerate data fields and retention paths;
- test sensor-off and permission-denied modes;
- verify that the mirror's non-computational function remains intact;
- conduct a privacy and safety review;
- prepare a plain-language consent explanation and withdrawal procedure.

Any human-participant study requires separate review, appropriate consent and applicable institutional/legal safeguards. No participant capture is authorised by this document.

## 7. Decision

IKAI may investigate OpenXR as an optional spatial I/O interface where a specific research question requires it. It is not a foundational dependency, a reason to introduce immersion, or permission to collect body data. WARENA remains responsible for runtime, driver and systems qualification; IKAI remains responsible for reflective interaction, participant safeguards and evidence boundaries.

**Governing principle:** the participant remains the author. A sensor capability is not an entitlement to sense.


## Evidence refresh — 24 December 2026: permission scope and runtime availability

OpenXR 1.1.65 ratifies `XR_EXT_aosp_hand_tracking_permission`, a standard permission string for detailed hand-joint tracking on AOSP-based platforms. This is a platform-scoped permission identifier, not a universal OpenXR consent framework. It does not itself establish informed consent, lawful basis, purpose limitation, retention controls, access rights, withdrawal or deletion.

The Khronos runtime-extension inventory must be treated as a separate source from the OpenXR specification. It reports that only Monado's Simulated Device on Linux is officially conformant; vendors building on Monado must complete the normal conformance process for their own devices. The listed Monado Desktop/Embedded Linux extension set does not list the AOSP hand-tracking permission extension. Do not assume that a ratified extension is implemented by a selected runtime or supported by a connected headset.

Monado's published platform notes describe Linux as the principal environment for most hardware drivers, Android built-in IMU support as 3DoF, and Windows HMD/controller support as largely simulated. The December 22 development changelog shows ongoing engineering, not a general device compatibility guarantee.

### IKAI acceptance consequence

For every proposed sensing mode, record the exact platform, runtime, device, driver, firmware, extension enumeration and enabled extension set. Permission must be requested at the correct platform layer and paired with a separate, comprehensible participant choice for each purpose. The system must visibly show active sensing, provide an accessible stop path, support withdrawal and deletion, and remain useful in a no-sensing physical mode. No participant study, data capture, biometric inference or prototype is authorised by the specification update.

Sources:
- https://github.com/KhronosGroup/OpenXR-Docs/blob/main/CHANGELOG.Docs.md
- https://github.com/KhronosGroup/OpenXR-Docs/commit/18ebc03
- https://github.khronos.org/OpenXR-Inventory/runtime_extension_support.html
- https://monado.freedesktop.org/
- https://monado.freedesktop.org/getting-started.html
- https://monado.pages.freedesktop.org/monado/_c_h_a_n_g_e_l_o_g.html
