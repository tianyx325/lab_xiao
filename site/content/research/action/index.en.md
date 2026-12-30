---
title: Human Action Recognition
date: 2026-10-13
weight: 40
placeholder_art: action
summary: This research area focuses on human behavior understanding. We develop skeleton-based and visual-feature-based action recognition methods, covering spatiotemporal modeling, robust representation, and behavior understanding in real-world applications.
tags:
- Action recognition
keywords:
- Skeleton-based action
- Spatiotemporal modeling
- Robust representation
- Behavior understanding
---

This research area focuses on human behavior understanding. We study methods for recognizing and analyzing actions from video and skeleton sequences, with an emphasis on spatiotemporal modeling and robustness in real-world settings. Applications include human–computer interaction, intelligent surveillance, and behavior analysis.

### Overview

Human action recognition requires jointly characterizing appearance, posture, and temporal dynamics. The lab pursues two complementary lines of work: skeleton-based representation and visual features. Skeleton sequences are computationally efficient and relatively robust to appearance changes, whereas visual features retain richer scene and interaction information. The two can be modeled separately or fused to improve recognition under complex actions and occlusion.

### Research Topics

- **Model skeleton sequences**: skeleton-based action recognition with graph convolution and temporal modeling
- **Learn spatiotemporal features**: spatiotemporal feature learning and long-term dependency modeling for action sequences
- **Fuse dual-path features**: complementary recognition frameworks that combine visual and skeleton features
- **Strengthen robust representation**: behavior understanding under occlusion, viewpoint changes, and noise
- **Validate in real-world scenarios**: data collection, evaluation, and system demonstrations for deployment

### Key Challenges

- **Fine-grained discrimination**: high inter-class similarity makes actions difficult to separate
- **Representation stability**: occlusion, multiple viewpoints, and background clutter cause drift
- **Long-term dependencies**: wide time spans with sparse key frames
- **Distribution gap**: laboratory data differs from real deployment environments

### Technical Approach

- **Model graph structures**: represent joint relations as skeleton graphs and capture action dynamics with temporal networks
- **Introduce attention**: combine keyframe selection to improve long-sequence modeling efficiency
- **Advance multimodal fusion**: improve real-world generalization through complementary features and data augmentation