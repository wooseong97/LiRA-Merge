<div align="center">
<h1>LiRA-Merge: Online Model Merging for Test-Time Modality Rebalancing in LiDAR–RADAR 3D Detection</h1>

**AAAI 2027**

Wooseong Jeong<sup>&#42;</sup> · Yujeong Chae<sup>&#42;</sup> · Kuk-Jin Yoon<sup>†</sup>

KAIST

<sup>&#42;</sup>Equal contribution &emsp; <sup>†</sup>Corresponding author

<img src="https://img.shields.io/badge/AAAI-2027-blue" alt="AAAI 2027"> <img src="https://img.shields.io/badge/arXiv-coming_soon-b31b1b" alt="arXiv coming soon">
</div>

<p align="center"><img src="docs/overview.png" width="900"></p>

## News
- **[2026.12]** LiRA-Merge is accepted to AAAI 2027. Code will be released.

## Abstract
LiDAR–RADAR 3D detectors typically learn a fixed fusion strategy, yet deployment conditions can substantially alter sensor reliability. Adverse weather changes the relative usefulness of LiDAR and RADAR while both remain available, whereas sensor failure can remove one modality entirely. Existing online test-time adaptation and model-merging methods can mitigate distribution shifts but often remain vulnerable to adverse weather and complete modality loss. We introduce LiRA-Merge, which performs online TTA by merging source-derived task vectors that encode different modality-reliance patterns. Rather than freely updating detector parameters, LiRA-Merge restricts adaptation to the directions spanned by these modality-reliance task vectors in the cross-modal interaction and detection-head layers and optimizes only their merging weights using entropy minimization. LiRA-Merge further routes batch-normalization statistics and coefficient initialization according to the available sensors. This structured update rebalances LiDAR–RADAR reliance online while reducing the instability and computational cost of unconstrained parameter-space adaptation. We evaluate clear-to-adverse weather shifts on K-RADAR and complete LiDAR or RADAR loss across K-RADAR, View of Delft, and nuScenes. Across these settings, LiRA-Merge achieves strong performance under adverse conditions while maintaining robustness to missing modalities. It also operates efficiently in an online setting, requiring substantially less time than competing methods.

## Citation
```bibtex
@inproceedings{jeong2027liramerge,
  title     = {LiRA-Merge: Online Model Merging for Test-Time Modality Rebalancing in LiDAR--RADAR 3D Detection},
  author    = {Jeong, Wooseong and Chae, Yujeong and Yoon, Kuk-Jin},
  booktitle = {Proceedings of the AAAI Conference on Artificial Intelligence},
  year      = {2027}
}
```
