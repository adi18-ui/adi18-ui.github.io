---
layout: page
title: MEG-based Speech Detection
description: Binary speech-versus-silence classification using MEG and deep learning.
img: assets/img/speech_detection.png
importance: 2
category: Research
related_publications: false
---

<style>
.speech-project { --sp-accent: var(--global-theme-color); --sp-border: var(--global-divider-color); color: var(--global-text-color); }
.speech-project .sp-meta { display:flex; flex-wrap:wrap; gap:.45rem 1.1rem; font-size:.89rem; margin:0 0 1.3rem; color:var(--sp-accent); }
.speech-project .sp-section { margin:2.3rem 0; }
.speech-project h2 { font-size:1.5rem; font-weight:600; margin:0 0 1rem; border-left:3px solid var(--sp-accent); padding-left:.75rem; line-height:1.35; }
.speech-project h3 { font-size:1.07rem; font-weight:600; margin:1.25rem 0 .5rem; }
.speech-project p, .speech-project li { line-height:1.7; }
.speech-project .sp-lead { font-size:1.04rem; }
.speech-project .sp-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(145px,1fr)); gap:.7rem; margin:1.1rem 0; }
.speech-project .sp-card { border:1px solid var(--sp-border); border-radius:9px; background:var(--global-card-bg-color); padding:.85rem 1rem; }
.speech-project .sp-stat { display:block; font-size:1.55rem; font-weight:600; color:var(--sp-accent); line-height:1.3; }
.speech-project .sp-label { font-size:.87rem; }
.speech-project figure { margin:1.1rem 0; min-width:0; }
.speech-project .sp-figure { display:block; border-radius:8px; width:100%; height:auto; background:white; padding:12px; }
.speech-project figcaption { text-align:center; font-size:.82rem; opacity:.8; margin:.45rem 0; }
.speech-project video { width:100%; border-radius:8px; display:block; background:#000; }
.speech-project .sp-arch { display:grid; grid-template-columns:minmax(0, 1.6fr) minmax(0,1fr); align-items:start; gap:1rem; }
.speech-project .sp-arch figure { margin:0; }
.speech-project .sp-arch img { max-height:460px; object-fit:contain; }
.speech-project .sp-table { overflow-x:auto; margin:1rem 0; }
.speech-project table { min-width:420px; width:100%; border-collapse:collapse; font-size:.89rem; }
.speech-project th, .speech-project td { text-align:left; padding:.55rem .7rem; border-bottom:1px solid var(--sp-border); vertical-align:top; }
.speech-project th { color:var(--sp-accent); font-weight:600; }
.speech-project .sp-note { border-left:3px solid var(--sp-accent); padding:.6rem .85rem; background:var(--global-card-bg-color); border-radius:0 6px 6px 0; }
.speech-project .sp-note p { margin:0; }
.speech-project .sp-pipeline { display:flex; align-items:stretch; flex-wrap:wrap; gap:.45rem; margin:1rem 0 1.4rem; }
.speech-project .sp-stage { flex:1 1 110px; padding:.7rem .55rem; border:1px solid var(--sp-border); border-radius:7px; text-align:center; background:var(--global-card-bg-color); }
.speech-project .sp-stage strong { display:block; font-size:.89rem; color:var(--sp-accent); }
.speech-project .sp-stage small { display:block; font-size:.75rem; margin-top:.25rem; }
.speech-project .sp-arrow { align-self:center; color:var(--sp-accent); }
.speech-project .sp-matrix { max-width:490px; margin-left:auto; margin-right:auto; }
.speech-project .sp-refs { list-style:none; padding-left:0; }
.speech-project .sp-refs li + li { margin-top:.6rem; }
@media(max-width:650px) { .speech-project .sp-arch { grid-template-columns:1fr; } .speech-project .sp-arch img { max-height:390px; } .speech-project .sp-arrow { display:none; } .speech-project .sp-stage { flex-basis:40%; } .speech-project .sp-grid { grid-template-columns:repeat(2,minmax(0,1fr)); } .speech-project .sp-figure { padding:6px; } }

.speech-project .sp-arch { align-items:stretch; gap:1rem; grid-template-columns:minmax(0,1.38fr) minmax(0,1fr); }
.speech-project .sp-diagram { display:flex; flex-direction:column; height:100%; padding:1rem .9rem; border:1px solid var(--sp-border); border-radius:10px; background:var(--global-card-bg-color); }
.speech-project .sp-diagram figcaption { font-size:.95rem; font-weight:600; text-align:left; opacity:1; margin:0 0 .85rem; padding:0 0 .65rem; border-bottom:1px solid var(--sp-border); color:var(--global-text-color); }
.speech-project .sp-flow { display:flex; flex-direction:column; align-items:stretch; justify-content:center; flex:1; gap:0; }
.speech-project .sp-node { min-width:0; border:1px solid var(--sp-border); border-radius:7px; background:var(--global-bg-color); padding:.55rem .65rem; text-align:center; line-height:1.35; flex:1; }
.speech-project .sp-node strong { display:block; font-size:.86rem; font-weight:600; color:var(--global-text-color); overflow-wrap:normal; }
.speech-project .sp-node small { display:block; opacity:.8; margin-top:.25rem; font-size:.73rem; line-height:1.35; }
.speech-project .sp-node.sp-key { border-color:var(--sp-accent); background:var(--global-bg-color); background:color-mix(in srgb,var(--sp-accent) 8%,var(--global-bg-color)); }
.speech-project .sp-node.sp-key strong { color:var(--sp-accent); }
.speech-project .sp-flow-row { display:flex; align-items:stretch; gap:.35rem; min-width:0; }
.speech-project .sp-flow-row .sp-node { display:flex; flex-direction:column; align-items:center; justify-content:center; }
.speech-project .sp-connector { display:flex; flex:none; align-items:center; justify-content:center; color:var(--sp-accent); font-size:1.04rem; line-height:1; height:1.1rem; }
.speech-project .sp-flow-row .sp-connector { align-self:center; height:auto; }
.speech-project .sp-flow-caption { font-size:.73rem; text-align:center; opacity:.78; margin:.3rem 0 0; line-height:1.4; }
.speech-project .sp-encoder-box { border:1px solid var(--sp-border); border-radius:8px; padding:.55rem; margin:0; background:transparent; }
.speech-project .sp-encoder-title { color:var(--sp-accent); font-size:.74rem; font-weight:600; margin:0 0 .55rem; text-align:center; }
@media(max-width:760px) { .speech-project .sp-arch { grid-template-columns:minmax(0,1fr); } .speech-project .sp-diagram { height:auto; } }
@media(max-width:370px) { .speech-project .sp-flow-row { gap:.15rem; } .speech-project .sp-node { padding:.45rem .3rem; } .speech-project .sp-node strong { font-size:.77rem; } }
</style>

<div class="speech-project">
<div class="sp-meta">
<span>PNPL 2025 · NeurIPS Competition Track</span>
<span>Research internship · IIT Madras</span>
<span>MEG · Neural Decoding · Deep Learning</span>
</div>

<section class="sp-section" style="margin-top:0">
<h2>Research overview</h2>
<p class="sp-lead">How can we identify moments of speech perception directly from non-invasive brain recordings? This project investigates binary speech-versus-silence detection using magnetoencephalography (MEG), as part of the 2025 Phoneme Neural Processing and Learning (PNPL) competition.</p>
<p>Unlike speech recognition from an audio waveform, the model receives neural recordings from a participant listening to audiobooks. The objective is to predict whether the corresponding auditory stimulus contains speech or silence. This is a foundational step toward more expressive non-invasive neural speech decoding systems, rather than a system for decoding speech production or imagined speech.</p>
<div class="sp-grid">
<div class="sp-card"><span class="sp-stat">50+ h</span><span class="sp-label">Within-subject MEG data</span></div>
<div class="sp-card"><span class="sp-stat">306</span><span class="sp-label">MEG sensors available</span></div>
<div class="sp-card"><span class="sp-stat">250 Hz</span><span class="sp-label">Competition sampling rate</span></div>
<div class="sp-card"><span class="sp-stat">0.8 s</span><span class="sp-label">Input window length</span></div>
</div>
<figure>
<video controls playsinline preload="metadata" poster="{{ '/assets/img/speech_detection.png' | relative_url }}">
<source src="{{ '/assets/video/speech_detection.mp4' | relative_url }}" type="video/mp4">
Your browser does not support embedded video.
</video>
<figcaption>Speech detection task demonstration. Source: <a href="https://libribrain.com/editions/2025/">PNPL 2025 / LibriBrain</a>.</figcaption>
</figure>
</section>

<section class="sp-section">
<h2>Dataset &amp; problem formulation</h2>
<p>The LibriBrain dataset comprises more than 50 hours of MEG recordings from a single participant listening to seven Sherlock Holmes audiobooks from LibriVox. Its depth makes it suitable for investigating temporal patterns of neural responses to naturalistic speech.</p>
<p>The recordings were acquired using a MEGIN Triux Neo system in a magnetically shielded room with head-position monitoring. MEG was recorded with 102 magnetometers and 204 planar gradiometers, alongside auxiliary EOG, ECG and EMG signals used to monitor physiological artifacts.</p>
<div class="sp-table">
<table>
<thead><tr><th>Recording / task parameter</th><th>Specification</th></tr></thead>
<tbody>
<tr><td>Original sampling rate</td><td>1,000 Hz</td></tr>
<tr><td>Acquisition filtering</td><td>0.01–330 Hz bandpass; 50 and 100 Hz notch filters</td></tr>
<tr><td>Competition data sampling rate</td><td>250 Hz (4 ms per sample)</td></tr>
<tr><td>Window size</td><td>0.8 seconds / 200 time points</td></tr>
<tr><td>Model input channels</td><td>23 auditory-sensitive MEG sensors selected from 306</td></tr>
<tr><td>Binary target</td><td>0 = Silence; 1 = Speech</td></tr>
</tbody>
</table>
</div>
</section>

<section class="sp-section">
<h2>Signal preprocessing</h2>
<p>Neural measurements contain physiological artifacts as well as activity related to speech perception. Our preprocessing focused on making the recordings suitable for temporal learning:</p>
<ul>
<li><strong>Z-score normalization:</strong> standardize signal amplitudes and reduce variation in scale.</li>
<li><strong>Independent component analysis (ICA):</strong> identify and remove components associated with eye movements, heartbeat and breathing.</li>
<li><strong>Sensor selection:</strong> restrict the model input to 23 sensors sensitive to auditory-cortical activity.</li>
<li><strong>Windowing:</strong> organize time-aligned MEG segments into 200-sample input windows.</li>
</ul>
<figure>
<img class="sp-figure" src="{{ '/assets/img/meg_speech_ica.png' | relative_url }}" alt="Independent components of MEG before and after removing noisy components" loading="lazy">
<figcaption>Independent component analysis and artifact removal, as documented in the project report.</figcaption>
</figure>
<figure>
<img class="sp-figure" src="{{ '/assets/img/meg_speech_heartbeat.png' | relative_url }}" alt="Example of heartbeat-related interference in neural recordings" loading="lazy">
<figcaption>Physiological interference associated with heartbeat in sample recordings.</figcaption>
</figure>
</section>

<section class="sp-section">
<h2>Model architecture</h2>
<p>The attention-based model combines local temporal feature extraction with an encoder-only Transformer. Three one-dimensional convolutional layers transform the input into a compact sequence of feature vectors. Positional embeddings retain temporal order; two Transformer encoder layers with eight attention heads and GELU activation learn contextual dependencies across the sequence. An adaptive average pooling layer, flattening and a linear classification head produce one binary prediction per window.</p>
<div class="sp-pipeline" aria-label="Model pipeline">
<div class="sp-stage"><strong>MEG input</strong><small>23 × 200</small></div><span class="sp-arrow" aria-hidden="true">→</span>
<div class="sp-stage"><strong>Conv1D × 3</strong><small>128 × 50</small></div><span class="sp-arrow" aria-hidden="true">→</span>
<div class="sp-stage"><strong>Transformer × 2</strong><small>50 temporal tokens</small></div><span class="sp-arrow" aria-hidden="true">→</span>
<div class="sp-stage"><strong>Adaptive pooling</strong><small>128 × 10</small></div><span class="sp-arrow" aria-hidden="true">→</span>
<div class="sp-stage"><strong>Linear classifier</strong><small>Speech / silence</small></div>
</div>
<div class="sp-arch">
<figure class="sp-diagram" aria-label="Full CNN Transformer speech detection architecture">
<figcaption>CNN–Transformer architecture</figcaption>
<div class="sp-flow">
<div class="sp-node sp-key"><strong>MEG recordings</strong><small>23 sensors × 200 time points</small></div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-flow-row">
<div class="sp-node"><strong>Conv1D</strong></div><span class="sp-connector" aria-hidden="true">→</span>
<div class="sp-node"><strong>Conv1D</strong></div><span class="sp-connector" aria-hidden="true">→</span>
<div class="sp-node"><strong>Conv1D</strong></div>
</div>
<div class="sp-flow-caption">128 features × 50 time steps</div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-node"><strong>Positional embedding</strong><small>50 temporal tokens, 128 dimensions</small></div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-node sp-key"><strong>Transformer encoder × 2</strong><small>8 attention heads · GELU activation</small></div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-flow-row"><div class="sp-node"><strong>Adaptive average pooling</strong><small>128 × 10</small></div><span class="sp-connector" aria-hidden="true">→</span><div class="sp-node"><strong>Flatten</strong><small>1280 features</small></div></div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-flow-row"><div class="sp-node"><strong>Linear</strong><small>1 output logit</small></div><span class="sp-connector" aria-hidden="true">→</span><div class="sp-node sp-key"><strong>Probability</strong><small>Speech / silence</small></div></div>
</div>
</figure>
<figure class="sp-diagram" aria-label="Transformer encoder structure with positional embeddings and two encoder layers">
<figcaption>Transformer encoder structure</figcaption>
<div class="sp-flow">
<div class="sp-node sp-key"><strong>Output embeddings from CNN</strong><small>50 tokens × 128 features</small></div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-node"><strong>+ Positional embedding</strong></div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-encoder-box">
<div class="sp-encoder-title">Encoder layer × 2</div>
<div class="sp-node"><strong>Layer normalization</strong></div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-node sp-key"><strong>Multi-head attention</strong><small>8 heads</small></div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-node"><strong>Layer normalization</strong></div>
<div class="sp-connector" aria-hidden="true">↓</div>
<div class="sp-node"><strong>Feed-forward network</strong><small>GELU activation</small></div>
</div>
</div>
</figure>
</div>
<h3>Tensor dimensions</h3>
<div class="sp-table">
<table>
<thead><tr><th>Stage</th><th>Output shape</th></tr></thead>
<tbody>
<tr><td>Input MEG batch</td><td>(32, 23, 200)</td></tr>
<tr><td>Three Conv1D layers</td><td>(32, 128, 50)</td></tr>
<tr><td>Transpose to temporal tokens</td><td>(32, 50, 128)</td></tr>
<tr><td>Two Transformer encoders</td><td>(32, 50, 128)</td></tr>
<tr><td>Transpose back</td><td>(32, 128, 50)</td></tr>
<tr><td>Adaptive average pooling</td><td>(32, 128, 10)</td></tr>
<tr><td>Flatten</td><td>(32, 1280)</td></tr>
<tr><td>Linear output</td><td>(32, 1)</td></tr>
</tbody>
</table>
</div>
</section>

<section class="sp-section">
<h2>Training &amp; class imbalance</h2>
<p>Speech occurs considerably more frequently than silence in the training data. An early binary cross-entropy experiment achieved approximately 89% accuracy but a macro-F1 below 0.50, illustrating how a majority-class bias can make accuracy misleading.</p>
<p>We adopted focal loss to downweight easily classified examples and concentrate learning on difficult predictions. This helped address weaker performance on silence segments. Macro-F1, the unweighted average of per-class F1 scores, was used for evaluation so both classes contribute equally.</p>
<div class="sp-table">
<table>
<thead><tr><th>Training parameter</th><th>Configuration</th></tr></thead>
<tbody>
<tr><td>Optimizer</td><td>AdamW</td></tr>
<tr><td>Learning rate</td><td>0.0001 (constant)</td></tr>
<tr><td>Batch size</td><td>32</td></tr>
<tr><td>Dropout rates</td><td>0.5, 0.25</td></tr>
<tr><td>Loss function</td><td>Focal loss</td></tr>
<tr><td>Epochs</td><td>15</td></tr>
</tbody>
</table>
</div>
<figure>
<img class="sp-figure" src="{{ '/assets/img/meg_speech_training_curves.png' | relative_url }}" alt="Training and validation loss and accuracy curves over 15 epochs" loading="lazy">
<figcaption>Training and validation loss (left) and accuracy (right), from the original report.</figcaption>
</figure>
</section>

<section class="sp-section">
<h2>Results &amp; analysis</h2>
<div class="sp-grid">
<div class="sp-card"><span class="sp-stat">0.72</span><span class="sp-label">Validation macro-F1</span></div>
<div class="sp-card"><span class="sp-stat">0.63</span><span class="sp-label">Held-out macro-F1</span></div>
</div>
<p>These are the final evaluation scores of the attention-based experiment reported in the internship documentation, not leaderboard scores. The difference between validation and held-out performance suggests that generalization across recordings remains a challenge.</p>
<figure class="sp-matrix">
<img class="sp-figure" src="{{ '/assets/img/meg_speech_confusion_matrix.png' | relative_url }}" alt="Reported confusion matrix: true silence predicted as silence 4903 and speech 4385; true speech predicted as silence 3806 and speech 34944" loading="lazy">
<figcaption>Confusion matrix from the project report. The report does not identify the evaluation split for this figure.</figcaption>
</figure>
<p>The confusion matrix illustrates why the minority silence class is especially important: the model recognizes many speech segments correctly, but confusion between silence and speech remains substantial.</p>
</section>

<section class="sp-section">
<h2>Challenges &amp; conclusions</h2>
<ul>
<li><strong>Residual artifacts:</strong> physiological noise remained even after signal cleaning, making neural patterns harder to distinguish.</li>
<li><strong>Data scale:</strong> approximately 100 GB of data in the project workflow required careful loading, preprocessing and memory management.</li>
<li><strong>Generalization:</strong> the validation-to-holdout gap highlights a possible distribution shift and motivates robust preprocessing and evaluation across recordings.</li>
</ul>
<p>The project demonstrates a complete neural time-series classification workflow, from large-scale MEG preprocessing to attention-based temporal modeling and class-balanced evaluation. It also underscores the importance of evaluating neural decoding models beyond raw accuracy.</p>
</section>

<section class="sp-section">
<h2>Resources</h2>
<ul class="sp-refs">
<li><a href="https://libribrain.com/editions/2025/">PNPL 2025 Competition</a> — competition overview and benchmark.</li>
<li><a href="https://arxiv.org/abs/2506.10165">The 2025 PNPL Competition: Speech Detection and Phoneme Classification in the LibriBrain Dataset</a> — competition paper.</li>
<li><a href="https://arxiv.org/abs/2506.02098">LibriBrain: Over 50 Hours of Within-Subject MEG to Improve Speech Decoding Methods at Scale</a> — dataset paper.</li>
</ul>
</section>
</div>
