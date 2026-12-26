# IKAI System Primitives

**Status:** FOUNDATIONAL RESEARCH / VERSION 0.1  
**Purpose:** Establish a shared vocabulary for decomposing and composing systems without prematurely choosing an implementation.

## 1. Definition and selection criteria

A primitive is a small concept or operation that is useful across multiple system contexts. A primitive is not necessarily a software object, class, library or hardware part.

A candidate primitive should be:
- **Minimal:** one clear responsibility.
- **Composable:** useful with other primitives.
- **Explicit:** inputs, outputs, state and assumptions can be described.
- **Bounded:** its responsibility and authority are limited.
- **Observable:** relevant behaviour can be inspected or measured.
- **Replaceable:** alternative implementations can satisfy the same contract.
- **Context-aware:** units, coordinate frames, time bases and provenance are not silently discarded.

This vocabulary is provisional. It should be refined through use and should not become a mandatory framework or runtime.

## 2. Core primitive catalogue

### 2.1 Physical and energetic
| Primitive | Meaning | Example |
|---|---|---|
| Source | Origin of energy, matter or a signal | LED illuminator, power supply |
| Sink | Destination that receives energy or a signal | Photodetector, display surface |
| Medium / channel | Path through which a signal or transfer occurs | Air, optical path, cable |
| Boundary | Physical or logical separation | Enclosure, isolation barrier |
| Converter | Changes energy or signal form | Sensor, LED driver |
| Actuator | Produces a physical change | Motor, relay, switch |

### 2.2 Information and computation
| Primitive | Meaning | Example |
|---|---|---|
| Representation | Encoded description of something | Pixel array, geometry model |
| Sample | Observation at a defined instant or interval | Camera frame |
| Buffer | Temporary or bounded holding area | Frame buffer |
| Transform | Maps an input representation to an output | Coordinate transform |
| Process | Executes a defined transformation or task | Image-processing pipeline |
| Store | Retains information beyond immediate transfer | Local file or database |
| Codec / encoding | Defines representation and decoding rules | Pixel format, compressed stream |
| Provenance | Records origin and history of information | Source revision, calibration record |

### 2.3 Time, space and measurement
| Primitive | Meaning | Example |
|---|---|---|
| Clock | Time reference with defined properties | Monotonic system clock |
| Timestamp | Time label with clock provenance | Capture timestamp |
| Coordinate frame | Origin, axes, units and conventions | Camera frame |
| Transform | Relationship between coordinate frames | Camera-to-projector extrinsic |
| Measurement | Observation produced by a method and instrument | Luminance reading |
| Uncertainty | Quantified or described limits of a measurement | Calibration residual and error bound |
| Calibration | Establishes a relationship between instrument and reference | Camera intrinsics |

### 2.4 State, events and control
| Primitive | Meaning | Example |
|---|---|---|
| State | Defined condition of a component or system | CLASSIC, DIGITAL |
| Event | Occurrence that may change state or trigger work | Device disconnected |
| Command | Request for an operation | Stop capture |
| Policy | Rules that constrain permitted actions | No network access |
| Authority | Entity permitted to decide or act | Participant, operator |
| Interlock | Condition that prevents an unsafe transition | Projector power disabled |
| Feedback | Observed result used to adjust subsequent action | Temperature regulation |
| Fault | Detected abnormal condition | Camera timeout |

### 2.5 System composition and human practice
| Primitive | Meaning | Example |
|---|---|---|
| Interface / contract | Agreed boundary for interaction | Frame delivery contract |
| Dependency | Required external capability or condition | Camera driver |
| Resource | Finite thing allocated or consumed | Memory, power, compute time |
| Identity | Identifier for an entity within a defined namespace | Device ID; not a person's biometric identity |
| Context | Conditions needed to interpret information | Lighting and device configuration |
| Consent / permission | Explicit basis and scope for a human-related operation | Participant-authorised recording |
| Observation | Recorded sensor or human observation | Measured frame |
| Estimate | Model-derived approximation | Estimated pose of a calibration target |
| Interpretation | Meaning assigned to observations or estimates | Human assessment |
| Decision | Choice made by an authorised actor | Operator selects output mode |
| Evidence | Record supporting a bounded claim | Test report and raw measurements |

## 3. Important distinctions

- **Source is not authority.** A camera may provide observations; it does not decide what they mean or what action should follow.
- **Observation is not estimate.** A pixel value is observed; depth inferred from it is estimated.
- **Estimate is not interpretation.** A computed geometric relation does not establish human meaning.
- **Command is not permission.** A command may be syntactically valid but not authorised.
- **State is not event.** “Projector active” is a state; “projector enabled” is an event or transition.
- **Timestamp is not synchronisation.** Clock identity, offset, drift and uncertainty matter.
- **Buffer is not ownership.** A shared buffer requires explicit lifetime, access and synchronisation rules.
- **Calibration is not permanent truth.** Validity depends on configuration, geometry and environment.
- **Local is not automatically private.** Logs, backups, permissions and retention still require review.
- **Interoperability is not equivalence.** Two components may exchange data while interpreting it differently.

## 4. Primitive contract template

When a primitive becomes normative in a design, specify:

1. Name and version.
2. Purpose and non-goals.
3. Inputs and outputs, including units and formats.
4. State and lifecycle.
5. Timing and ordering guarantees.
6. Ownership, lifetime and authority.
7. Error, fault and cancellation behaviour.
8. Security and privacy implications.
9. Observability and measurement.
10. Conformance tests and known limitations.

## 5. Compute Mirror decomposition example

This is a conceptual decomposition, not a validated implementation.

- Mirror: physical optical element; receives incident light and produces reflected light.
- Camera: optical/electrical transducer; produces samples with format and timestamp metadata.
- Compute node: executes transformations and manages explicit state.
- Projector: converts image data into modulated illumination.
- Projection surface: receives the projected light; its reflectance and geometry affect visibility.
- Calibration record: relates coordinate frames under a specific device and environmental configuration.
- Mode controller: enforces transitions and interlocks.
- Participant/operator: retains authority over whether sensing and digital output are enabled.

The passive mirror path must remain available when digital components are physically disconnected. Projecting onto a conventional mirror does not by itself guarantee that projected content is visible to a person looking into the mirror; optical path, surface properties and eye-box geometry must be tested.

## 6. Anti-patterns

Avoid:
- Treating a framework's entity, node or component abstraction as a universal primitive.
- Hiding coordinate frames, units, clocks or uncertainty inside untyped values.
- Coupling a device driver directly to high-level participant interaction.
- Treating a sensor's output as ground truth.
- Granting a component broad control authority because it can technically issue commands.
- Introducing a new primitive where an established standard already provides an adequate contract.

## 7. Status and change control

The catalogue is a proposed shared vocabulary. Additions should include a definition, rationale, composition example and evidence of reuse. Remove or deprecate terms that duplicate established concepts. Programme-specific details remain in their technical dossiers.
