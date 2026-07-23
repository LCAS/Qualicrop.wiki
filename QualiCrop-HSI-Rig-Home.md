---

# Laboratory Hyperspectral Imaging Platform

The University of Lincoln Hyperspectral Imaging Rig is a laboratory line-scan imaging platform developed for high-resolution acquisition of hyperspectral datasets for agricultural computer vision research. The platform combines a precision motorised scanning stage, a **Specim FX10e** hyperspectral line-scan camera, custom illumination modules and dedicated acquisition software into a single integrated imaging system.

The modular design allows controlled and repeatable hyperspectral image acquisition while providing flexibility for different sample sizes, illumination configurations and future hardware expansion. The platform has been used extensively for acquiring hyperspectral datasets supporting research in semantic segmentation, anomaly detection, spectral band selection and precision agriculture.

<p align="center">
<img src="https://github.com/LCAS/Qualicrop/blob/main/images/hsi_rig.png" width="600">
</p>

**Figure 1.** University of Lincoln laboratory hyperspectral imaging platform consisting of a precision motorised scanning stage, Specim FX10e line-scan hyperspectral camera, adjustable-height diffuser-mounted halogen illumination modules and dedicated acquisition software.

---

# System Overview

The imaging platform consists of four major subsystems:

- **Specim FX10e hyperspectral camera**, providing high-resolution visible and near-infrared line-scan imaging.
- **Motorised linear scanning stage**, enabling accurate and repeatable movement of the sample beneath the camera.
- **Diffused halogen illumination system**, providing stable and uniform illumination during image acquisition.
- **Custom acquisition and rig-control software**, integrating camera control, stage motion, calibration and hyperspectral image reconstruction within a single user interface.

Together, these components provide a complete laboratory imaging platform capable of generating calibrated hyperspectral image cubes suitable for advanced computer vision and machine learning research.

---

# Acquisition Software

A dedicated desktop application was developed specifically for the University of Lincoln hyperspectral imaging platform. The software provides an integrated interface for controlling both the **Specim FX10e hyperspectral camera** and the **motorised scanning stage**, allowing complete hyperspectral image acquisition from a single application.

To support both routine laboratory operation and system development, the software is organised into **two user modes**, each accessible through a dedicated tab.

<p align="center">
<img src="https://github.com/LCAS/Qualicrop/blob/main/images/screen1.png" width="400">
</p>

**Figure 2.** Main acquisition software interface showing the **Camera Connection** tab used for routine hyperspectral image acquisition.

---

## Camera Connection (Standard User)

The **Camera Connection** tab is designed for routine hyperspectral image acquisition and is intended for researchers who simply need to acquire datasets. It provides a streamlined interface exposing only the controls required during normal laboratory operation while hiding advanced hardware configuration.

The standard interface provides:

- Connection and disconnection of the Specim FX10e hyperspectral camera.
- Connection to the motorised scanning stage.
- Automatic stage homing before acquisition.
- Selection of the scan output directory.
- Calibration management.
- Reflectance mode selection.
- Exposure time adjustment.
- Frame-rate configuration.
- Spectral binning.
- Spatial binning.
- Capture mode selection.
- User-defined image line count.
- Start and stop acquisition controls.
- Continuous live image preview during scanning.
- Automatic saving of hyperspectral datasets and associated outputs.

These features enable complete hyperspectral image acquisition without requiring users to modify low-level system parameters.

---

## Rig Control (Advanced User)

The **Rig Control** tab is intended for experienced users responsible for configuring, calibrating and maintaining the imaging platform. This interface exposes lower-level rig parameters that are not required during routine acquisition but are essential during system development, maintenance and hardware integration.

Typical advanced functions include:

- Manual motion control of the scanning stage.
- Stage positioning and movement testing.
- Motion-controller diagnostics.
- Mechanical calibration.
- Communication testing with the rig controller.
- System configuration.
- Development and debugging utilities.

Separating routine acquisition from advanced rig configuration reduces the risk of accidental modification of critical system parameters while still providing complete control for hardware developers and system administrators.

---

## Calibration and Image Acquisition

