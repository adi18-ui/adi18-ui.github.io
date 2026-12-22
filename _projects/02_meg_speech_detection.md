---
layout: page
title: MEG-based Speech Detection
description: Binary speech-versus-silence classification using MEG and deep learning.
img: assets/img/speech_detection.png
importance: 2
category: Research
related_publications: false
---

## Overview

This project addresses the speech detection track of the PNPL 2025 competition. The objective is to identify whether a segment of MEG recorded during audiobook listening corresponds to speech or silence in the auditory stimulus.

<video controls preload="metadata" width="100%">
  <source src="/assets/video/speech_detection.mp4" type="video/mp4">
</video>

<p class="caption">Speech detection task demonstration. Source: PNPL 2025.</p>

## Dataset

- LibriBrain MEG recordings from audiobook listening sessions
- 306 MEG sensors, including 102 magnetometers and 204 planar gradiometers
- Competition sampling rate: 250 Hz
- Input windows: 0.8 seconds (200 time points)

## Methodology

The preprocessing pipeline explored z-score normalization and independent component analysis (ICA) for artifact reduction. An auditory-sensitive subset of 23 sensors was used in the attention-based model.

A one-dimensional convolutional feature extractor was followed by a Transformer encoder, adaptive average pooling, and a binary classifier. Focal loss was used to address the imbalance between speech and silence.

## Evaluation

Macro-F1 was used rather than relying solely on accuracy, since an imbalanced dataset can yield misleadingly high accuracy. The attention-based experiment documented in the project report achieved a macro-F1 of 0.72 on the validation set and 0.63 on the held-out set.

The performance difference highlighted the importance of addressing residual noise and possible distribution shifts across recordings.
