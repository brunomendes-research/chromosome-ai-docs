# Computational Architecture

ChromosomeAI investigates a modular pipeline for Y chromosome candidate analysis in metaphase images.

| Component | Responsibility |
| --- | --- |
| Input | Supply original metaphase images |
| Instance models | Produce candidate masks and detection scores |
| Image-level fusion | Combine complementary scores for group discrimination |
| Localization | Rank candidate regions using complementary evidence |
| Evaluation | Assess discrimination and localization separately |

The documented research investigates Mask R-CNN with a ResNet-FPN backbone, RF-DETR segmentation and Mask2Former with a Swin backbone. The model families provide complementary evidence; their inclusion does not imply superiority over alternative architectures.

```mermaid
flowchart LR
    A[Original image] --> B[Instance models]
    B --> C[Candidate masks]
    B --> D[Detection scores]
    C --> E[Localization]
    D --> F[Group discrimination]
```

This is a logical description of experimental components, not a deployable application architecture. Complete chromosome identification and clinical interpretation remain outside the implemented scope.

[Back to project overview](../README.md)
