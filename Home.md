<table>
<tr>
<td width="65%">

# QualiCrop

**University of Lincoln – Hyperspectral Imaging for Intelligent Tomato Inspection**

QualiCrop is a research project led by the **University of Lincoln** that investigates hyperspectral imaging and deep learning for automated tomato quality assessment. The project bridges laboratory hyperspectral imaging research with practical industrial multispectral imaging by combining data acquisition, annotation, spectral band selection, anomaly detection and semantic segmentation within a unified research framework.

</td>

<td width="35%" align="right">

<img src="images/qualicrop_logo.png" width="320">

</td>
</tr>
</table>

---

<p align="center">
<img src="images/qualicrop_overview.png" width="1000">
</p>

**Figure 1.** Overall QualiCrop workflow showing laboratory hyperspectral acquisition, dataset development, annotation, spectral band selection, deep learning model development and deployment of compact multispectral imaging systems for industrial tomato inspection.

<p align="center">
  <img src="images/qualicrop_overview.png" alt="QualiCrop workflow" width="1000"/>
</p>

**Figure 1.** Overview of the QualiCrop project, illustrating the complete workflow from laboratory hyperspectral image acquisition through dataset development, spectral band selection, deep learning model development, and deployment of compact multispectral imaging systems for industrial tomato inspection. :contentReference[oaicite:0]{index=0}

---

## Project Overview

**QualiCrop** is a research project led by the **University of Lincoln** that investigates the use of hyperspectral imaging and deep learning for automated tomato quality assessment. The project aims to bridge laboratory hyperspectral imaging research with practical industrial multispectral imaging by identifying compact spectral configurations capable of delivering hyperspectral-level performance while substantially reducing acquisition complexity and computational cost.

The project encompasses the complete research pipeline, beginning with controlled laboratory hyperspectral image acquisition and extending to industrial deployment scenarios. Research activities include the development of a laboratory-grade hyperspectral imaging platform, large-scale hyperspectral data acquisition, manual annotation and dataset curation, spectral band selection, anomaly detection, semantic segmentation, and the evaluation of compact multispectral imaging systems for conveyor-based quality inspection.

The University of Lincoln is responsible for:

- Development of the laboratory hyperspectral imaging platform.
- Collection of hyperspectral tomato datasets under controlled laboratory conditions.
- Image annotation and quality-controlled dataset curation.
- Research on differentiable spectral band selection methods.
- Research on hyperspectral anomaly detection.
- Research on semantic multiclass classification.
- Development and evaluation of both 1D and 3D residual neural network architectures.
- Translation of laboratory hyperspectral research towards deployable multispectral imaging systems for industrial quality inspection.

The primary objective of QualiCrop is to determine the minimum number of spectral bands required to maintain high classification and anomaly detection performance while enabling the design of compact and cost-effective multispectral cameras. Current research focuses on both **classification-aware** and **reconstruction-aware** spectral band selection, together with semantic segmentation, instance-wise anomaly detection and pixel-wise anomaly localisation.

---

# Dataset

The QualiCrop dataset was designed to capture biological variability together with variations in acquisition conditions across multiple imaging sessions. The primary vine tomato dataset consists of **294 tomatoes** collected during Sessions 1, 2 and 4 using the University of Lincoln laboratory hyperspectral imaging system. The dataset contains both healthy and anomalous tomatoes and includes naturally occurring as well as manually introduced defects. Separate supervised, unsupervised and independent test subsets were prepared to support representation learning, semantic segmentation and anomaly detection experiments. These subsets represent experimental partitions and therefore should **not** be interpreted as mutually exclusive sample counts. :contentReference[oaicite:1]{index=1}

Sessions 5 and 6 extended the collection to additional tomato varieties and acquisition conditions. These sessions include healthy and anomalous tomatoes obtained from multiple suppliers and geographical origins, increasing both biological diversity and environmental variability. Approximately **450 tomatoes** were collected during these two sessions, bringing the overall QualiCrop collection to approximately **750 tomatoes** across all acquisition campaigns. :contentReference[oaicite:2]{index=2}

---

## Main Vine Tomato Dataset

| Data category | Sub-category | Samples | Description |
|---|---|---:|---|
| **Acquisition** | Session 1 | 102 | Initial acquisition under standard laboratory conditions |
|  | Session 2 | 57 | Second acquisition session |
|  | Session 4 | 135 | Extended acquisition session |
| **Training/Test datasets** | Unsupervised training | 102 | Used for self-supervised representation learning |
|  | Supervised training | 84 | Used for supervised model training |
|  | Test Dataset 1 | 80 | Independent evaluation dataset |
|  | Test Dataset 2 | 98 | Additional independent evaluation dataset |
| **Tomato health** | Healthy | 163 | Healthy tomatoes |
|  | Anomalous | 131 | Tomatoes containing defects |
| **Anomaly types** | Natural | 95 | Naturally occurring defects |
|  | Manually induced | 36 | Artificially introduced defects |

*Source: Main project manuscript, Table 1 (page 9).* :contentReference[oaicite:3]{index=3}

---

## Sessions 5 and 6 Acquisition Summary

| Attribute | Session 5 | Session 6 |
|---|---|---|
| **Source** | APS Growers, Tesco | APS Growers, British and Moroccan suppliers |
| **Acquisition date** | 08 May 2026 | 18 June 2026 |
| **Harvest date** | — | British: 16 June 2026<br>Moroccan: 27 May 2026 |
| **Tomato varieties** | Piccolo, Ronvine NL | Salad tomatoes |
| **Condition** | Healthy | Healthy and anomalous |
| **Images acquired** | 46 (top and bottom views) | 126 (top and bottom views) |
| **Approximate tomatoes** | 220 | 233 |

The presentation reports approximately **450 tomatoes** across Sessions 5 and 6 and approximately **750 tomatoes** across the complete QualiCrop acquisition programme. :contentReference[oaicite:4]{index=4}

---

## Research Scope

The QualiCrop project currently supports research in:

- Hyperspectral imaging for agricultural inspection.
- Spectral band selection.
- Compact multispectral camera design.
- Semantic segmentation.
- Pixel-wise anomaly localisation.
- Instance-wise anomaly detection.
- 1D residual neural networks.
- 3D residual neural networks.
- Explainable spectral analysis.
- Industrial deployment of hyperspectral technologies.

The dataset continues to evolve as new acquisition sessions, tomato varieties and annotation tasks are incorporated into the project.
