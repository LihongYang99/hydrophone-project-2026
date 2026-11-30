# Hydrophone Project 2026

An independent **30 L shrimp-feeding acoustics experiment** studying when feeding recognition remains reliable under aeration noise, and when a system should abstain.

**Required outcome: real-time acquisition, real-time analysis and live browser display using the already purchased H3dX6, ART USB Dual Pre, Pmod I2S2 and ESP32-S3, connected over local Wi-Fi to the RTX 5090 workstation.** Audio must be analyzed and displayed during acquisition, with raw recording in parallel. A record-first, analyze-afterward workflow does not fulfill this requirement.

**Status:** documentation baseline. Firmware, acquisition services, dashboard and models are not implemented in this repository yet. The planned **96 kHz / 24-bit** capture target has not been bench-validated end to end.

## Start here

| Document | Purpose |
| --- | --- |
| [SPEC.md](SPEC.md) | Binding engineering and scientific requirements, hardware boundaries, evidence and acceptance gates |
| [GOAL.md](GOAL.md) | Current authorized work, milestone order and next task |

Read both before making engineering changes. This project is separate from the 340 L Shrimp Trail platform and uses an **RTX 5090 workstation**, without a required Raspberry Pi or Jetson intermediary.

## Required live signal path (implementation pending)

```mermaid
flowchart LR
    Tank[30 L tank] --> H["Aquarian H3dX6\nAnalog hydrophone"]
    H -->|XLR| ART["ART USB Dual Pre\nPhantom power and analog gain"]
    ART -->|Analog audio| ADC["Digilent Pmod I2S2\nADC"]
    ADC -->|I2S samples| ESP["ESP32-S3\nCapture and transport"]
    ESP -->|Continuous stream over local Wi-Fi| RX["Workstation receiver\nRaw storage and QC"]
    RX --> GPU["RTX 5090 workstation\nLive analysis and validated inference"]
    RX --> UI[Automatically updated browser dashboard]
    GPU --> UI
    Camera[Camera] --> Labels[Independent video labels]
    Labels --> Eval[Scientific evaluation]
    GPU --> Eval
    Env["DO and temperature\nInstruments to verify"] -.-> RX
```

The purchased **Pmod I2S2** is the ADC: it converts the ART's analog audio into digital samples for the ESP32. The ART's USB audio interface is not the selected capture route. The workstation stores the raw evidence independently of GPU processing.

## What real-time means here

- Continuously receive audio blocks, preserve raw samples and compute live signal levels and spectra without waiting for a finished WAV file or session end.
- Automatically update the webpage with waveforms, spectrum/spectrogram, available analysis results and stream health, including timestamps, result age, QC and missing/stale states.
- Add feeding predictions, confidence and abstention when a validated model is ready. Before that, feeding recognition is unavailable; live acoustic features are not proof of feeding.
- Keep recording independent of slow inference or rendering. Mark reconnect backfill as delayed data; an offline recording fallback cannot replace the live path.

The existing feeding-analysis targets are **five-second windows, end-to-end delay P95 ≤10 seconds and decision coverage ≥80%**. Delay starts at the window's first sample and ends when the result is available in the browser. Acquisition block size and browser refresh interval are separate settings to measure during commissioning. These are not achieved performance or a 20 ms latency promise. See [SPEC.md](SPEC.md) for acceptance and scientific validation.

## Experimental plan

- Approximately eight Pacific white shrimp in one nominal 30 L tank; manual feeding.
- Three safe airflow levels selected after animal-free measurements.
- Planned 40 dates / 120 sessions, partitioned by date into training, validation and test sets.
- Compare raw audio, bandpass plus spectral subtraction, deterministic U-Net and diffusion, using paired added-noise recordings and independent video labels.
- Assess weak-signal preservation, recognition errors, abstention and prospective latency; retain uncertain and inconclusive outcomes.

The full protocol and limitations are in [SPEC.md](SPEC.md). Offline training and comparative analyses support the required live system. No performance or generalization claim is established by this documentation.

## First engineering milestone

Verify the owned ESP32 board and power accessories, commission the analog/I2S chain, and establish simultaneous raw recording, live acoustic analysis and automatic browser updates with UTC timing, sample sequences and QC. Pass three 30-minute live capture trials with at most 0.1% missing samples per trial and audio/video synchronization error below 0.1 seconds, plus measured display timing and visible interruption/overload states. Completed-file playback does not pass. These are acceptance targets, not results; validated feeding recognition follows model development and evaluation.

Final GPIO wiring, generic ART adapter plug dimensions/polarity, camera and environmental sensor models remain **NOT VERIFIED**. A 96 kHz sample rate does not demonstrate a calibrated 48 kHz acoustic bandwidth. Manufacturer references and electrical boundaries are recorded in [SPEC.md](SPEC.md).

## Data and reproducibility

Keep raw audio/video and model checkpoints in managed storage with checksums and tested backups. Commit code, protocols and suitable manifests to Git. Preserve raw samples and gaps; never turn missing measurements into zero. Do not commit credentials or publish recordings automatically.

This repository currently contains only `README.md`, `SPEC.md` and `GOAL.md`. There are no installation or run commands until an implementation task is authorized and completed.
