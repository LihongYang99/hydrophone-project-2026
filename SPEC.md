# Engineering and Research Specification

Version: 0.2 | Date: 2026-11-30 | Project: hydrophone-project-2026

## 1. Authority and scope

This repository defines an independent **30 L hydrophone experiment**, using the user's **RTX 5090 workstation** and already purchased **Digilent Pmod I2S2**. These explicit project choices supersede earlier ADC candidates for this experiment. This is separate from the 340 L Shrimp Trail monitoring project: Raspberry Pi, MQTT, Jetson, plumbing, and sensor selections from that project are not inherited requirements.

Read this file and [GOAL.md](GOAL.md) in full before engineering, purchasing, wiring, implementation, or interpretation of results. SPEC.md is the binding design; GOAL.md controls the current authorized work. Identify conflicts and obtain an explicit resolution before changing a binding decision. Do not silently substitute hardware, voltage, interface, pin assignment, or scientific endpoint.

Priorities, in order: scientific validity, electrical safety, data integrity, reliability, maintainability, modularity, expandability, and cost. Raw evidence takes precedence over a visually convincing dashboard or model output.

Decision statuses are `LOCKED`, `RECOMMENDED`, `OPTIONAL`, `VERIFY BEFORE PURCHASE`, `QUOTE REQUIRED`, and `REJECTED`. `LOCKED` requires a resolved decision and appropriate evidence; ownership alone does not establish compatibility. Verification is recorded separately as manufacturer-documented, bench-verified, or `NOT VERIFIED`.

The independent 30 L scope and RTX 5090 compute choice are `LOCKED` user requirements. Pmod I2S2 is the required purchased ADC; its substitution requires user approval. The assembled electrical chain remains `NOT VERIFIED` until commissioning. No new purchase is authorized by this document.

**Real-time acquisition, real-time analysis and live browser display using the purchased H3dX6, ART USB Dual Pre, Pmod I2S2 and ESP32-S3, with the RTX 5090 workstation, are mandatory user requirements (confirmed 2026-11-30).** Offline analysis alone does not satisfy this project. This requirement fixes the intended workflow, not untested electrical compatibility or achieved performance.

## 2. Scientific purpose and boundaries

The experiment studies the reliability of acoustic shrimp-feeding recognition under aeration noise. It evaluates whether masking increases missed feeding, which processing routes preserve useful signals, and when a frozen model can provide timely decisions or abstain. Dissolved oxygen (DO) and temperature are exploratory additional predictors.

The initial protocol follows the supplied proposal, **Mapping Reliability Limits for Acoustic Shrimp Feeding Monitoring under Aeration Noise**. It is a planned experiment, not evidence that the system works. The source file is `Mapping_Reliability_Limits.pdf`, SHA-256:

`2331f303f34828626d296ce0c3fb05ea83b7d1a497e485ac7617432d2ffff5f5`

The proposal's PCM1808EVM candidate is superseded by the purchased Pmod I2S2. Its passive-hydrophone conditioning option is not the selected H3dX6/ART chain. Administrative grant conditions are not engineering authorization.

- One nominal 30 L tank; approximately eight Pacific white shrimp (*Litopenaeus vannamei*), subject to husbandry approval and pilot feasibility.
- Actual operating water volume, dimensions, shape, depth, salinity target, biomass, and safe airflow limits must be measured or specified before live trials. They are currently `NOT VERIFIED`.
- Feeding is manual. Low acoustic activity is not proof of satiety. Automated feeding or other animal-control actuation is outside scope.
- One tank does not establish generalization to other tanks, farms, or populations. Feed savings, nitrogen reduction, growth, and survival benefits are not endpoints established by this design.
- No COMSOL geometry or analytical hydrophone model is accepted as a calibrated model of this tank or H3dX6. Simulation requires a separate, validated geometry and boundary-condition specification.

## 3. Hardware inventory and evidence

