---
title: Depth Estimation
date: 2026-10-13
weight: 30
placeholder_art: depth
summary: This research area studies depth estimation for monocular, low-light, and event-camera settings in both standard and degraded conditions, exploring semantic guidance, multimodal fusion, and robust 3D perception.
tags:
- Depth estimation
keywords:
- Monocular depth
- Low-light depth
- Event cameras
- 3D perception
---

This research area studies depth estimation methods that recover 3D structure from 2D observations, covering monocular vision, low-light conditions, and emerging sensors such as event cameras. The work supports 3D perception, reconstruction, and downstream decision-making.

### Overview

Depth estimation bridges 2D perception and 3D understanding. The lab develops depth models that remain stable under difficult conditions such as textureless regions, poor illumination, and fast motion, and studies how semantic information and multimodal sensing complement geometric estimation, providing reliable 3D cues for reconstruction, navigation, and interaction.

### Research Topics

- **Estimate monocular depth**: monocular depth estimation with semantically guided geometric reasoning
- **Handle degraded scenarios**: robust depth estimation under low light and low texture
- **Fuse event cameras**: event-camera depth estimation and multimodal fusion with conventional cameras
- **Constrain depth consistency**: scale recovery and uncertainty modeling for depth results
- **Validate downstream tasks**: application validation for reconstruction, focusing, and scene understanding

### Key Challenges

- **Scale ambiguity**: geometric ambiguity in monocular settings
- **Boundary degradation**: detail loss caused by low light and motion blur
- **Heterogeneous alignment**: spatiotemporal alignment and fusion across RGB and event sensors
- **Error propagation**: propagation and controllability of depth errors in downstream tasks

### Technical Approach

- **Introduce semantic priors**: improve estimation quality at structural boundaries and in planar regions
- **Design robust features**: build feature representations and training strategies for low-light and event data
- **Joint multi-task learning**: improve the stability and transferability of depth estimation through consistency losses