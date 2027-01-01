---
layout: page
title: Hostile Content Detection
description: Hindi hostile-content classification using hybrid neural language models.
img: assets/img/hostile_content_detection.png
importance: 4
category: Research
related_publications: false
---

## Overview

This was my final-year research project at Haldia Institute of Technology, under the guidance of [Ms. Angana Chakraborty](https://hithaldia.ac.in/faculty-profile?id=17). The project focuses on detecting hostile content in Hindi social media posts using deep learning.

Detecting hostility in Hindi is particularly challenging because people often mix Hindi and English, use informal spellings, and express hostility through sarcasm or emojis. A model needs to understand the context of a post rather than simply look for offensive words.

## Dataset and research objectives

We worked with the CONSTRAINT-2021 Hindi hostility benchmark, which contains 8,192 labelled social media posts. The project covers two tasks:

- **Coarse-grained classification:** determining whether a post is hostile or non-hostile.
- **Fine-grained classification:** identifying one or more types of hostility within a post: hate speech, offensive content, fake news, and defamation.

Unlike the first task, the second is a multi-label classification problem, as a single post can belong to more than one category.

## Research approach

We explored different Indian-language Transformer models, including MuRIL and IndicBERT v2, and combined them with convolutional neural networks to capture both the overall context of a post and shorter patterns within the text. We also experimented with text preprocessing, including how emojis are represented, and compared different model variants.

## Results

The models were evaluated using macro F1, which gives equal weight to each class. The best results obtained in our experiments were:

| Classification task | Best macro F1 |
| :--- | ---: |
| Coarse-grained (binary) | **0.94** |
| Fine-grained (multi-label) | **0.72** |

Fine-grained classification was more challenging because hostile categories often overlap, and some, particularly defamation, depend heavily on the context of a post.

## Manuscript status

**Hindi Hostile Content Detection Using Hybrid Transformer CNN Models**

Submitted to the [International Conference on Computer, Electrical and Communication Engineering (ICCECE 2027)](https://www.iccece.com/). The manuscript is currently under review.

Only a brief summary and overall results are presented here. The source code, detailed model architectures, and full experimental results are not publicly shared while the manuscript is under review.
