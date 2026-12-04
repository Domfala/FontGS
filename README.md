# FontGS: Glyph-Plane Gaussian Splatting Supervision for Few-Shot Chinese Font Generation

Official PyTorch implementation of FontGS, a few-shot Chinese font generation framework based on glyph-plane Gaussian splatting supervision.

[Overview](#overview) · [Generation Results](#generation-results) · [Ablation Study](#ablation-study) · [Cross-Lingual Generation](#cross-lingual-generation) · [TODO](#todo)

## Overview

FontGS introduces glyph-plane Gaussian primitives into a conditional diffusion framework to model local stroke geometry and provide auxiliary supervision through differentiable rendering.

The framework consists of three main components:

- **Glyph-Plane Gaussian Splatting:** Represents local stroke regions using anisotropic Gaussian primitives and provides auxiliary rendering supervision.
- **Topology-Aware Structural Conditioning:** Extracts endpoint, line-segment, and intersection/branching information from content skeletons to guide glyph generation.
- **Geometry-Aware Joint Training:** Incorporates Gaussian rendering loss, opacity mask loss, and scale-width consistency loss to constrain local stroke geometry.

\<p align="center">
&#x20; \<img src="assets/overview\.png" width="100%">
\</p>

## Generation Results

Qualitative comparisons of few-shot Chinese font generation under different font styles and character complexity levels.

\<p align="center">   \<img src="assets/generation_results.png" width="100%"> \</p>

## Ablation Study

Visual comparisons of different geometric supervision configurations in FontGS.

\<p align="center">   \<img src="assets/ablation_results.png" width="85%"> \</p>

## Cross-Lingual Generation

Examples of Japanese and Korean character generation using Chinese fonts as style references.

\<p align="center">
&#x20; \<img src="assets/cross_lingual_results.png" width="85%">
\</p>

## TODO

- [x] Create the FontGS project repository.
- [ ] Add framework illustrations and generation results.
- [ ] Release source code and configuration files.
- [ ] Provide data preparation instructions.
- [ ] Release pretrained model weights.
- [ ] Provide training and inference scripts.
- [ ] Release evaluation scripts and benchmark instructions.

## Citation

Citation information will be updated when available.

## Acknowledgments

We thank the authors of [FontDiffuser](https://github.com/yeungchenwa/FontDiffuser), [SW-Font](https://github.com/Domfala/SW-Font), and other open-source projects for making their work publicly available.