| Component | Project role and selection | Verification / decision status |
| --- | --- | --- |
| Aquarian H3dX6 | Purchased hydrophone; model confirmed by the supplied label | Manufacturer documentation identified; individual calibration and assembled response `NOT VERIFIED` |
| ART USB Dual Pre, USBDUALPREPS / B&H ARUSBDP | Purchased phantom supply and analog preamplifier | `RECOMMENDED` in selected chain; gain, routing, noise and headroom require bench verification |
| Digilent Pmod I2S2 | Purchased, required ADC board; uses CS5343 | Documented I2S ADC capability; physical board revision and full chain `NOT VERIFIED` |
| ESP32-S3 “Dev Module” | User-reported acquisition node | Exact board, revision, flash, PSRAM, regulator capacity and exposed pins `NOT VERIFIED` |
| RTX 5090 workstation | User-selected storage, analysis and GPU host | Compute selection `LOCKED`; OS, storage, drivers and framework environment `NOT VERIFIED` |
| Camera and DO/temperature instruments | Planned video labels and environmental measurements | Models, availability, interfaces, calibration and synchronization `NOT VERIFIED` |
| ART external supply | Selected power approach: independent 12 V DC supply | ART accessory 1001600104 is `RECOMMENDED`; purchase/label inspection pending; generic adapters `VERIFY BEFORE PURCHASE` |

The hydrophone produces an analog signal. The ART supplies phantom power and amplifies it. The Pmod digitizes the analog audio. The ESP32 transports samples. The workstation stores evidence and runs processing; the GPU does not replace the ADC or supply phantom power.

## 4. Selected system architecture

```text
30 L tank
  -> H3dX6 analog output
  -> ART USB Dual Pre analog preamplifier
  -> Pmod I2S2 ADC
  -> ESP32-S3 I2S capture
  -> local Wi-Fi
  -> RTX 5090 workstation: continuous reception
                         |-> raw storage + QC
                         |-> live analysis / frozen inference -> browser dashboard
                         |-> live waveform + stream status ---> browser dashboard

Camera --------------------> synchronized video / independent labels
DO + temperature ----------> timestamped measurements (interface pending)
```

Operate on a local network without requiring internet service. The workstation's receiver and storage must continue independently of GPU inference; isolate inference queues and bound their memory. Missing or stale model output must not stop recording. A local dashboard is planned, not yet implemented.

The provisional transport is framed binary audio with explicit metadata. Protocol and buffering are to be selected through a documented benchmark; do not assume reliable 96 kHz streaming from Wi-Fi connectivity alone. MQTT is optional for telemetry, not a requirement for raw audio. Raspberry Pi and Jetson are not required intermediaries.

### Mandatory real-time behavior

1. **Continuous acquisition:** capture audio through the selected ART/Pmod/ESP32 chain and transmit successive sample blocks during the session. Do not make a completed WAV file, manual upload, or session end a prerequisite for analysis or display.
2. **Concurrent preservation and analysis:** save unprocessed received samples while the workstation computes live signal levels and spectra. Add feeding recognition with confidence and abstention when a validated model is available. Until then, identify feeding recognition as unavailable; basic acoustic measurements are not validated feeding decisions.
3. **Live browser display:** update the waveform, spectrum/spectrogram, available analysis results and stream health during acquisition without manual page reloads. Show source timestamps, result age, QC, gaps and connection/analysis state. Missing, stale or unavailable results must not appear as current measurements or as “no feeding.”
4. **Bounded processing:** operate on incoming blocks and bounded analysis windows; log queue delay and overload. Separate capture/recording from inference and rendering so slow analysis cannot silently stop acquisition or accumulate an unbounded backlog. Online processing may use only samples available at the decision time; any look-ahead counts toward latency.
5. **Measured timing:** distinguish acquisition block duration, analysis window/hop, browser refresh interval and sample-to-display latency. The existing feeding-analysis target remains five-second windows and total-delay P95 at most 10 seconds, measured from the window's first sample to its result in the browser (Section 8). Choose and record block/hop/refresh settings during commissioning. No subsecond or 20 ms end-to-end guarantee is implied. Timing performance remains `NOT VERIFIED`.
6. **Honest recovery:** after a connection loss, retain original timing and mark recovered data as delayed/backfilled. Local recording and later processing protect evidence but do not satisfy live operation during an outage. Offline model training, comparative benchmarks and replay remain supplementary workflows; they cannot substitute for the required live path.

