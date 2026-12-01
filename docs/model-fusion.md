# Ensemble Learning and Candidate Ranking

The research investigates two complementary fusion tasks.

## Image-level fusion

Detector scores can differ in scale. The documented development approach investigates score normalization and ensemble aggregation to generate an image-level discrimination score. Cross-fitting is used in the documented fusion protocol to separate fitting of transformations from the fold being evaluated.

## Candidate localization

Instance candidates are ordered using complementary ranking methods and spatial consensus. The objective is to prioritize plausible Y chromosome locations within an image.

Candidate pool coverage and successful automatic selection of the highest-ranked candidate are distinct endpoints. Coverage alone does not establish successful localization.

## Evidence boundaries

The documented development folds informed previous model exploration and selection. Cross-fitting at the fusion stage does not convert this evaluation into an independent final test.

Exact model configurations, fusion parameters, candidate matching thresholds and numerical results are not distributed in this public documentation.

[Back to project overview](../README.md)
