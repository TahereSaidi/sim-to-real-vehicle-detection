# Sim-to-Real Vehicle Detection with Domain Adaptation

A comparison of **Domain Adaptive Faster R-CNN (DA Faster R-CNN)** and the object detection variant of **Masked Image Consistency (MIC)** for vehicle detection across simulated and real-world imagery.

## Project Overview

A detector trained on simulated images can perform differently on real images because of changes in lighting, textures, backgrounds, and camera characteristics. This project investigates that domain shift using a custom vehicle detection dataset, with simulated imagery as the **source domain** and real-world imagery as the **target domain**.

## Methods

- **[DA Faster R-CNN](https://github.com/yuhuayc/da-faster-rcnn):** Reduces the difference between the source and target domains by aligning features at the image and object-instance levels. The notebook documents a Detectron2-based workflow for this approach.
- **[MIC](https://github.com/lhoyer/MIC):** Uses a teacher model to generate predictions on unmasked target images and trains a student model to make consistent predictions from masked versions. This project uses the object detection implementation, not the semantic segmentation implementation.

## Repository Contents

- [`DA_faster.ipynb`](DA_faster.ipynb) — Detectron2 setup, dataset registration, training configuration, and evaluation examples for COCO and Pascal VOC annotations.
- [`MIC.ipynb`](MIC.ipynb) — Environment setup and commands for training and evaluating MIC using its upstream object detection implementation.

## Data Availability and Reproducibility

The custom dataset is not publicly available and is not included in this repository. The notebooks document the experimental workflow rather than provide a standalone reproduction package. They contain Colab-specific paths and setup cells; some paths, dataset names, and configurations are examples or references to the original environment.

To adapt the notebooks to another dataset, update the source and target dataset paths, annotation format, class definitions, and model configurations. The DA Faster R-CNN notebook also references custom `rcnn.py` and `roi_heads.py` modifications that are not included in this notebook release. For MIC, see the upstream repository's `det/` directory for installation and configuration details.

## References

- Chen et al., [Domain Adaptive Faster R-CNN for Object Detection in the Wild](https://openaccess.thecvf.com/content_cvpr_2018/html/Chen_Domain_Adaptive_Faster_CVPR_2018_paper.html), CVPR 2018.
- Hoyer et al., [MIC: Masked Image Consistency for Context-Enhanced Domain Adaptation](https://openaccess.thecvf.com/content/CVPR2023/html/Hoyer_MIC_Masked_Image_Consistency_for_Context-Enhanced_Domain_Adaptation_CVPR_2023_paper.html), CVPR 2023.
## Acknowledgments

This project evaluates two existing domain adaptation methods:
[DA Faster R-CNN](https://github.com/yuhuayc/da-faster-rcnn) and
[MIC](https://github.com/lhoyer/MIC). Credit for the original methods
and implementations goes to their respective authors.

My contribution was to configure and compare the methods on a custom
sim-to-real vehicle detection dataset, adjusting selected training
hyperparameters and dataset settings.
