# Detection and Segmentation Methodology

## Current research tasks

1. Image-level discrimination between the documented 46,XX and 46,XY image groups through scores associated with Y chromosome presence.
2. Localization of a plausible Y chromosome candidate through ranked instance predictions.

Instance segmentation generates candidate masks and scores. Different detector families are investigated to provide complementary candidate evidence.

## Interpretation

An image-level score evaluates discrimination across the studied groups. Localization evaluates whether a ranked candidate corresponds to the annotated target under a specified matching protocol. Mask overlap measures spatial agreement with a reference.

These endpoints are not interchangeable. Successful candidate localization does not establish an accurate full chromosome contour or a complete karyotype. Neither absence of a detected Y nor presence of a candidate establishes a clinical diagnosis.

The current project does not claim complete chromosome counting, structural abnormality detection or classification of aneuploidies.

[Back to project overview](../README.md)
