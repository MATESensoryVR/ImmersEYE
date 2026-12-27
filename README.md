# ImmersEYE

**An immersive virtual reality eye-tracking environment for food sensory and consumer research.**

Developed by the MATE Digital Sensory Science Research Group,
Hungarian University of Agriculture and Life Sciences.

## ImmersEYE Analysis — Version 1 · Group view

Already have Unity gaze recordings? Use the desktop app to inspect gaze and areas of interest, compare participants and products, run statistical analyses and export results. You can use compatible recordings from other Unity projects without installing Unity.

**[Download for macOS or Windows](https://github.com/MATESensoryVR/ImmersEYE/releases/tag/analysis-v1-group)** · **[Installation and step-by-step guide](ImmersEYE%20Analysis/README.md)**

Open **Visualizer → Group average** to see a heatmap across participants, individual fixation candidates, or one mean point per person and a group mean. **Results → Group maps** keeps different sessions and blocks separate. The Visualizer controls now have a dark background throughout.

![Eight simulated participants in Group average with a shared static scene](ImmersEYE%20Analysis/screenshots/group-average.png)

*Illustration with synthetic data. Cyan points mark participant means. The orange cross marks their average. The [original Version 1 release](https://github.com/MATESensoryVR/ImmersEYE/releases/tag/analysis-v1) remains available for earlier analyses.*

The illustrated guide includes practice files and covers Home, Recordings, Visualizer, Results, Statistics and Export. The remaining instructions on this page cover the Unity recording project.

## Overview

ImmersEYE is a Unity-based research environment developed for the
HTC VIVE Focus Vision, integrating virtual food environments,
eye tracking, areas of interest (AOIs), and interactive food selection.

## Experimental blocks

- **Block A:** Visual attention towards individual components of a plated meal.
- **Block B:** Visual attention across four complete meals.
- **Block C:** Food-related attention within a virtual dining environment.
- **Block D:** Interactive selection of four foods from 16 alternatives.

## Requirements

- Unity 6000.6.0f1
- HTC VIVE Focus Vision
- Compatible VIVE eye-tracking SDK and XR dependencies
- Android build support

## Installation

1. Clone or download this repository.
2. Open the project in Unity Hub.
3. Select Unity 6000.6.0f1.
4. Allow Unity to import the assets and packages.
5. Configure the headset and eye-tracking SDK.
6. Open `Assets/VRETScene.unity`.
7. Configure and build for the target headset.

## Important asset information

Third-party SeaView and ModernApartment environments and the
Century Gothic font assets are not redistributed here.
Obtain appropriately licensed copies or use permitted replacements.

Some Unity scenes may have missing asset references until these
dependencies are restored.

## Research outputs

The application supports gaze recording, AOI identification,
food-selection event logging and observer recording.

Participant recordings and personal data are not included.

## Citation

Please cite the corresponding ImmersEYE research publication
when using the system.

## Licensing

Third-party assets remain subject to their original licences.
Reuse permissions for original project content should be confirmed
before public redistribution.
