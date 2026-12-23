---
layout: page
title: MEG-based Phoneme Classification
description: Decoding 39 phoneme classes from non-invasive neural recordings.
img: assets/img/phoneme_classification.png
importance: 1
category: Research
related_publications: false
---

## Overview

This project investigates whether phoneme-level information can be decoded from magnetoencephalography (MEG) recordings of a listener during continuous speech perception. It was undertaken as part of the phoneme classification track of the PNPL 2025 competition.

<div style="position:relative;overflow:hidden;border-radius:8px;background:#fff;line-height:0;container-type:inline-size;">
<video autoplay muted loop playsinline preload="auto" width="100%" style="display:block;height:auto;">
  <source src="/assets/video/phoneme_classification.mp4" type="video/mp4">
</video>
<span aria-hidden="true" style="position:absolute;top:0;left:0;width:100%;height:15%;background:#fff;pointer-events:none;"></span>
<span aria-hidden="true" style="position:absolute;top:0;left:0;width:100%;height:15%;display:flex;align-items:center;justify-content:center;color:#000;font-family:Arial,Helvetica,sans-serif;font-size:6.3cqw;font-weight:700;line-height:1;white-space:nowrap;pointer-events:none;">Phoneme Classification</span>
</div>

<p class="caption">Phoneme classification task demonstration. Source: PNPL 2025.</p>

## Dataset and task

The LibriBrain dataset contains time-aligned MEG recordings and phoneme annotations from audiobook listening sessions. The task is to distinguish 39 ARPAbet phoneme classes from MEG signal segments. Class imbalance and the low signal-to-noise ratio of non-invasive recordings make this a challenging multiclass classification problem.

## Approach

The research explores signal preprocessing, temporal feature extraction, and attention-based modeling of neural time series. The work also considers differences between training and held-out recordings and the effect of these differences on generalization.

## Project status

Research results, detailed experimental configurations, and source code are not being released at this stage.