The imaging platform incorporates a permanently mounted **dual-reference calibration panel** fixed to the translating stage. The calibration target contains two reference materials with nominal reflectance values of **90%** (white reference) and **5%** (dark reference), allowing fully automated radiometric calibration without requiring manual repositioning of calibration standards.

When the **Calibration** option is enabled, each acquisition session automatically performs a complete calibration sequence before scanning the sample. The rig first acquires the **white reference**, followed by the **dark reference**, after which sample acquisition begins automatically.

The platform combines both:

- **Intrinsic calibration**, using the factory calibration supplied with the Specim FX10e camera.
- **Extrinsic calibration**, using the white and dark reference images acquired immediately before each scan.

When operating in **Reflectance Mode**, the software additionally applies the **Empirical Line Method (ELM)** to convert radiance measurements into calibrated reflectance values.

All calibration images and associated metadata are automatically stored within the acquisition directory. Output folders are created automatically according to the regular-expression naming convention defined in the `settings.yaml` configuration file, ensuring a consistent directory structure across acquisition sessions.

---

## Acquisition Parameters

The acquisition software exposes the principal camera parameters while automatically synchronising stage motion with the selected acquisition settings.

The user can configure:

- Exposure time
- Number of scan lines
- Spectral binning
- Spatial binning
- Output directory
- Calibration mode
- Reflectance mode
- Raw data saving

The exposure time directly determines the acquisition speed. Once the exposure has been selected, the software automatically adjusts the translation speed of the motorised stage to maintain correct spatial sampling and prevent image distortion during line-scan imaging.

Spectral binning may be configured according to the desired spectral resolution.

| Spectral Binning | Number of Spectral Channels |
|-----------------:|----------------------------:|
| 1× | 448 |
| 2× | 224 |
| 4× | 112 |

For the adaptive spectral band selection research performed within the QualiCrop project, **1× spectral binning (448 spectral channels)** was selected to preserve the maximum available spectral information throughout optimisation.

---

## Live Acquisition and Data Storage

During acquisition, incoming hyperspectral lines are reconstructed continuously into a two-dimensional preview image, allowing the operator to monitor sample positioning, focus, illumination quality and image formation in real time. The display is updated **line-by-line** throughout the scan, with the total number of reconstructed lines specified by the user according to the required imaging area.

<p align="center">
<img src="https://github.com/LCAS/Qualicrop/blob/main/images/screen2.png" width="400">
</p>

**Figure 3.** Real-time line-by-line reconstruction of the hyperspectral image during acquisition.

After each scan is completed, the software automatically performs several post-processing operations.

For every hyperspectral cube, the software:

- Applies radiometric calibration using the acquired reference images.
- Applies Empirical Line Method (ELM) reflectance calibration when operating in Reflectance Mode.
- Stores the hyperspectral image using **Band Interleaved by Line (BIL)** encoding.
- Stores spectral values in **16-bit signed integer (Int16)** format.
- Saves all calibration files and acquisition metadata.
- Generates an RGB visualisation of the acquired scene.
- Computes the mean spectrum from a **10 × 10 pixel** region located at the image centre.
- Generates and saves the corresponding spectral profile as a PNG figure.
- Stores all outputs within the automatically created acquisition folder.

These automatically generated outputs provide immediate visual verification of acquisition quality together with a representative spectral signature for every sample, facilitating both quality assurance and subsequent hyperspectral analysis.

---

## Typical Acquisition Workflow

A standard imaging session consists of the following steps:

1. Launch the acquisition software.
2. Connect the Specim FX10e hyperspectral camera.
3. Connect the motorised scanning stage.
4. Home the scanning stage.
5. Select the output directory.
6. Configure exposure time, image size and spectral binning.
7. Enable calibration and reflectance mode if required.
8. Acquire automatic white and dark reference images.
9. Position the sample within the imaging area.
10. Start image acquisition.
11. Monitor the continuously reconstructed live preview.
12. Automatically generate calibrated hyperspectral cubes, RGB visualisations, calibration data and representative spectral plots.

The separation of **Camera Connection** and **Rig Control** provides a clear distinction between routine operation and advanced system configuration, allowing the platform to be used efficiently by both laboratory researchers and system developers while maintaining a consistent and repeatable acquisition workflow.