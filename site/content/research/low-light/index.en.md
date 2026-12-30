---
title: Low-Light Vision Enhancement
date: 2026-10-13
weight: 20
placeholder_art: lowlight
summary: This research area studies image and video enhancement, denoising, and feature representation under low illumination and complex lighting, improving the usability of downstream tasks such as focusing, matching, and reconstruction.
tags:
- Low-light enhancement
keywords:
- Image enhancement
- Video enhancement
- Denoising
- Feature representation
---

This research area targets degraded conditions such as low illumination, high noise, and complex lighting. We study restoration, enhancement, and robust feature representation so that enhanced results are not only visually better but also useful for downstream tasks such as focusing, matching, optical flow, and reconstruction.

### Overview

Low-light imaging commonly suffers from low signal-to-noise ratio, details lost in noise, and color distortion. The lab advances two lines of work: enhancement-reconstruction and task-driven research. One improves the visual quality of images and videos; the other learns feature representations better suited to downstream geometric and motion estimation. Related work covers low-light optical flow (e.g., CEDFlow and latent-feature-supervised siamese networks) and the NSFC General Program project “Research on Light Field Feature Computation Enhancement Theory and Methods for Low-Light Autofocusing.”

### Research Topics

- **Restore image quality**: low-light image and video enhancement, denoising, and color correction
- **Represent low-light features**: feature representation, optical flow, and motion estimation under low light
- **Serve downstream tasks**: enhancement and feature computation methods for autofocusing, matching, and reconstruction
- **Combine computational imaging**: integrating light fields and other modalities with low-light scenarios
- **Customize deployable systems**: tailored enhancement algorithms and system validation for practical applications

### Key Challenges

- **Balance detail and noise**: extreme low illumination risks over-smoothing or introducing artifacts
- **Align enhancement with tasks**: objective mismatch can make images look better while hurting downstream performance
- **Ensure evaluation generalization**: the complex distributions of real low-light data challenge evaluation and transfer

### Technical Approach

- **Joint dual-domain modeling**: strengthen contour, texture, and motion consistency across image and latent spaces
- **Apply task losses**: constrain enhancement networks with focusing, optical flow, and matching objectives to achieve task-oriented enhancement
- **Incorporate multi-dimensional imaging**: improve feature separability and stability under low light with light-field information