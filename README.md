# BronzeAmodal-3D Dataset

## Project Profile

This repository presents **BronzeAmodal-3D**, a dataset designed for damage-aware amodal 3D completion and restoration of bronze cultural artifacts. The dataset focuses on reconstructing complete 3D structures from partially observed or damaged artifact images, where missing regions may be caused by holes, breakage, occlusion, incomplete views, or imperfect segmentation.

Unlike general image-to-3D datasets, BronzeAmodal-3D emphasizes the restoration of damaged cultural relics with strong form priors. The dataset contains bronze artifact models from multiple categories, including mirrors, tripods, ritual vessels, food vessels, lamps, weapons, ornaments, fittings, and other bronze objects. For each object, rendered images, masks, damage annotations, and 3D geometry are organized to support training and evaluation for amodal reconstruction, damaged-region completion, and form-aware restoration.

## Dataset Characteristics

BronzeAmodal-3D is built to support research on the following tasks:

- Single-image and multi-view amodal 3D completion of damaged bronze artifacts
- Interior hole and missing-region restoration
- Damage-aware 3D reconstruction with visible-region preservation
- Form-prior guided restoration using category-level artifact structure
- Candidate reranking and preference-based selection for cultural relic repair

The dataset includes diverse bronze artifact forms and damage patterns. The damage settings cover interior holes, local breakage, missing parts, boundary cracks, merged structures, and segmentation uncertainty, making the dataset suitable for evaluating whether a method can restore both complete geometry and plausible artifact form.

## Data Organization

The dataset is organized with rendered artifact images, corresponding masks, 3D geometry files, category splits, and auxiliary metadata. The current release is intended for method development and preliminary evaluation.

A complete version with full annotations will be released later.

## Benchmark Usage

BronzeAmodal-3D can be used to evaluate general image-to-3D models, amodal 3D reconstruction methods, and restoration-oriented approaches. Suggested evaluation aspects include:

- Overall 3D reconstruction quality
- Damaged-region completion accuracy
- Visible-region consistency
- Structural connectivity
- Form plausibility
- Multi-view rendering quality

## Code

We will release the data preprocessing scripts, training code, evaluation code, and the complete annotated dataset at an appropriate time.
