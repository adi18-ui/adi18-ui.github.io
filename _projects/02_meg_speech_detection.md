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

.speech-project .sp-training-charts { margin:1.2rem 0 0; --sp-training:var(--sp-accent); --sp-validation:#d18b40; }
.speech-project .sp-chart-row { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:1rem; }
.speech-project .sp-chart-card { border:1px solid var(--sp-border); border-radius:10px; padding:.85rem .9rem .65rem; background:var(--global-card-bg-color); min-width:0; }
.speech-project .sp-chart-card h3 { margin:0 0 .9rem; color:var(--global-text-color); font-size:1rem; font-weight:600; }
.speech-project .sp-chart-legend { display:flex; flex-wrap:wrap; align-items:center; justify-content:flex-end; gap:1rem; font-size:.8rem; margin:0 0 .65rem; }
.speech-project .sp-chart-legend span { display:inline-flex; align-items:center; gap:.35rem; }
.speech-project .sp-chart-legend i { width:1.3rem; height:3px; display:inline-block; border-radius:2px; }
.speech-project .sp-chart-train { background:var(--sp-training); }
.speech-project .sp-chart-val { background:var(--sp-validation); }
.speech-project .sp-chart-axis { padding:.35rem .3rem 0 2.85rem; }
.speech-project .sp-chart-plot { height:clamp(190px,22vw,255px); position:relative; border-left:1px solid var(--sp-border); border-bottom:1px solid var(--sp-border); }
.speech-project .sp-chart-gridline { position:absolute; left:0; right:0; border-top:1px solid var(--sp-border); }
.speech-project .sp-chart-gridline span { position:absolute; right:calc(100% + .48rem); transform:translateY(-50%); white-space:nowrap; font-size:.72rem; line-height:1; opacity:.83; font-variant-numeric:tabular-nums; }
.speech-project .sp-chart-stroke { position:absolute; inset:0; pointer-events:none; }
.speech-project .sp-chart-tick { position:absolute; top:calc(100% + .4rem); transform:translateX(-50%); font-size:.7rem; line-height:1; opacity:.83; font-variant-numeric:tabular-nums; }
.speech-project .sp-chart-xlabel { text-align:center; margin-top:1.55rem; font-size:.76rem; opacity:.85; }
@media(max-width:760px) { .speech-project .sp-chart-row { grid-template-columns:minmax(0,1fr); } .speech-project .sp-chart-plot { height:225px; } }

.speech-project .sp-cm { max-width:480px; margin:1.15rem auto; padding:.9rem 1rem 1rem; border:1px solid var(--sp-border); border-radius:10px; background:var(--global-card-bg-color); }
.speech-project .sp-cm h3 { margin:0 0 .55rem; font-size:1rem; text-align:center; }
.speech-project .sp-cm-axis-title { text-align:center; font-size:.8rem; margin:0 0 .45rem; opacity:.85; }
.speech-project .sp-cm-grid { display:grid; grid-template-columns:minmax(70px,.8fr) repeat(2,minmax(0,1fr)); gap:4px; align-items:stretch; font-size:.8rem; text-align:center; }
.speech-project .sp-cm-grid .sp-cm-label { align-self:center; font-weight:500; }
.speech-project .sp-cm-count { display:flex; align-items:center; justify-content:center; min-height:clamp(65px,11vw,110px); border-radius:4px; font-size:1.05rem; font-weight:600; font-variant-numeric:tabular-nums; color:#12324d; }
.speech-project .sp-cm-count.sp-cm-high { color:white; }
.speech-project .sp-cm figcaption { margin:.75rem 0 0; line-height:1.5; }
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
<div style="position:relative;overflow:hidden;border-radius:8px;background:#fff;line-height:0;container-type:inline-size;">
<video autoplay muted loop playsinline preload="auto" poster="{{ '/assets/img/speech_detection.png' | relative_url }}">
<source src="{{ '/assets/video/speech_detection.mp4' | relative_url }}" type="video/mp4">
Your browser does not support embedded video.
</video>
<span aria-hidden="true" style="position:absolute;top:0;left:0;width:85%;height:15%;background:#fff;pointer-events:none;"></span>
<span aria-hidden="true" style="position:absolute;top:0;left:0;width:100%;height:15%;display:flex;align-items:center;justify-content:center;color:#000;font-family:Arial,Helvetica,sans-serif;font-size:6.3cqw;font-weight:700;line-height:1;white-space:nowrap;pointer-events:none;">Speech Detection</span>
</div>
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
</section>

<section class="sp-section">
<h2>Training &amp; class imbalance</h2>
<p>Speech occurs considerably more frequently than silence in the training data. In an imbalanced dataset, a majority-class bias can make accuracy misleading.</p>
<p>We adopted focal loss to downweight easily classified examples and concentrate learning on difficult predictions. This helped address weaker performance on silence segments. Macro-F1, the unweighted average of per-class F1 scores, was used for evaluation so both classes contribute equally.</p>
<div class="sp-table">
<table>
<thead><tr><th>Training parameter</th><th>Configuration</th></tr></thead>
<tbody>
<tr><td>Optimizer</td><td>AdamW</td></tr>
<tr><td>Learning rate</td><td>0.0001 (constant)</td></tr>
<tr><td>Batch size</td><td>32</td></tr>
<tr><td>Dropout rates</td><td>0.5, 0.25</td></tr>
<tr><td>Loss function</td><td>Focal loss (α = 0.25, γ = 2)</td></tr>
<tr><td>Epochs</td><td>15</td></tr>
</tbody>
</table>
</div>
<figure class="sp-training-charts">
<div class="sp-chart-legend"><span><i class="sp-chart-train"></i>Training</span><span><i class="sp-chart-val"></i>Validation</span></div>
<div class="sp-chart-row">
<div class="sp-chart-card"><h3>Loss</h3>
<div class="sp-chart-axis" role="img" aria-label="Loss across 15 epochs, taken from the saved notebook logs.">
<div class="sp-chart-plot">
<div class="sp-chart-gridline" style="top:9.091%"><span>0.028</span></div>
<div class="sp-chart-gridline" style="top:27.273%"><span>0.027</span></div>
<div class="sp-chart-gridline" style="top:45.455%"><span>0.026</span></div>
<div class="sp-chart-gridline" style="top:63.636%"><span>0.025</span></div>
<div class="sp-chart-gridline" style="top:81.818%"><span>0.024</span></div>
<div class="sp-chart-gridline" style="top:100.000%"><span>0.023</span></div>
<div class="sp-chart-stroke sp-chart-train" style="clip-path:polygon(4.000% 8.641%,10.571% 43.186%,17.143% 54.095%,23.714% 63.186%,30.286% 68.641%,36.857% 72.277%,43.429% 77.732%,50.000% 81.368%,56.571% 83.186%,63.143% 85.005%,69.714% 86.823%,76.286% 90.459%,82.857% 90.459%,89.429% 94.095%,96.000% 95.914%,96.000% 96.814%,89.429% 94.995%,82.857% 91.359%,76.286% 91.359%,69.714% 87.723%,63.143% 85.905%,56.571% 84.086%,50.000% 82.268%,43.429% 78.632%,36.857% 73.177%,30.286% 69.541%,23.714% 64.086%,17.143% 54.995%,10.571% 44.086%,4.000% 9.541%)"></div>
<div class="sp-chart-stroke sp-chart-val" style="clip-path:polygon(4.000% 34.095%,10.571% 54.095%,17.143% 54.095%,23.714% 70.459%,30.286% 72.277%,36.857% 79.550%,43.429% 79.550%,50.000% 75.914%,56.571% 72.277%,63.143% 85.005%,69.714% 66.823%,76.286% 86.823%,82.857% 77.732%,89.429% 83.186%,96.000% 90.459%,96.000% 91.359%,89.429% 84.086%,82.857% 78.632%,76.286% 87.723%,69.714% 67.723%,63.143% 85.905%,56.571% 73.177%,50.000% 76.814%,43.429% 80.450%,36.857% 80.450%,30.286% 73.177%,23.714% 71.359%,17.143% 54.995%,10.571% 54.995%,4.000% 34.995%)"></div>
<span class="sp-chart-tick" style="left:4.000%">1</span>
<span class="sp-chart-tick" style="left:17.143%">3</span>
<span class="sp-chart-tick" style="left:30.286%">5</span>
<span class="sp-chart-tick" style="left:43.429%">7</span>
<span class="sp-chart-tick" style="left:56.571%">9</span>
<span class="sp-chart-tick" style="left:69.714%">11</span>
<span class="sp-chart-tick" style="left:82.857%">13</span>
<span class="sp-chart-tick" style="left:96.000%">15</span>
</div>
<div class="sp-chart-xlabel">Epoch</div>
</div>
</div>
<div class="sp-chart-card"><h3>Accuracy</h3>
<div class="sp-chart-axis" role="img" aria-label="Accuracy across 15 epochs, taken from the saved notebook logs.">
<div class="sp-chart-plot">
<div class="sp-chart-gridline" style="top:6.667%"><span>0.84</span></div>
<div class="sp-chart-gridline" style="top:20.000%"><span>0.82</span></div>
<div class="sp-chart-gridline" style="top:33.333%"><span>0.80</span></div>
<div class="sp-chart-gridline" style="top:46.667%"><span>0.78</span></div>
<div class="sp-chart-gridline" style="top:60.000%"><span>0.76</span></div>
<div class="sp-chart-gridline" style="top:73.333%"><span>0.74</span></div>
<div class="sp-chart-gridline" style="top:86.667%"><span>0.72</span></div>
<div class="sp-chart-gridline" style="top:100.000%"><span>0.70</span></div>
<div class="sp-chart-stroke sp-chart-train" style="clip-path:polygon(4.000% 96.483%,10.571% 77.617%,17.143% 71.083%,23.714% 66.217%,30.286% 63.683%,36.857% 62.083%,43.429% 59.750%,50.000% 58.283%,56.571% 57.550%,63.143% 56.150%,69.714% 55.683%,76.286% 54.417%,82.857% 52.817%,89.429% 52.750%,96.000% 51.683%,96.000% 52.583%,89.429% 53.650%,82.857% 53.717%,76.286% 55.317%,69.714% 56.583%,63.143% 57.050%,56.571% 58.450%,50.000% 59.183%,43.429% 60.650%,36.857% 62.983%,30.286% 64.583%,23.714% 67.117%,17.143% 71.983%,10.571% 78.517%,4.000% 97.383%)"></div>
<div class="sp-chart-stroke sp-chart-val" style="clip-path:polygon(4.000% 25.683%,10.571% 15.550%,17.143% 13.217%,23.714% 10.483%,30.286% 10.150%,36.857% 8.217%,43.429% 7.950%,50.000% 9.950%,56.571% 12.483%,63.143% 5.817%,69.714% 6.083%,76.286% 5.083%,82.857% 11.150%,89.429% 5.817%,96.000% 5.483%,96.000% 6.383%,89.429% 6.717%,82.857% 12.050%,76.286% 5.983%,69.714% 6.983%,63.143% 6.717%,56.571% 13.383%,50.000% 10.850%,43.429% 8.850%,36.857% 9.117%,30.286% 11.050%,23.714% 11.383%,17.143% 14.117%,10.571% 16.450%,4.000% 26.583%)"></div>
<span class="sp-chart-tick" style="left:4.000%">1</span>
<span class="sp-chart-tick" style="left:17.143%">3</span>
<span class="sp-chart-tick" style="left:30.286%">5</span>
<span class="sp-chart-tick" style="left:43.429%">7</span>
<span class="sp-chart-tick" style="left:56.571%">9</span>
<span class="sp-chart-tick" style="left:69.714%">11</span>
<span class="sp-chart-tick" style="left:82.857%">13</span>
<span class="sp-chart-tick" style="left:96.000%">15</span>
</div>
<div class="sp-chart-xlabel">Epoch</div>
</div>
</div>
</div>
<figcaption>Training and validation loss and accuracy over 15 epochs, taken directly from the focal-loss notebook's saved logs. The training accuracy uses a raw-logit threshold of 0.5, whereas validation uses a sigmoid-probability threshold of 0.5, so the accuracy curves are not directly comparable.</figcaption>
</figure>
</section>

<section class="sp-section">
<h2>Results &amp; analysis</h2>
<p>For this experiment, we shuffled the dataset windows and used a 60/20/20 split for training, validation and testing. Each 200-sample window was assigned its majority label, with ties treated as silence. The internal test score comes from the saved focal-loss notebook, while the held-out score is taken from the internship report. Neither is a competition leaderboard score.</p>
<div class="sp-grid">
<div class="sp-card"><span class="sp-stat">0.720</span><span class="sp-label">Internal test macro-F1</span></div>
<div class="sp-card"><span class="sp-stat">0.63</span><span class="sp-label">Held-out macro-F1 (internship report)</span></div>
</div>
<p>Among the saved checkpoints, the one selected for best validation accuracy (epoch 12, 84.17%) also had the highest recorded test macro-F1. Its confusion matrix and per-class scores are shown below, based on 48,038 test windows.</p>
<figure class="sp-cm">
<h3>Confusion matrix</h3>
<div class="sp-cm-axis-title">Predicted label</div>
<div class="sp-cm-grid" role="img" aria-label="Internal test confusion matrix: true silence predicted as silence 6256 and speech 3032; true speech predicted as silence 6455 and speech 32295. Rows are true labels and columns are predicted labels.">
<div class="sp-cm-label" style="font-size:.72rem;opacity:.8">True label</div><div class="sp-cm-label">Silence</div><div class="sp-cm-label">Speech</div>
<div class="sp-cm-label">Silence</div><div class="sp-cm-count" style="background:#bcd8ee">6,256</div><div class="sp-cm-count" style="background:#e1eff9">3,032</div>
<div class="sp-cm-label">Speech</div><div class="sp-cm-count" style="background:#b6d5ed">6,455</div><div class="sp-cm-count sp-cm-high" style="background:#12568c">32,295</div>
</div>
<figcaption>Internal test split · Best validation accuracy checkpoint · 48,038 windows.</figcaption>
</figure>
<div class="sp-table">
<table>
<thead><tr><th>Class</th><th>Precision</th><th>Recall</th><th>F1</th><th>Support</th></tr></thead>
<tbody>
<tr><td>Silence</td><td>0.4922</td><td>0.6736</td><td>0.5688</td><td>9,288</td></tr>
<tr><td>Speech</td><td>0.9142</td><td>0.8334</td><td>0.8719</td><td>38,750</td></tr>
<tr><td><strong>Macro average</strong></td><td>0.7032</td><td>0.7535</td><td><strong>0.7203</strong></td><td>48,038</td></tr>
</tbody>
</table>
</div>
<p>The model correctly identified 6,256 of the 9,288 silence windows, but still made more mistakes with silence than with speech in terms of F1. This illustrates why macro-F1 is important when the two classes occur at different frequencies.</p>
</section>

<section class="sp-section">
<h2>Challenges &amp; conclusions</h2>
<ul>
<li><strong>Residual artifacts:</strong> physiological noise remained even after signal cleaning, making neural patterns harder to distinguish.</li>
<li><strong>Data scale:</strong> approximately 100 GB of data in the project workflow required careful loading, preprocessing and memory management.</li>
<li><strong>Generalization:</strong> the lower held-out score reported in the internship documentation highlights the challenge of generalizing across recordings. The notebook's internal test split is not a substitute for independent holdout evaluation.</li>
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