Implement and verify this workflow on the selected hardware. A move to Jetson, a replacement ADC or a different USB-audio architecture is a separate design change requiring an explicit decision, not an assumed consequence of requiring real-time operation.

## 5. Electrical and signal boundaries

### Analog path

The selected connection is the H3dX6 factory XLR plug into ART channel 1 / left XLR input; ART headphone output into the Pmod blue J3 line input using a 3.5 mm stereo TRS male-to-male cable. Set the ART monitor mix toward PREAMP for standalone operation. ART's documented USB audio mode is 16-bit at 44.1/48 kHz and is not used in this Pmod capture path. Its specified analog frequency response is 20 Hz–20 kHz, so higher sampling does not establish a wider validated acoustic band. [A2]

H3dX incorporates signal conditioning and uses phantom power; it is not the passive H3n. Preserve its factory wiring and use the H3dX section of the family manual. Do not add a passive-hydrophone preamp by analogy. [A1]

Begin with low gain/output, connect with phantom power disabled, and enable phantom only after checking the wiring. Measure noise, clipping and usable gain through the actual assembly. The ART can overdrive the ADC; nominal connector compatibility is not proof of safe headroom. Keep the analog output setting fixed during each recording and log all changes. One hydrophone is one acoustic channel, even if the ADC captures two channels. Verify channel routing before discarding any channel.

### Power

The ART manual accepts a 7.5–12 V AC/DC external supply rated at least 150 mA and supports 48 V phantom power. The selected approach here is 12 V DC. ART/Yorkville lists accessory 1001600104 as a 12 V DC, 150 mA supply for USB Dual Pre. [A2, A3]

The generic barrel plug dimensions and polarity are **NOT VERIFIED against manufacturer evidence**. Do not approve a generic adapter from a remembered plug size, a dealer photograph, or voltage alone. Verify the actual unit label, manufacturer guidance, connector fit and polarity before energizing. The supply is not yet recorded as purchased.

Use 3.3 V for the Pmod/ESP32 digital interface. Confirm the exact ESP32 board's supply path and current budget before powering the Pmod from it. Never connect ART supply voltage or phantom power to the Pmod input header or ESP32 GPIO. Keep power domains and signal grounds explicit; this analog connection is not galvanically isolated.

### I2S interface: provisional assembly

Pmod I2S2 documentation identifies the ADC-side J1 connections below and a master/slave selection jumper. Use JP1 SLV for the proposed ESP32-master arrangement, changing jumpers only with power removed. J1 pins 1–6 serve the DAC side and are not needed here. Check the actual revision and pin-1 marking before wiring. [A4, A5]

| Pmod J1 pin | Signal | Direction in this design | Earlier proposed ESP32 assignment |
| --- | --- | --- | --- |
| 7 | MCLK | ESP32 to Pmod | GPIO4 — `NOT VERIFIED` on owned board |
| 8 | LRCK / word select | ESP32 to Pmod | GPIO6 — `NOT VERIFIED` on owned board |
| 9 | SCLK / bit clock | ESP32 to Pmod | GPIO5 — `NOT VERIFIED` on owned board |
| 10 | SDOUT | Pmod to ESP32 | GPIO7 — `NOT VERIFIED` on owned board |
| 11 | GND | Common signal reference | GND |
| 12 | VCC | Regulated board supply | 3.3 V; regulator budget pending |

This table preserves the earlier proposed mapping; it is **not an approved assembly drawing**. Verify the owned ESP32 PCB, pin availability, peripherals and header orientation before adopting it. The ESP32-S3 I2S peripheral supports master reception, but that does not validate a particular development board or firmware configuration. [A7]

Keep the ART, ADC, ESP32, connectors and mains equipment dry, protected from splashes, condensation and salt aerosol. Provide strain relief and drip management. Only the intended hydrophone wet end and cable enter the water. Follow Aquarian's fresh-water rinse and drying guidance; no unverified enclosure/IP or long-term salinity rating is assumed. [A1]

