# Validation and Reproducibility

## Task-specific evaluation

| Metric family | Interpretation |
| --- | --- |
| ROC-AUC | Image-level discrimination across thresholds |
| Average precision | Summary of precision–recall behavior |
| Top-k localization | Whether a sufficiently matching candidate occurs among the first k ranked predictions |
| Intersection over union | Spatial overlap of predicted and reference masks |

Top-k evaluation depends on the chosen candidate matching criterion. It does not directly measure average segmentation quality. Candidate pool coverage is not the same as automatic top-ranked selection.

## Development protocol

The documented research uses out-of-fold predictions and cross-fitted fusion procedures. The evaluated folds also informed earlier architecture exploration and selection, so the results belong to development-stage evaluation.

## Reproducibility and limitations

Versioned experimental records and documented evaluation protocols support traceability. Independent reproduction, patient-level separation, data integrity and recalculation of individual predictions require access to authorized artifacts and further verification.

Independent final validation, external generalization and clinical diagnostic performance are not established. This repository contains no unpublished quantitative results.

[Back to project overview](../README.md)
