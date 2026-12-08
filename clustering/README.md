# From detections to clusters: fixed threshold versus OS-CFAR

The [raw ADC showcase](../README.md) ends with one point per detected radar bin. Here we ask a different question: **when one car generates many returns, does DBSCAN group them into one report?**

## One car, two detectors

These replays use the same recording (`2019_05_09_cm1s003`), frames 65–85 inclusive, with no frames skipped. Only the detector changes: the fixed detector uses a 10 dB margin, while ordered-statistic CFAR uses a 10 dB offset above a local reference. Those numbers do **not** imply identical absolute thresholds or false-alarm rates. DBSCAN uses a 1.5 m neighborhood radius and a minimum of four detections, counting the point itself.

**Fixed threshold**

![Fixed-threshold detections and clusters in the vehicle sequence](car-fixed-clusters.gif)

**OS-CFAR**

![OS-CFAR detections and clusters in the same vehicle sequence](car-os-clusters.gif)

Watch the spacing between returns near the car. In these frames, the fixed-threshold detections form a more spatially connected group. With OS-CFAR, gaps separate patches of returns, and the same vehicle can receive multiple cluster IDs in one frame. To inspect the detector output before clustering, compare the [fixed-threshold range–Doppler replay](car-fixed-rd.gif) with the [OS-CFAR replay](car-os-rd.gif).

**Reading the plots:** Colored dots are detections assigned to a cluster; a diamond is the mean position of its members. Red crosses are annotated object centers, not inputs to DBSCAN. Cluster IDs are assigned anew in each frame: a color is not a track.

## What changes when the neighborhood grows?

In the second recording (`2019_04_30_mlms001`, frames 65–85), hold the OS-CFAR detections and minimum count fixed. Compare the same frame at two radii:

| 0.5 m neighborhood | 1.5 m neighborhood |
|---|---|
| ![OS-CFAR with a 0.5 m radius](mixed-os-050.gif) | ![Same OS-CFAR detections with a 1.5 m radius](mixed-os-150.gif) |

The radius controls a **local** neighbor test, not the maximum diameter of a cluster. Increasing it can reconnect patches from one object. It can also merge returns from different objects if a chain of sufficiently dense neighborhoods bridges the gap. Fewer clusters alone is therefore not evidence of better clustering.

For a detector comparison at the larger radius, see the [fixed-threshold clustering replay](mixed-fixed-150.gif) and its [range–Doppler overview](mixed-fixed-rd.gif). The observations here are qualitative and specific to the displayed scenes and settings; they do not establish which detector has better object recall.

Recordings, camera imagery and annotations: [Gao et al., Raw ADC Data of 77GHz MMWave Radar for Automotive Object Detection](https://doi.org/10.21227/xm40-jx59). Animations from the RadarNomad presentation *Clustering on Real Radar Measurements*.
