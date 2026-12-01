<p align="center">
  <img src="assets/banner.png" alt="ChromosomeAI — artificial intelligence for computational cytogenetics; conceptual illustration" width="100%">
</p>

<h1 align="center">ChromosomeAI</h1>
<p align="center"><strong>Artificial Intelligence for Computational Cytogenetics</strong></p>
<p align="center">Computer Vision · Chromosome Segmentation · Deep Learning</p>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/Status-Research%20Software-2563EB?style=flat-square" alt="Research software">
  <img src="https://img.shields.io/badge/Access-Public%20Documentation-64748B?style=flat-square" alt="Public documentation">
</p>

## Overview

ChromosomeAI is a research project investigating artificial intelligence and computer vision for the analysis of metaphase chromosome images. Its current development focuses on Y chromosome detection, candidate segmentation and localization, and image-level discrimination between documented 46,XX and 46,XY groups.

The long-term research vision is to support broader computational cytogenetics through individual chromosome segmentation, classification and specialist review.

## Core Capabilities

| Research component | Purpose |
| --- | --- |
| Instance detection and segmentation | Generate candidate regions and masks for the Y chromosome |
| Image-level scoring | Investigate discrimination between documented 46,XX and 46,XY image groups |
| Model fusion | Combine complementary detector scores |
| Candidate ranking | Prioritize plausible Y chromosome locations |
| Experimental evaluation | Assess classification and localization as separate tasks |

## Computational Workflow

```mermaid
flowchart TD
    A[Metaphase image] --> B[Instance detection and segmentation]
    B --> C[Candidate masks and scores]
    C --> D[Image-level score fusion]
    C --> E[Candidate ranking and spatial consensus]
    D --> F[XX and XY group discrimination]
    E --> G[Y chromosome localization]
    F --> H[Task-specific research evaluation]
    G --> H
```

## Scientific Methodology

The experimental pipeline investigates instance segmentation architectures and ensemble-based scoring. Complementary candidate rankings are combined to investigate localization of the Y chromosome.

The laboratory reference annotation is used to construct supervised targets, not as a visual input to the model.

Image-level group discrimination, candidate localization and mask agreement are distinct evaluation tasks. Identifying a candidate Y chromosome does not establish a complete karyotype or exclude numerical or structural chromosome abnormalities.

## Scientific Validation Status

| Component | Evidence status |
| --- | --- |
| Image-level group discrimination | Development-stage out-of-fold evaluation |
| Y chromosome candidate localization | Development-stage evaluation |
| Independent final validation | Not established |
| Complete chromosome classification | Future research direction |
| Euploidy and aneuploidy assessment | Future research direction |

The evaluated folds contributed to previous development and model selection. The reported development protocol is therefore not an independent final test, even when out-of-fold predictions and cross-fitting are used. No quantitative performance claims are made in this public repository.

## Technical Documentation

| Document | Scope |
| --- | --- |
| [Computational architecture](docs/architecture.md) | Logical components and model families |
| [Dataset curation and annotation](docs/dataset-curation.md) | Reference annotations, negative examples and provenance |
| [Detection and segmentation methodology](docs/methodology.md) | Instance masks, classification and localization |
| [Ensemble and candidate ranking](docs/model-fusion.md) | Complementary scoring and spatial consensus |
| [Validation and reproducibility](docs/validation.md) | Evaluation design and limitations |
| [Development roadmap](docs/roadmap.md) | Current research scope and long-term direction |

## Technology Stack

| Domain | Technologies and methods |
| --- | --- |
| Programming | Python |
| Deep learning | PyTorch |
| Instance analysis | Mask R-CNN, RF-DETR, Mask2Former |
| Feature extraction | ResNet-FPN, Swin Transformer |
| Research methods | Ensemble learning, candidate ranking, out-of-fold evaluation |

## Project Status and Access

The project is at an experimental research stage. It is not a clinically validated karyotyping, diagnostic or decision-making system.

This repository provides public documentation only. Source code, model weights, restricted cytogenetic images, proprietary configurations and unpublished experimental results are not distributed.

## Author

**Bruno Gomes Mendes**  
Biotechnology Engineer · AI & Computer Vision Researcher  
São Paulo State University (UNESP), Brazil

[GitHub](https://github.com/brunomendes-research) · [ORCID](https://orcid.org/0009-0007-9590-6196) · [Google Scholar](https://scholar.google.com/citations?user=Y5M4ZEwAAAAJ&hl=en) · [LinkedIn](https://www.linkedin.com/in/bruno-mendes-ai/)
