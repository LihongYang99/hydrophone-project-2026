# Project Goal and Current Authorization

Updated: 2026-11-30

## Goal

Build a reproducible system for **real-time acquisition, real-time analysis and live browser display** in an independent **30 L shrimp-feeding acoustics experiment**, using the purchased **H3dX6 → ART USB Dual Pre → Pmod I2S2 → ESP32-S3** chain, local Wi-Fi and the user's **RTX 5090 workstation**.

Audio must be streamed, analyzed and displayed while acquisition is running, with raw recording in parallel. Waiting for a complete WAV file or the end of a session does not meet the goal. Retain the purchased acquisition hardware and the selected workstation; real-time operation does not authorize substituting Jetson, another ADC or a different USB-audio path.

The scientific outcome is a measured account of where feeding recognition is reliable, fails, or remains inconclusive under aeration noise, including signal preservation, abstention and deployment delay. It is not an automatic feeding controller.

[SPEC.md](SPEC.md) is binding. Read it in full before making project decisions.

## Current authorized work: real-time requirements update

The user has confirmed the mandatory real-time workflow on the existing hardware. The current task is to update and publish these three root documents in `LihongYang99/hydrophone-project-2026`:

- `SPEC.md`: scope, hardware boundaries, acquisition and data requirements, scientific protocol, verification gates and evidence.
- `GOAL.md`: this objective, current authorization and milestone order.
- `README.md`: project entry point and architecture overview.

This delivery updates the requirements; it does not claim or perform runtime implementation, purchases, animal experiments, or alterations to the separate 340 L project. Firmware, receiver, analysis and dashboard implementation are follow-up work under the hardware-verification gates in SPEC.md. Read-only investigation and documented design verification are allowed.

Current state: documentation baseline; **no implemented acquisition system, validated wiring assembly, trained model, or experimental result is claimed**. The 96 kHz / 24-bit target remains `NOT VERIFIED` end to end.

## Completion criteria for this documentation update

The default GitHub branch contains all three documents, their links resolve, and the published contents match the reviewed local drafts. The documents must:

- Separate this 30 L/RTX 5090 project from the main 340 L system.
- Retain Pmod I2S2 as the required purchased ADC and distinguish selection from electrical validation.
- Require simultaneous continuous acquisition, live analysis, automatic browser updates and raw-data preservation on the selected hardware; reject an offline-only workflow as project completion.
- Define visible timing, stale/gap states and live acceptance evidence while keeping performance targets separate from measured results.
- Preserve the supplied proposal's research questions, independent labels, date-level splits, paired masking comparisons and prospective evaluation.
- Mark unresolved hardware, supply details, configurations and measured performance `NOT VERIFIED`.
- Put raw capture, timestamps, sequence numbers, QC and recovery ahead of model complexity.

## Future milestones, in dependency order

These milestones define the implementation and evaluation roadmap; this documentation update does not claim they are complete.

### 1. Identify and commission the acquisition chain

Confirm the exact ESP32 board and Pmod revision, power adapters, safe grounding, pin assignments, channel routing and analog headroom. Establish clock/format correctness at the bench before attempting the research sample rate. Produce a wiring record tied to the actual hardware and test evidence.

Do not purchase a replacement ADC to bypass this work. If a component cannot meet requirements, document the failure and obtain a decision before substitution.

### 2. Establish continuous capture, live analysis and browser display

Implement ESP32 capture, sample/time metadata, framed transport, workstation reception, immutable raw storage and QC. In parallel, compute live signal levels and spectra and automatically update the browser's waveform, spectrum/spectrogram, analysis and stream-health views. Display source time, result age, gaps and stale/unavailable states. Establish local UTC synchronization and explicit uncertainty when it is unavailable. GPU inference and dashboard rendering must not block recording.

Pass the SPEC's three 30-minute trials: at most 0.1% missing samples per trial and audio/video synchronization error below 0.1 seconds, with live analysis and automatic browser updates while recording. Verify restart/reconnect behavior, channel packing, storage integrity, concurrent workload and visible failure states. Measure acquisition, analysis and display timing separately. Local recording or delayed replay does not pass the live gate; resolve streaming failures before formal collection.

This first live milestone uses measured acoustic features. Feeding recognition remains explicitly unavailable until a model is developed and validated in the later milestones; a waveform or spectral peak alone is not a feeding decision.

### 3. Pilot and freeze the experiment

Measure tank conditions and five animal-free airflow settings, select three safe live settings, confirm camera/DO/temperature instruments, and validate scoreability and annotation agreement. Freeze the session protocol, randomization, labels, partitions and analysis plan before held-out evaluation. Complete husbandry and animal-use requirements through the appropriate responsible process.

### 4. Collect and analyze the planned dataset

Collect the planned 40 dates / 120 sessions with 20/8/12 training/validation/test dates. Preserve raw evidence, paired noise versions and provenance. Compare raw, bandpass/spectral-subtraction, deterministic U-Net and diffusion routes with independent human evaluation and transient-preservation controls. Report inconclusive outcomes when evidence is insufficient.

### 5. Evaluate frozen prospective operation

Deploy a validated frozen recognition path on the RTX 5090 workstation and show its results, confidence and abstention in the live browser view while raw recording continues. Evaluate 12 sessions on six later dates using five-second windows, at least 80% decision coverage and total-delay P95 at most 10 seconds from the window's first sample to the displayed result. These remain targets, not measured achievements or a 20 ms guarantee. Keep slower comparison methods offline; if no validated live method meets the targets, this milestone is unmet. Report error/coverage tradeoffs, synchronization, losses and limitations alongside recognition metrics.

## Next actionable task

Inventory the actual ESP32-S3 board and power accessories, then prepare a manufacturer-verified assembly and commissioning plan for the purchased chain. Resolve the unknown board/power details before finalizing GPIO wiring. The next implementation task should deliver continuous acquisition, concurrent raw storage, live acoustic analysis and automatic webpage updates as one working path, followed by validated feeding recognition.
