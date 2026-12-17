# CHRL

**Calibrated Hierarchical Region Learning for Pseudo-Mask-Free Weakly Supervised Semantic Segmentation**

*Submitted to IEEE Transactions on Image Processing (TIP).*

CHRL learns semantic segmentation from image-level labels without generating pixel-level pseudo-masks. It uses frozen CLIP and DINOv2 encoders to train a lightweight segmentation head. A visual region tree helps the model recover missing object parts, while a foreground-count baseline discourages expansion into the background. At inference, feature-guided interpolation and color cues refine object boundaries.

## Framework

[![CHRL training with a calibrated region tree and inference with boundary-preserving mask reconstruction](assets/chrl-framework.png)](https://raw.githubusercontent.com/diaodiao317/CHRL/main/assets/chrl-framework.png)

## PASCAL VOC 2012 validation results

CHRL was evaluated on 1,449 validation images using a single checkpoint trained for 12,000 iterations with image-level labels.

| mIoU | Boundary IoU | Boundary F1 |
| ---: | ---: | ---: |
| **84.60%** | 72.68% | 81.86% |

### Per-class IoU

| Class | IoU (%) | Class | IoU (%) | Class | IoU (%) |
| :--- | ---: | :--- | ---: | :--- | ---: |
| Background | 96.05 | Car | 92.73 | Motorbike | 90.79 |
| Aeroplane | 88.51 | Cat | 96.75 | Person | 91.08 |
| Bicycle | 48.01 | Chair | 60.44 | Potted plant | 67.47 |
| Bird | 94.07 | Cow | 95.14 | Sheep | 94.70 |
| Boat | 82.63 | Dining table | 72.26 | Sofa | 70.72 |
| Bottle | 85.02 | Dog | 95.42 | Train | 93.72 |
| Bus | 96.02 | Horse | 92.72 | TV/monitor | 72.27 |

[Original evaluation log](logs/voc2012/val/full_score.log#L237-L249) · The full model is listed as `barycentric_four_K20/WEIGHTED_GUIDED`.

## Code and checkpoints

We will release the training and inference code and model checkpoints in this repository upon acceptance.
