# FontGS: Glyph-Plane Gaussian Splatting Supervision for Few-Shot Chinese Font Generation

Official implementation of FontGS, a few-shot Chinese font generation framework based on glyph-plane Gaussian splatting supervision.

[Motivation](#motivation) · [Overview](#overview) · [Cross-Lingual Generation](#cross-lingual-generation) · [TODO](#todo)

## Motivation

Inspired by Gaussian Splatting, FontGS constrains anisotropic Gaussian primitives to a normalized two-dimensional glyph plane to represent local stroke geometry and provide auxiliary supervision through differentiable rendering.

<p align="center">
  <img src="assets/motivation.png" width="85%" alt="Motivation">
</p>

## Overview

FontGS introduces glyph-plane Gaussian primitives into a conditional diffusion framework for few-shot Chinese font generation.

The framework consists of three main components:

- **Glyph-Plane Gaussian Splatting:** Represents local stroke regions using anisotropic Gaussian primitives and provides auxiliary rendering supervision.
- **Topology-Aware Structural Conditioning:** Extracts endpoint, line-segment, and intersection/branching information from content skeletons to guide glyph generation.
- **Geometry-Aware Joint Training:** Incorporates Gaussian rendering loss, opacity mask loss, and scale–width consistency loss to constrain local stroke geometry.

![Overall Architecture](assets/overview.png)

## Cross-Lingual Generation

Examples of Japanese and Korean character generation using Chinese fonts as style references.

<p align="center">
  <img src="assets/cross_lingual_results.png" width="60%" alt="Cross-Lingual Generation">
</p>

## TODO

- [x] Create the FontGS project repository.
- [ ] Release source code and configuration files.
- [ ] Provide data preparation instructions.
- [ ] Release pretrained model weights.
- [ ] Provide training and inference scripts.
- [ ] Release evaluation scripts.

## Citation

Citation information will be updated when available.

## Acknowledgments

We thank the authors of [FontDiffuser](https://github.com/yeungchenwa/FontDiffuser) and other open-source projects for making their work publicly available.
