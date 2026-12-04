<h1 align="center">Real-World Dual-Pixel Raindrop Removal</h1>

<p align="center">
  <strong>A New Benchmark and Degradation-Adaptive RWKV Baseline</strong><br>
  Hao Yang · Ruikun Zhang · Liyuan Pan<br>
  <em>NeurIPS 2026</em>
</p>

<div align="center">

[Paper](https://nips.cc/virtual/2026/loc/sydney/poster/154736) &nbsp;·&nbsp; [DNDP dataset](https://www.alipan.com/t/4BjYlsL1I19BvX3CywPR) &nbsp;·&nbsp; [Results](#benchmark-results)

</div>

![Daylight and nighttime DNDP scenes. Each pair shows the rainy input on the left and the DRWKV restoration on the right.](assets/dndp-teaser.jpg)

Raindrops shift between the two views of a dual-pixel sensor, while in-focus background edges stay aligned. **DRWKV** uses that shift to locate drops and recover the details they obscure. **DNDP** provides 6,800 real, full-color samples for training and evaluating this task in daylight and at night.

## DNDP dataset

Each sample pairs rainy left and right views with a clean reference of the same scene. We kept a Canon 5D Mark IV fixed on a tripod and varied the spray pattern and glass-to-lens distance to capture drops of different sizes and shapes.

| Training | Test | Daytime test | Nighttime test |
| ---: | ---: | ---: | ---: |
| **5,500** | **1,300** | 718 | 582 |

![Four DNDP scenes, with rainy inputs in the top row and matching clean references below.](assets/dndp-examples.jpg)

## How DRWKV works

DRWKV estimates a raindrop map from the left and right views. The map guides three operations during restoration.

- **Input weighting** adjusts how much each location contributes to the recurrent state.
- **Memory retention** slows decay where drops obscure the scene, so surrounding context stays available for reconstruction.
- **Feature fusion** blends restored features with the original features to preserve detail in clear regions.

Horizontal and vertical scans give the model access to the whole image in linear time with respect to the number of image tokens.

## Benchmark results

On the DNDP test set, DRWKV reaches **25.64 dB** overall PSNR, a **1.09 dB** gain over MambaIRv2, the next-best method on this metric.

| Method | Day PSNR (dB) ↑ | Night PSNR (dB) ↑ | Overall PSNR (dB) ↑ | Overall SSIM ↑ |
| :--- | ---: | ---: | ---: | ---: |
| **DRWKV** | **25.85** | **25.36** | **25.64** | **0.8480** |
| MambaIRv2 | 24.60 | 24.49 | 24.55 | 0.8212 |
| DPRRN | 24.93 | 23.59 | 24.36 | 0.8300 |

<details>
<summary><strong>View side-by-side comparisons with three baselines</strong></summary>

![Three DNDP scenes compared across the rainy input, clean reference, Restormer, MambaIRv2, DPRRN, and DRWKV.](assets/dndp-comparison.jpg)

The second column shows the clean reference (GT), and the rightmost column shows DRWKV (Ours).

</details>
