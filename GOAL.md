# Project Goal and Current Authorization

Updated: 2026-11-30

## Goal

Build a reproducible, local-network acquisition and analysis system for an independent **30 L shrimp-feeding acoustics experiment**, using the purchased **H3dX6 → ART USB Dual Pre → Pmod I2S2 → ESP32-S3** chain and the user's **RTX 5090 workstation**.

The scientific outcome is a measured account of where feeding recognition is reliable, fails, or remains inconclusive under aeration noise, including signal preservation, abstention and deployment delay. It is not an automatic feeding controller.

[SPEC.md](SPEC.md) is binding. Read it in full before making project decisions.

## Current authorized work: documentation initialization

The current user request authorizes creating and publishing these three root documents in `LihongYang99/hydrophone-project-2026`:

- `SPEC.md`: scope, hardware boundaries, acquisition and data requirements, scientific protocol, verification gates and evidence.
- `GOAL.md`: this objective, current authorization and milestone order.
- `README.md`: project entry point and architecture overview.

This initialization does not authorize firmware, server, dashboard, model or PCB implementation, purchases, animal experiments, or alterations to the separate 340 L project. Future implementation should begin under an explicit follow-up task and an updated authorization section here. Read-only investigation and documented design verification are allowed.

Current state: documentation baseline; **no implemented acquisition system, validated wiring assembly, trained model, or experimental result is claimed**. The 96 kHz / 24-bit target remains `NOT VERIFIED` end to end.

## Completion criteria for this initialization

The default GitHub branch contains all three documents, their links resolve, and the published contents match the reviewed local drafts. The documents must:

- Separate this 30 L/RTX 5090 project from the main 340 L system.
- Retain Pmod I2S2 as the required purchased ADC and distinguish selection from electrical validation.
- Preserve the supplied proposal's research questions, independent labels, date-level splits, paired masking comparisons and prospective evaluation.
- Mark unresolved hardware, supply details, configurations and measured performance `NOT VERIFIED`.
- Put raw capture, timestamps, sequence numbers, QC and recovery ahead of model complexity.

## Future milestones, in dependency order

These milestones are a roadmap, not claims of completed work or authorization to implement them during documentation initialization.

### 1. Identify and commission the acquisition chain

Confirm the exact ESP32 board and Pmod revision, power adapters, safe grounding, pin assignments, channel routing and analog headroom. Establish clock/format correctness at the bench before attempting the research sample rate. Produce a wiring record tied to the actual hardware and test evidence.

Do not purchase a replacement ADC to bypass this work. If a component cannot meet requirements, document the failure and obtain a decision before substitution.

### 2. Establish dependable raw capture and a local view

Implement ESP32 capture, sample/time metadata, framed transport, workstation reception, immutable raw storage, QC and basic dashboard visibility. Establish local UTC synchronization and explicit uncertainty when it is unavailable. GPU inference must not block recording.

Pass the SPEC's three 30-minute trials: at most 0.1% missing samples per trial and audio/video synchronization error below 0.1 seconds. Verify restart/reconnect behavior, channel packing, storage integrity and concurrent workload. Validate a local recording fallback before formal collection if streaming fails the gates.

### 3. Pilot and freeze the experiment

Measure tank conditions and five animal-free airflow settings, select three safe live settings, confirm camera/DO/temperature instruments, and validate scoreability and annotation agreement. Freeze the session protocol, randomization, labels, partitions and analysis plan before held-out evaluation. Complete husbandry and animal-use requirements through the appropriate responsible process.

### 4. Collect and analyze the planned dataset

Collect the planned 40 dates / 120 sessions with 20/8/12 training/validation/test dates. Preserve raw evidence, paired noise versions and provenance. Compare raw, bandpass/spectral-subtraction, deterministic U-Net and diffusion routes with independent human evaluation and transient-preservation controls. Report inconclusive outcomes when evidence is insufficient.

### 5. Evaluate frozen prospective operation

Evaluate 12 sessions on six later dates using five-second windows, at least 80% decision coverage and total-delay P95 at most 10 seconds under the SPEC's definition. Keep slower methods offline. Report error/coverage tradeoffs, synchronization, losses and limitations alongside recognition metrics.

## Next actionable task

Inventory the actual ESP32-S3 board and power accessories, then prepare a manufacturer-verified assembly and commissioning plan for the purchased chain. Resolve the unknown board/power details before finalizing GPIO wiring. Follow with an explicitly authorized acquisition implementation task; start with raw capture and integrity, not a complex model or polished interface.