## 6. Acquisition target and commissioning

The research target is **96 kHz, 24 valid audio bits**. This is `NOT VERIFIED` end to end. A 48 kHz mode is a bench-debugging stage, not a silent replacement for the study target. Any change to the study sample rate requires a recorded protocol revision before formal collection.

The CS5343 supports I2S output and a 96 kHz slave-mode configuration. The proposed clocks use two 32-bit slots, with 24 valid bits per channel: [A6]

| Mode | LRCK | BCLK = 64 × fs | MCLK = 256 × fs |
| --- | --- | --- | --- |
| Initial bench mode | 48 kHz | 3.072 MHz | 12.288 MHz |
| Research target | 96 kHz | 6.144 MHz | 24.576 MHz |

Measure clocks and verify the I2S one-bit delay, channel order, sign extension, alignment, byte order and sample packing using known signals. Clock calculations and a datasheet-supported ratio do not demonstrate successful ESP32 capture. A 24-bit word does not imply 24 effective bits of precision. Determine usable analog bandwidth and noise experimentally; do not claim calibrated sound pressure from uncalibrated digital counts.

At 96 kHz, two packed 24-bit channels require 576,000 bytes/s (4.608 Mbit/s), approximately 1.037 GB per 30 minutes. Two 32-bit containers require 768,000 bytes/s (6.144 Mbit/s), approximately 1.382 GB per 30 minutes. These are decimal payload figures excluding transport, video, metadata, copies and storage overhead. Budget additional throughput and storage accordingly.

Before formal collection, pass three 30-minute trials at the chosen research configuration:

1. No undocumented clipping, channel swaps, format errors, resets or unexplained gaps; publish the level/clock/packing test evidence.
2. Missing samples at most 0.1% in **each** trial, measured against the expected sample timeline, including outage intervals. Report burst lengths and locations as well as the fraction. Do not hide losses by excluding disconnected time.
3. Measured audio/video synchronization error below 0.1 seconds across each trial, including drift, using identifiable synchronization events.
4. Raw files and metadata survive Wi-Fi interruption, reconnect, node reboot and receiver restart with explicit gaps and identities. Perform fault tests separately; document recovery and maximum observed losses.
5. Recording remains stable during GPU processing and dashboard use. Record throughput, queue occupancy, disk behavior and clock quality.
6. During each trial, demonstrate simultaneous raw recording, live signal-level/spectral analysis and automatic browser updates from the incoming hardware stream. Trace displayed results to their source sample indices/timestamps, measure latency, and verify that interruption/overload produces visible stale or unavailable states. Playback of a completed file does not pass this gate. Validated feeding recognition has the additional prospective acceptance criteria in Section 8.

If streaming cannot satisfy these gates, the real-time milestone and formal collection are blocked until the live path meets the requirements or an explicit protocol/design revision is approved. A validated local-recording fallback may protect raw data, but cannot replace the mandatory live analysis and browser display. No microSD hardware or fallback implementation is assumed to exist.

## 7. Data integrity and provenance

Preserve received raw audio before denoising, normalization or inference. Derived signals must be separate artifacts. Never replace invalid or absent measurements with zero. Gaps remain explicit; any display interpolation must be labeled and excluded from raw evidence.

Every scalar measurement must contain UTC sample timestamp, receiver UTC timestamp where practical, tank ID, node ID, sensor ID, parameter, value, unit, QC flags and sequence number. Unsynchronized UTC must be marked unavailable or uncertain rather than invented.

Audio records must additionally identify session, stream, boot ID, channel mapping, sample rate, valid-bit/container format, first-sample index, sample count, frame/chunk sequence, time anchor, clock quality, gain/settings and firmware revision. Sample timestamps derive from the capture clock and recorded timing anchors, with measured drift/uncertainty; network arrival time is not sample time. Preserve monotonic timing when UTC synchronization is unavailable. Reboots start a new identity rather than silently resetting a sequence inside one stream.

