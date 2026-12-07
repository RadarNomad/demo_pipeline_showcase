# RadarNomad | From raw radar ADC to detections

What does a threshold crossing actually tell us about the scene? These two views follow real 77 GHz automotive radar measurements from complex ADC samples to detected range–Doppler bins and then to estimated positions. The camera and object annotations are visual references, not inputs to detection.

## How a radar frame becomes a point cloud

```mermaid
flowchart TD
    A["Complex ADC samples · 2 TX × 4 RX"] --> B["Range FFT across samples<br/>Doppler FFT across chirps"]
    B --> C["Complex range–Doppler data per channel"]
    C --> D["Average channel powers<br/>NCI range–Doppler map"]
    D --> E["Fixed threshold or CFAR<br/>Detected range and Doppler bin indices"]
    C -->|"complex antenna values"| F["Gather the virtual-array snapshot<br/>at each detected bin"]
    E -->|"bin indices"| F
    F --> G["Angle FFT → peak DoA (bearing angle)"]
    G --> H["Range + DoA (bearing angle) → forward and lateral position"]
    E -->|"radial velocity"| I["Display all detections or apply a radial-speed cut"]
    H --> I
    I --> J["Cartesian point cloud for this frame"]
```

The two branches serve different purposes: **power tells us which bins crossed the threshold; relative phase across antennas lets us estimate DoA (bearing angle).** Camera frames and available annotations are overlaid for comparison, not used by the detector. The output is a set of detections, not one track per object.

| Demo | Question | What the reader sees |
|---|---|---|
| **demo_pipeline_simple** — one frame | Which peaks crossed the threshold, and which survived the speed mask? | Inspect ADC and range–Doppler diagnostics for a frozen scene; compare all crossings with moving-only detections. |
| **demo_pipeline_sequence** — sequence showcase | Do the returns persist or move across successive scans? | Replay the camera, Cartesian detections and optionally the range–Doppler map on fixed axes. Every point is still a per-scan detection, not a track. |

## One frame: 446 detections do not mean 446 objects

![Camera, Cartesian positions and two range–Doppler maps before and after the radial-speed mask](figures/simple-126.png)

**2019_05_09_cm1s003 · frame 126.** In this fixed-threshold example the speed mask leaves 42 of 446 bins. Compare the bright near-zero-Doppler ridge in the lower panels: the underlying power remains visible, but its detection markers disappear after filtering. Several surviving bins lie near one annotated car. A label with no nearby moving detection does not by itself prove a detector failure: low radial speed is not the same as low total speed.

## A sequence: compare range, DoA (bearing angle) and the scene

![Camera, Cartesian point cloud and noncoherent range–Doppler map at frame 162](figures/sequence-162.png)

**2019_04_30_mlms001 · frame 162.** The 494 displayed bins should not be read as 494 independent objects. A cyclist and a person at different lateral positions can produce groups of detections at similar ranges. The dashed lines on the right indicate **annotated range only**; they do not supply a Doppler label or establish which object generated an individual return.

![Short sequence replay with the frame ID, camera, point cloud and range–Doppler power](figures/sequence-replay.gif)

**Reading the plots:** radial velocity is the line-of-sight component; the approaching/receding sign convention has not been independently verified here. The dBFS display assumes unscaled signed 12-bit ADC codes, not a calibrated received-power measurement.

## Where post-processing begins

These are **raw detections after signal processing**, not raw ADC samples and not yet object trajectories. Clustering and multi-target tracking will follow. Two questions for that next stage: when do multiple reflections from one vehicle become duplicate reports, and when does a radial-speed mask remove the evidence needed to maintain a track? The replay shows why answering either question requires inspecting individual scans, not just an accumulated cloud.

## Data credit and source access

Recordings, camera imagery and annotations: Gao, Luo, Xing, Roy and Liu, [Raw ADC Data of 77GHz MMWave Radar for Automotive Object Detection (IEEE DataPort)](https://doi.org/10.21227/xm40-jx59). Related paper: [RAMP-CNN (IEEE Sensors Journal)](https://doi.org/10.1109/JSEN.2020.3036047). This showcase illustrates a conventional FFT/detection pipeline, not the paper’s neural network.

The processing implementation is maintained separately. This repository contains presentation material only; to request source access, contact RadarNomad through this repository.
