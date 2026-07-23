---

# Laboratory Hyperspectral Imaging Platform

The University of Lincoln Hyperspectral Imaging Rig is a laboratory line-scan imaging platform developed for high-resolution acquisition of hyperspectral datasets for agricultural computer vision research. The platform combines a precision motorised scanning stage, a **Specim FX10e** hyperspectral line-scan camera, custom illumination modules and dedicated acquisition software into a single integrated imaging system.

The modular design allows controlled and repeatable hyperspectral image acquisition while providing flexibility for different sample sizes, illumination configurations and future hardware expansion. The platform has been used extensively for acquiring hyperspectral datasets supporting research in semantic segmentation, anomaly detection, spectral band selection and precision agriculture.

<p align="center">
<img src="https://github.com/LCAS/Qualicrop/blob/main/images/hsi_rig.png" width="600">
</p>

**Figure 1.** University of Lincoln laboratory hyperspectral imaging platform consisting of a precision motorised scanning stage, Specim FX10e line-scan hyperspectral camera, adjustable height and diffuser-mounted halogen illumination modules and dedicated acquisition software.

---

# System Overview

The imaging platform consists of four major subsystems:

- **Specim FX10e hyperspectral camera**, providing high-resolution visible and near-infrared line-scan imaging.
- **Motorised linear scanning stage**, enabling accurate and repeatable movement of the sample beneath the camera.
- **Diffused halogen illumination system**, providing stable and uniform illumination during image acquisition.
- **Custom acquisition and rig-control software**, integrating camera control, stage motion, calibration and hyperspectral image reconstruction within a single user interface.

Together, these components provide a complete laboratory imaging platform capable of generating calibrated hyperspectral image cubes suitable for advanced computer vision and machine learning research.




# Acquisition Software

A dedicated desktop application was developed specifically for the University of Lincoln hyperspectral imaging platform. The software provides an integrated interface for controlling both the **Specim FX10e hyperspectral camera** and the **motorised scanning stage**, allowing complete hyperspectral image acquisition from a single application.

To support both routine laboratory operation and system development, the software is organised into **two user modes**, each accessible through a dedicated tab.

<p align="center">
<img src="https://github.com/LCAS/Qualicrop/blob/main/images/screen1.png" width="400">
</p>

**Figure 2.** Main acquisition software interface showing the **Camera Connection** tab used for routine hyperspectral image acquisition.

---

## Camera Connection (Standard User)

The **Camera Connection** tab is designed for routine image acquisition and is intended for researchers who simply need to acquire hyperspectral datasets. It provides a streamlined interface exposing only the controls required during normal laboratory operation, reducing complexity while ensuring repeatable image acquisition.

The standard interface provides:

- Connection and disconnection of the Specim FX10e hyperspectral camera.
- Connection to the motorised scanning stage.
- Automatic stage homing before acquisition.
- Selection of the scan output directory.
- Calibration management.
- Optional saving of calibrated and raw hyperspectral data.
- Exposure time adjustment.
- Frame-rate configuration.
- Spectral binning.
- Spatial binning.
- Capture mode selection.
- Line-count configuration.
- Start and stop acquisition controls.
- Live image preview during scanning.

These features enable complete hyperspectral image acquisition without requiring users to modify low-level system parameters.

---

## Rig Control (Advanced User)

The **Rig Control** tab is intended for experienced users responsible for configuring, calibrating and maintaining the imaging platform. This interface exposes lower-level rig parameters that are not required during normal acquisition but are essential during system development, maintenance and hardware integration.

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

## Calibration

Prior to acquisition, the software supports calibration procedures to ensure accurate and repeatable spectral measurements.

Calibration features include:

- White reference calibration.
- Dark reference calibration.
- Automatic application of calibration during acquisition.
- Saving calibration files for future use.
- Optional saving of raw hyperspectral data.

---

## Live Acquisition

During scanning, the software reconstructs the incoming line data in real time to generate a live preview image. This allows users to monitor focus, illumination, exposure and sample positioning while acquisition is still in progress.

Real-time visualisation significantly reduces failed acquisitions by allowing imaging parameters to be adjusted before a scan has completed.

<p align="center">
<img src="https://github.com/LCAS/Qualicrop/blob/main/images/screen2.png" width="400">
</p>

**Figure 3.** Real-time preview generated while acquiring a hyperspectral image cube.

---

## Typical Acquisition Workflow

A standard imaging session consists of the following steps:

1. Launch the acquisition software.
2. Connect the Specim FX10e hyperspectral camera.
3. Connect the motorised scanning stage.
4. Home the scanning stage.
5. Select the scan output directory.
6. Configure exposure time and frame rate.
7. Configure spectral and spatial binning if required.
8. Perform white and dark reference calibration.
9. Position the sample within the imaging area.
10. Start image acquisition.
11. Monitor the live preview during scanning.
12. Save the calibrated hyperspectral image cube and associated metadata.

The separation of **Camera Connection** and **Rig Control** provides a clear distinction between routine operation and advanced system configuration, allowing the platform to be used efficiently by both laboratory researchers and system developers.