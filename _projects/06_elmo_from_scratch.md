---
layout: page
title: ELMo from Scratch
description: A PyTorch implementation of contextual word embeddings from character-level
  language models.
img: assets/img/elmo_architecture.png
importance: 6
category: Engineering
related_publications: false
---

## Overview

This project implements the core components of ELMo (Embeddings from Language Models) from scratch in PyTorch to understand how contextual word embeddings are learned.

Unlike static word embeddings, ELMo produces word representations that depend on the surrounding sentence.

## Architecture

Character IDs → Character embeddings → Character CNN and max pooling → Highway layers → Forward and backward LSTM language models → Contextual word representations

The forward language model learns to predict the next word, while the backward language model learns to predict the preceding word.

## Implementations

- **Version 1:** A simplified implementation trained on WikiText-2 Raw, designed to explore the architecture under limited computational resources.
- **Version 2:** A closer implementation of the original architecture using the One Billion Word Language Model Benchmark.

The first implementation is intended as a learning-oriented reproduction, not a full replication of the original model at its published scale.

## Resources

- [Source code and notebooks](https://github.com/adi18-ui/ELMo-from-scratch)
- [Version 1 notebook](https://github.com/adi18-ui/ELMo-from-scratch/blob/main/ELMo_v1.ipynb)
- [Version 2 notebook](https://github.com/adi18-ui/ELMo-from-scratch/blob/main/ELMo_1b_word_dataset.ipynb)