Detect duplicate, missing, reordered and truncated chunks. Verify file length, expected sample count and a cryptographic hash after storage. Retain original chunks and a gap manifest if a continuous file cannot represent discontinuities faithfully. Track clipping, clock uncertainty, capture overrun, transport loss, calibration status and environmental sensor faults without collapsing their meanings into one unexplained validity bit.

Maintain a versioned session manifest containing tank conditions, actual airflow, feed delivery, animal count/biomass, hydrophone position, water depth/salinity, device settings, calibration evidence, source files, synchronization checks and operator notes. Labels and derivatives must retain source offsets, annotator/model provenance, uncertainty and version history.

Raw audio/video, large datasets and model checkpoints belong in managed storage with checksums and a tested independent backup, not ordinary Git commits. Git stores code, protocols, schemas, configuration examples and manifests without secrets. Do not publish private footage, credentials or datasets as an incidental result of developing this public repository.

## 8. Planned experimental protocol

The following is the proposal-derived baseline. Freeze numerical settings, randomization seeds, eligibility/exclusion rules and analysis code before evaluating held-out data; document any deviations.

### Sessions and video reference

- Measure five airflow settings without animals; select three safe live-trial levels with husbandry oversight. Airflow values are not yet specified.
- Plan 40 recording dates and 120 sessions over eight weeks. Each session lasts 30 minutes: five minutes before feeding and 25 minutes afterward. Balance airflow order, maintain the normal daily ration, and log environmental and placement changes.
- Use five-second labels: F = visible pellet handling with oral movements for at least two seconds; N = all shrimp observable without feeding; U = unscoreable/uncertain. Concurrent shrimp activity is counted once per window. Retain U.
- Pilot gates: at least 60% scoreable windows and at least 80% per-class annotation agreement. Freeze the exact agreement estimator and adjudication procedure before applying these gates.
- Start with 360 manually labeled clips from six training dates and at most 120 additional reviews. Candidate video weak labels require confidence and visibility gates, provenance and lower training weight.
- Freeze the video model/gates before a blinded audit of 120 candidates, 60 per predicted class, spanning dates and airflows. Require at least 95% observed confirmation per class and no U accepted as F/N. A failed class cannot supply weak labels. This operational gate is not a guaranteed population accuracy. Include a human-only-label sensitivity analysis.

### Splits, masking and processing

- Split by date: 20 training, eight validation and 12 test dates. Each tested airflow has 12 test dates. Keep source recordings, noise files, templates and all their derivatives in the same partition. Never split correlated windows randomly across partitions.
- Pair each original recording with three added-noise versions carrying the same behavioral labels. Provisional added-noise levels are −6, 0 and +6 dB relative to reference-recording energy, not true feeding-event SNR. Use independent equipment noise and common scaling to prevent clipping; preserve the original raw recordings.
- Compare four routes: raw audio; bandpass plus spectral subtraction; compact deterministic U-Net; diffusion. Use common partitions, evaluation bands, classifier design and threshold-selection rules, with matched tuning budgets for learned methods, repeated seeds and learning curves. A small Transformer may be a development candidate within the deterministic route, selected before testing.
- Assess known transient insertions in independent noise for retention, timing, peak amplitude, energy and duration across strength strata, with matching rules fixed in advance. Equipment-only recordings assess false feeding-like events and decisions. Extra peaks alone do not prove hallucination; these controls do not establish clean biological ground truth. Video cannot label millisecond acoustic clicks.

### Independent evaluation and reliability

For every validation, test and prospective session, randomly select four of the 25 fixed one-minute postfeeding blocks without replacement **before predictions**. Humans label every five-second window in those blocks, blinded to audio, water quality and model output. Independently double-annotate 20%. Record selection seeds, U counts, class counts and adjudication outcomes.

Use the same scoreable sampled windows for pooled recall and postfeeding specificity. Resample paired whole dates, retaining dates with zero examples of a class; include an adjacent-date sensitivity analysis. Windows and shrimp in one tank are not independent biological replicates.

The primary masking contrast is raw-audio missed feeding at the highest prespecified added-noise level versus the original. A positive lower 95% confidence bound supports the prespecified masking hypothesis.

