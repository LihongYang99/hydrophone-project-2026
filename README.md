# Hydrophone Project 2026

An independent **30 L shrimp-feeding acoustics experiment** studying when feeding recognition remains reliable under aeration noise, and when a system should abstain.

**Status:** documentation baseline. Firmware, acquisition services, dashboard and models are not implemented in this repository yet. The planned **96 kHz / 24-bit** capture target has not been bench-validated end to end.

## Start here

| Document | Purpose |
| --- | --- |
| [SPEC.md](SPEC.md) | Binding engineering and scientific requirements, hardware boundaries, evidence and acceptance gates |
| [GOAL.md](GOAL.md) | Current authorized work, milestone order and next task |

Read both before making engineering changes. This project is separate from the 340 L Shrimp Trail platform and uses an **RTX 5090 workstation**, without a required Raspberry Pi or Jetson intermediary.

## Planned signal path

```mermaid
flowchart LR
    Tank[30 L tank] --> H["Aquarian H3dX6\nAnalog hydrophone"]
    H -->|XLR| ART["ART USB Dual Pre\nPhantom power and analog gain"]
    ART -->|Analog audio| ADC["Digilent Pmod I2S2\nADC"]
    ADC -->|I2S samples| ESP["ESP32-S3\nCapture and transport"]
    ESP -->|Local Wi-Fi| RX["Workstation receiver\nRaw storage and QC"]
    RX --> GPU["RTX 5090\nProcessing and inference"]
    RX --> UI[Local browser dashboard]
    GPU --> UI
    Camera[Camera] --> Labels[Independent video labels]
    Labels --> Eval[Scientific evaluation]
    GPU --> Eval
    Env["DO and temperature\nInstruments to verify"] -.-> RX
```

The purchased **Pmod I2S2** is the ADC: it converts the ART's analog audio into digital samples for the ESP32. The ART's USB audio interface is not the selected capture route. The workstation stores the raw evidence independently of GPU processing.

## Experimental plan

- Approximately eight Pacific white shrimp in one nominal 30 L tank; manual feeding.
- Three safe airflow levels selected after animal-free measurements.
- Planned 40 dates / 120 sessions, partitioned by date into training, validation and test sets.
- Compare raw audio, bandpass plus spectral subtraction, deterministic U-Net and diffusion, using paired added-noise recordings and independent video labels.
- Assess weak-signal preservation, recognition errors, abstention and prospective latency; retain uncertain and inconclusive outcomes.

The full protocol and limitations are in [SPEC.md](SPEC.md). No performance or generalization claim is established by this repository's initialization.

## First engineering milestone

Verify the owned ESP32 board and power accessories, commission the analog/I2S chain, and establish dependable raw recording with UTC timing, sample sequences and QC. Then pass three 30-minute capture trials with at most 0.1% missing samples per trial and audio/video synchronization error below 0.1 seconds. These are acceptance targets, not results.

Final GPIO wiring, generic ART adapter plug dimensions/polarity, camera and environmental sensor models remain **NOT VERIFIED**. A 96 kHz sample rate does not demonstrate a calibrated 48 kHz acoustic bandwidth. Manufacturer references and electrical boundaries are recorded in [SPEC.md](SPEC.md).

## Data and reproducibility

Keep raw audio/video and model checkpoints in managed storage with checksums and tested backups. Commit code, protocols and suitable manifests to Git. Preserve raw samples and gaps; never turn missing measurements into zero. Do not commit credentials or publish recordings automatically.

This repository currently contains only `README.md`, `SPEC.md` and `GOAL.md`. There are no installation or run commands until an implementation task is authorized and completed.
