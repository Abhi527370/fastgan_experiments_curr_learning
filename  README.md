FastGAN Research Experiments

This repository contains two FastGAN-based image generation experiments on the CIFAR-100 dataset. The goal is to compare whether CLIP-based curriculum learning improves FastGAN performance compared to a random staged training baseline.

Experiments
1. FastGAN with CLIP Curriculum

Folder: exp01_fastgan_clip_curriculum/

This experiment uses CLIP image-text alignment to assign difficulty scores to CIFAR-100 images. Images are divided into five bins from easy to hard, and FastGAN is trained stage-wise by gradually adding harder images.

2. FastGAN with Random Staged Training

Folder: exp02_fastgan_random_bins_curriculum/

This experiment does not use CLIP or difficulty scores. Images are randomly divided into five bins, but the same stage sizes and epoch schedule are used. This acts as a control experiment to check whether improvements come from the CLIP-guided curriculum or simply from staged training.

Metrics

Both experiments are evaluated using:

FID
Inception Score

Generated mosaics, metric CSV files, and comparison plots are saved inside each experiment folder.