For a tested condition, a reliability claim requires at least 100 human-labeled windows per class across at least eight test dates per airflow, plus lower 95% bounds of recall at least 80% and specificity at least 90%. If either upper 95% bound is below its target, classify failure. Insufficient coverage, degenerate estimates and intermediate results are inconclusive. These are pointwise claims for tested conditions, not simultaneous certification or a continuous safe operating envelope.

Report error versus decision coverage and abstention. Image information, feeding schedules and clock time are excluded from recognition features. Video is a reference-label source; timestamps support synchronization and logging. Compare audio-only, DO/temperature-only and combined models on common samples for the exploratory environmental analysis. Improvements may reflect context rather than physiology.

### Prospective operation

Freeze all model parameters, thresholds and preprocessing before 12 prospective sessions on six later dates, four sessions per airflow. Use five-second windows. The target is at least 80% decision coverage and total-delay P95 at most 10 seconds. Define total delay as capture of the window's first sample through decision availability in the dashboard; record component timings and include buffering/transfer/inference/rendering. Target compliance is `NOT VERIFIED`.

Log gaps, latency and coverage over the complete stream. Estimate class errors and class-specific coverage only where human reference labels exist; do not invent labels elsewhere. Methods that miss the latency target remain offline analyses; the required live recognition path must still have a validated method meeting the timing and coverage targets. If none qualifies, report the real-time recognition milestone as unmet rather than substituting post-session analysis. Prospective results are not training data for the frozen evaluation.

## 9. Open items and change control

Before assembly: identify ESP32 and Pmod revisions; verify GPIO allocation, grounding, regulator capacity and ART adapter; measure analog headroom and clocks. Before pilot collection: confirm camera/DO/temperature instruments, tank conditions, airflow safety, synchronization, storage/backup and recovery. Before model development: pin the workstation driver/framework environment and dataset manifests. Before test access: freeze analysis and reliability rules.

Record changes with the reason, evidence, affected files/data and user decision where required. Never relabel a proposed value as a measurement. Bench records must identify date, actual hardware, firmware, instruments, method and observed results.

## 10. Manufacturer evidence

Reviewed 2026-11-30. These sources establish documented component behavior, not bench acceptance. Verify the physical revision before applying a pinout.

- **A1 — Aquarian H3 family manual, H3dX section (printed pages 3–4):** [Manufacturer PDF](https://cdn.shopify.com/s/files/1/0825/2155/5179/files/H3_manual.pdf). The supplied H3dX quick-start URL redirects to this family manual; do not confuse the H3n section with H3dX.
- **A2 — ART USB Dual Pre manual:** [Manufacturer PDF](https://artproaudio.com/imgs/file/Manuals/om-USBDP-PS.pdf). Connections, standalone monitoring, power and specifications.
- **A3 — ART/Yorkville accessory catalog:** [Manufacturer PDF, August 2020](https://www.yorkville.com/images/pricelist/pl_yorkville_usa_august_2020.pdf). Identifies 1001600104 compatibility; this historical catalog is not a current price or stock quote and does not resolve generic plug polarity/dimensions.
- **A4 — Digilent Pmod I2S2 Reference Manual, Revision A:** [Manufacturer-authored manual hosted by DigiKey](https://mm.digikey.com/Volume0/opasdata/d220001/medias/docus/930/Pmod_I2S2_RM_Web.pdf).
- **A5 — Digilent Pmod I2S2 schematic, Rev A.0:** [Manufacturer schematic](https://digilent.com/reference/_media/reference/pmod/pmodi2s2/pmodi2s2_sch.pdf).
- **A6 — Cirrus Logic CS5343/CS5344, DS687F5:** [Manufacturer datasheet](https://statics.cirrus.com/pubs/proDatasheet/CS5343-44_F5.pdf), including slave-mode clock ratios in Table 2.
- **A7 — Espressif ESP32-S3 I2S driver:** [Official ESP-IDF documentation](https://docs.espressif.com/projects/esp-idf/en/stable/esp32s3/api-reference/peripherals/i2s.html). Pin the tested SDK release during implementation; the stable documentation URL can change.
