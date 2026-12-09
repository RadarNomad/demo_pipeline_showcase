# RadarNomad | From raw radar ADC to detections

MTD means **moving target detection**. In these replays it is a radial-speed filter applied *after* detection: bins near zero radial velocity are omitted from the moving-only display. It does not classify an object as stationary or moving; even a moving object can have little line-of-sight speed.

Two recordings, the same three views: camera image, radar detections in Cartesian coordinates, and range–Doppler power. Each blue point is a detected bin, not a tracked object.

![Cyclist and pedestrian sequence with synchronized camera, Cartesian detections and range–Doppler map](figures/sequence-replay.gif)

**Cyclist and pedestrians · 2019_04_30_mlms001 · frames 134–162, every fourth frame.** Compare the clusters of blue points with the annotated centers. The dashed lines on the power map mark label range, not measured object velocity.

![Car scene replay showing camera footage, moving-only radar returns and range–Doppler power](figures/car-sequence-replay.gif)

**Car scene · 2019_05_09_cm1s003 · frames 102–150, every sixth frame.** Watch frame 126: the camera and annotations provide scene context, while the point cloud shows only returns passing the radial-speed mask. An annotated car need not yield a moving return.

## One frame: 446 detections do not mean 446 objects

![Camera, Cartesian positions and two range–Doppler maps before and after the radial-speed mask](figures/simple-126.png)

**2019_05_09_cm1s003 · frame 126.** In this fixed-threshold example the speed mask leaves 42 of 446 bins. Compare the bright near-zero-Doppler ridge in the lower panels: the underlying power remains visible, but its detection markers disappear after filtering. Several surviving bins lie near one annotated car. A label with no nearby moving detection does not by itself prove a detector failure: low radial speed is not the same as low total speed.

![Cartesian positions of all 446 threshold crossings before radial-speed filtering, with annotated object centers](figures/all-detections-126.png)

**Same frame, no MTD:** All 446 threshold crossings are plotted, including zero- and low-Doppler returns. The moving-only cloud above keeps 42 bins with absolute radial speed greater than 0.2 m/s. Only the speed mask changes; the detector threshold and annotations are identical.

## A sequence: compare range, DoA (bearing angle) and the scene

![Camera, Cartesian point cloud and noncoherent range–Doppler map at frame 162](figures/sequence-162.png)

**2019_04_30_mlms001 · frame 162.** The 494 displayed bins should not be read as 494 independent objects. A cyclist and a person at different lateral positions can produce groups of detections at similar ranges. The dashed lines on the right indicate **annotated range only**; they do not supply a Doppler label or establish which object generated an individual return.

**Reading the plots:** radial velocity is the line-of-sight component; the approaching/receding sign convention has not been independently verified here. The dBFS display assumes unscaled signed 12-bit ADC codes, not a calibrated received-power measurement.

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

### Sensor context: where the angle information comes from

[![Gao dataset authors’ diagram of the physical and virtual antenna arrangement](https://raw.githubusercontent.com/Xiangyu-Gao/Raw_ADC_radar_dataset_for_automotive_object_detection/main/docs/mimo.png)](https://github.com/Xiangyu-Gao/Raw_ADC_radar_dataset_for_automotive_object_detection/blob/main/docs/mimo.png)

**Upstream illustration, not a pipeline result.** Array diagram by the [Gao dataset authors](https://github.com/Xiangyu-Gao/Raw_ADC_radar_dataset_for_automotive_object_detection). The complex samples from the transmit/receive pairs form the virtual array used to estimate DoA (bearing angle); the averaged power map alone does not retain those relative phases.

## Where post-processing begins

These are **raw detections after signal processing**, not raw ADC samples and not yet object trajectories. Continue to [From detections to clusters: fixed threshold versus OS-CFAR](clustering/README.md) for a comparison on the same recorded frames. Multi-target tracking is a separate next step. Two questions for that next stage: when do multiple reflections from one vehicle become duplicate reports, and when does a radial-speed mask remove the evidence needed to maintain a track? The replay shows why answering either question requires inspecting individual scans, not just an accumulated cloud.

## Data credit and source access

Recordings, camera imagery and annotations: Gao, Luo, Xing, Roy and Liu, [Raw ADC Data of 77GHz MMWave Radar for Automotive Object Detection (IEEE DataPort)](https://doi.org/10.21227/xm40-jx59). Related paper: [RAMP-CNN (IEEE Sensors Journal)](https://doi.org/10.1109/JSEN.2020.3036047). This showcase illustrates a conventional FFT/detection pipeline, not the paper’s neural network.

The processing implementation is maintained separately. This repository contains presentation material only; to request source access, contact RadarNomad through this repository.

## Authorship and AI assistance

The key concepts and code are designed and implemented by RadarNomad. AI tools assist with drafting and refining the explanatory content.
