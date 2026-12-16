# CHRL

**Calibrated Hierarchical Region Learning for Pseudo-Mask-Free Weakly Supervised Semantic Segmentation**

*Submitted to IEEE Transactions on Image Processing (TIP).*

CHRL learns semantic segmentation from image-level labels without generating pixel-level pseudo-masks. It uses frozen CLIP and DINOv2 encoders to train a lightweight segmentation head. A visual region tree helps the model recover missing object parts, while a foreground-count baseline discourages expansion into the background. At inference, feature-guided interpolation and color cues refine object boundaries.

## PASCAL VOC 2012 results

| Split | Images | mIoU | Boundary IoU | Boundary F1 |
| :--- | ---: | ---: | ---: | ---: |
| Validation | 1,449 | **84.6%** | 72.7% | 81.9% |
| Test | 1,456 | **84.7%** | — | — |

Both splits use the same CHRL checkpoint trained for 12,000 iterations with image-level labels.

## Code and checkpoints

We will release the training and inference code and model checkpoints in this repository upon acceptance.
