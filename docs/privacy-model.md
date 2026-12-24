# IKAI Privacy Model

## Governing context

IKAI = NAKEBUSEN + WARENA. Privacy is part of the integration contract, not a late-stage compliance layer.

NAKEBUSEN's practitioner/participant relationship grounds the purpose and context of any proposed record. WARENA supplies the technical controls and verifiable data handling. IKAI specifies and evaluates the integration. GENJE remains an independent creative practice; movement research involving GENJE requires explicit authorship, purpose and consent boundaries.

A service interaction is not automatically research consent. Consent to participate is not automatically consent to record, analyse, retain, publish or share.

## Default position

Prefer local processing, data minimisation, short retention, transparent operation and participant control. Do not collect data merely because a sensor can produce it. Physical practice must remain useful when sensing, compute or network is disabled.

## Required record for each prototype or study

- **Practice purpose:** the specific task, relationship or participant-directed question the data supports.
- **Authority:** who initiates the interaction, who is affected, who can access records and who can stop it.
- **Data inventory:** raw inputs, derived features, outputs, logs and metadata.
- **Processing location:** device, local network or external service.
- **Access:** which person or process can read each data type.
- **Persistence:** whether data is stored, where, for how long and in what form.
- **Export and correction:** how a participant can inspect, obtain and correct authored records or annotations.
- **Deletion:** how raw and derived data are deleted, including caches and backups where applicable.
- **Consent and withdrawal:** what is explained before collection and how a participant can stop or withdraw.
- **Failure behaviour:** what happens if storage, sensors, network, access control or deletion fails.
- **Verification:** tests or inspections that support each privacy claim.

## Consent separation

Where applicable, obtain separate, comprehensible permission for:
1. participation in a service or activity;
2. research participation;
3. sensor activation and each stated purpose;
4. recording or capture;
5. analysis or transformation;
6. retention and backup;
7. export, sharing or external transfer;
8. publication, demonstration or reuse.

Declining research or recording must not be treated as declining an ordinary service. A visible sensor state and accessible stop path are required whenever sensing is active.

## Data minimisation and interpretation

Use synthetic or aggregate data when possible. Raw sensor observations are ephemeral by default. Persistent maps, movement records and participant records require a specific purpose, retention period and explicit permission.

Keep distinct:
- raw sensor observations;
- estimated state and confidence;
- model-generated interpretation;
- human-authored notes, notation and decisions;
- shared or cultural records with separate rights and access conditions.

Do not infer identity, health status, emotion, personality, character or capability from movement or sensor data. An inferred label is not ground truth. Preserve provenance and uncertainty.

## External services

Any proposal to transmit data outside the local device or network requires an explicit purpose, documented data-flow diagram, retention terms, access model, security review and approval before implementation. No mandatory cloud profile or undisclosed external processing is permitted.

## Acceptance criteria

A prototype should not be described as privacy-preserving until relevant data flows, access boundaries, consent/withdrawal, retention, export and deletion behaviour have been tested. A policy document alone is not an implementation audit. Record exact software revisions and test evidence.

## Non-negotiable boundaries

No face identification, biometric identity matching, person scoring or ranking, beauty/appearance scoring, diagnosis, covert recording, hidden profiling, or undisclosed external transfer. No default cloud profile. No claim of clinical validity, privacy validation or broad safety without appropriate evidence.
