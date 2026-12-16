# Small object detection using YOLOv8s

**Mansoor Ali · F2023376161 · A-3 · AI 375 Computer Vision · UMT Lahore**

Fine-tuning found 15,220 more small objects on VisDrone test-dev. False alarms also increased, especially in crowds.

| Metric | COCO baseline | Fine-tuned |
|---|---:|---:|
| Precision | 67.50% | 69.78% |
| Recall | 17.00% | 52.00% |
| mAP50 | 13.19% | 44.12% |
| mAP50–95 | 7.67% | 26.13% |
| Small-object recall | 7.14% | 39.27% |
| Crowded-scene recall | 12.17% | 39.35% |
| False positives per image | 3.47 | 9.54 |
| CPU prediction time | 561.12 ms | 555.94 ms |
| CPU throughput | 1.782 FPS | 1.799 FPS |

![Test comparison across six common categories](evidence/01_detection.png)

**Crowded road.** Left to right, ground truth, baseline and fine-tuned predictions. The tuned detector found 21 of 114 targets and produced 25 false positives.

![Three views of a crowded road](evidence/02_crowded_paired.jpg)

See [README.txt](README.txt) for reproduction commands, [training history](evidence/results.csv), [checkpoint recovery](evidence/checkpoint_comparison.csv), [timings](evidence/timings.csv), [all results](evidence/) and [source code](scripts/). The original best checkpoint failed to load. The best available model was selected by validation mAP50–95 across six recovered checkpoints.
