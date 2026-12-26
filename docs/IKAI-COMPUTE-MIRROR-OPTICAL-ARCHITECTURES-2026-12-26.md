# IKAI Compute Mirror — Optical Architecture Research

**Date:** 26 December 2026  
**Status:** RESEARCH / WORK IN PROGRESS  
**Parent:** [Compute Mirror Master Research](IKAI-COMPUTE-MIRROR-MASTER-RESEARCH-2026-12-26.md)  
**Decision boundary:** Architecture selection for experiments only; no optical design is validated.

## 1. Governing requirement

The system begins with a conventional passive mirror. In CLASSIC mode, the mirror must remain a useful mirror with every digital subsystem physically unpowered and disconnected. Digital functions are optional additions, not prerequisites for reflection.

The phrase **LIGHT OUT** describes several physically different output paths. They must not be conflated:

- output formed at or from the mirror surface;
- an image optically relayed into the reflected scene;
- projection onto nearby physical surfaces.

A projector shining at an ordinary mirror does not, by itself, guarantee that a viewer looking into the mirror will see a useful projected image. The output path, angular distribution, eye-box and optical coupling must be designed and measured.

## 2. Architecture A — mirror-surface output

**Concept:** A reflective substrate remains the primary mirror while an engineered optical layer selectively directs, diffracts or reconstructs digital light.

Candidate mechanisms:
- holographic optical elements (HOEs), including digitally designed HOEs;
- directional/diffractive coatings or patterned optical films;
- micro-mirror or engineered reflective structures;
- laminated or locally patterned optical coupons.

**Potential strengths**
- Output may appear to originate at the mirror plane.
- A thin optical layer could avoid a conventional visible rear display.
- Spatial/angular selectivity may create a controlled viewing zone.

**Critical trade-offs**
- Passive reflectance, haze, colour neutrality and image quality may degrade.
- Diffraction efficiency, wavelength bandwidth, polarization sensitivity and viewing angle are coupled.
- Alignment and fabrication tolerances may be demanding.
- A HOE designed for one wavelength/geometry may perform poorly under broadband ambient illumination or different incidence angles.

**Research lead:** Jackin et al. (2018) describe digitally designed HOEs using concave micro-mirror arrays for projector-based light-field reconstruction. This establishes a published optical mechanism, not a ready-made mirror product or proof of IKAI feasibility.

**Coupon-first method:** Before full-size construction, compare an untreated mirror coupon, candidate optical film and HOE sample. Measure visible reflectance, haze, spectral/colour response, angular response and output efficiency under controlled geometry. Keep the passive mirror baseline and measurement uncertainty.

## 3. Architecture B — reflected-scene / virtual-image output

**Concept:** A projector and optical relay, potentially including a DHOE and concave/freeform reflective element, form a virtual image perceived within or behind the mirror plane and spatially associated with the reflected scene.

**Potential strengths**
- Can place information at an apparent depth rather than on the glass.
- May create a more integrated visual relationship between reflection and digital content.
- Allows investigation of eye-box and focal-plane design.

**Critical trade-offs**
- Optical relay design, aberration, distortion, focus, pupil/eye-box, brightness and alignment.
- Eye position and viewing distance can strongly affect the experience.
- Mechanical stability and calibration may be more demanding than Architecture C.
- Optical safety and stray-light analysis are required before human-facing demonstrations.

**Prior-art lead:** NVIDIA patent family US20170227764A1 / US10151924B2 describes projector, diffractive holographic optical element and concave mirror arrangements for virtual-image presentation. Patent documents are technical disclosures, not proof of commercial performance, legal clearance or freedom to operate.

**Research sequence:** Begin with ray diagrams and optical simulation; then a small controlled bench using an optical relay and a defined eye-box. Do not combine this with the first MK1 acceptance claim.

## 4. Architecture C — surrounding-space projection

**Concept:** A local camera–compute–projector system maps graphics or structured light onto nearby walls, objects or work surfaces. The mirror remains a passive optical object; the projector is an independent output device.

**Potential strengths**
- Uses comparatively accessible camera, Linux compute and projector components.
- Allows calibration, tracking and rendering software to be developed independently of custom mirror fabrication.
- Supports practical tests of latency, geometric registration, brightness and mode isolation.
- Can demonstrate the local-compute platform without claiming mirror-integrated output.

**Critical trade-offs**
- Ambient light, surface colour/texture, occlusion, throw distance and projector placement.
- Camera/projector field-of-view overlap and calibration.
- Motion, surface deformation and mirror movement can invalidate calibration.
- Projected output may be unsuitable on reflective, glossy or specular surfaces.

**Recommended first demonstrator:** Architecture C. This is a programme sequencing decision based on relative experimental accessibility, not a claim that C is the final product architecture.

## 5. Comparison and decision

| Criterion | A: Surface output | B: Virtual image | C: Surrounding projection |
|---|---|---|---|
| Passive mirror independence | Must be demonstrated for every optical layer | Can be mechanically separate; stray light still controlled | High by separation of mirror and projector |
| Custom optical fabrication | Likely | Likely | Not required for first bench |
| Calibration burden | Optical/angular characterization | High optical alignment and eye-box characterization | Camera-projector geometric calibration |
| First demonstrator suitability | Coupon research | Advanced bench | Recommended |
| What success proves | Coupon-level optical effect only | Bench-level virtual image only | Local projection platform only |

## 6. Common safety and verification requirements

- Keep CLASSIC reflection testable with all digital power removed.
- Provide physical isolation for camera, compute and projector.
- Measure optical performance rather than relying on subjective appearance alone.
- Control projector exposure and avoid directing intense sources into eyes.
- Record laser classification and safety controls if laser sources are ever considered; laser projection is not a default MK1 choice.
- Do not use camera capture as a proxy for consent.
- Do not infer identity, emotion, health, personality or capability from images or movement.
- Record geometry, ambient illumination, instrument calibration, uncertainty and repeatability.

## 7. References and technical leads

1. Jackin et al. (2018), “Digitally designed holographic optical element for light-field displays,” *Optics Letters*. https://pubmed.ncbi.nlm.nih.gov/30067668/
2. NVIDIA, US20170227764A1, “Holographic reflective display.” https://patents.google.com/patent/US20170227764A1/en
3. Nakashima & Yendo (2022), “360° see-through full-parallax light-field display using holographic optical elements.” https://library.imaging.org/ei/articles/34/2/SDA-310
4. US6554434B2, interactive projection and convex mirror prior art. https://patents.google.com/patent/US6554434B2/en
5. US20200004019A1, see-through optical waveguide / Fresnel mirror prior art. https://patents.google.com/patent/US20200004019A1/en

Patent status, claim scope, family relationships and freedom to operate require a qualified patent professional. This dossier is a research map, not legal advice.

## 8. Open decisions

- What passive-mirror reflectance, haze, distortion and colour tolerances are appropriate for the intended task?
- Which optical coupon can be sourced with traceable specifications?
- What eye-box and virtual-image distance would be useful for Architecture B?
- Which surfaces are suitable for Architecture C in actual NAKEBUSEN-grounded workflows?
- Does any digital output improve a defined task over a conventional display or printed reference?

**Maturity:** Published mechanisms and patent disclosures are prior art (P). IKAI architecture choices and proposed tests remain hypotheses (U) until experiments produce repeatable evidence (C).
