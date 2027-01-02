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

<style>
.elmo-project { --elmo-accent:var(--global-theme-color); --elmo-border:var(--global-divider-color); }
.elmo-project section { margin:2.3rem 0; }
.elmo-project section:first-of-type { margin-top:0; }
.elmo-project h2 { font-size:1.5rem; font-weight:600; line-height:1.35; border-left:3px solid var(--elmo-accent); padding-left:.75rem; margin:0 0 1rem; }
.elmo-project h3 { font-size:1.05rem; font-weight:600; margin:0 0 .55rem; }
.elmo-project p { line-height:1.7; text-align:justify; }
.elmo-project .elmo-diagram { border:1px solid var(--elmo-border); border-radius:10px; background:var(--global-card-bg-color); padding:1.2rem; margin:1.1rem 0; }
.elmo-project .elmo-flow { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:1.35rem; }
.elmo-project .elmo-node { min-width:0; position:relative; display:flex; flex-direction:column; justify-content:center; text-align:center; border:1px solid var(--elmo-border); border-radius:7px; padding:.72rem .5rem; background:var(--global-bg-color); }
.elmo-project .elmo-node strong { display:block; font-size:.9rem; font-weight:600; line-height:1.35; }
.elmo-project .elmo-node small { display:block; font-size:.76rem; line-height:1.4; margin-top:.3rem; opacity:.85; }
.elmo-project .elmo-flow .elmo-node:not(:last-child)::after { content:"→"; position:absolute; left:100%; width:1.35rem; top:50%; transform:translateY(-50%); color:var(--elmo-accent); font-size:1.1rem; }
.elmo-project .elmo-down { color:var(--elmo-accent); text-align:center; font-size:1.25rem; line-height:1.3; margin:.4rem 0; }
.elmo-project .elmo-stage { text-align:center; font-weight:600; font-size:.9rem; margin:.15rem 0 .7rem; color:var(--elmo-accent); }
.elmo-project .elmo-branches { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:.9rem; }
.elmo-project .elmo-branch { border:1px solid var(--elmo-border); border-radius:8px; padding:.85rem; min-width:0; }
.elmo-project .elmo-branch h3 { text-align:center; margin:0 0 .7rem; color:var(--elmo-accent); }
.elmo-project .elmo-branch .elmo-node { border-color:var(--elmo-accent); background:color-mix(in srgb,var(--elmo-accent) 6%,var(--global-bg-color)); }
.elmo-project .elmo-output { border:1px solid var(--elmo-accent); background:color-mix(in srgb,var(--elmo-accent) 7%,var(--global-bg-color)); width:min(100%,580px); margin:0 auto; }
.elmo-project .elmo-output strong { color:var(--elmo-accent); }
.elmo-project figcaption { text-align:center; font-size:.8rem; line-height:1.5; opacity:.8; margin:.85rem 0 0; }
.elmo-project .elmo-versions { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:1rem; margin-top:1rem; }
.elmo-project .elmo-version { border:1px solid var(--elmo-border); border-radius:8px; background:var(--global-card-bg-color); padding:1rem; }
.elmo-project .elmo-version p { margin:0; font-size:.93rem; text-align:left; }
@media(max-width:767px) {
  .elmo-project .elmo-flow { grid-template-columns:minmax(0,1fr); gap:1.4rem; }
  .elmo-project .elmo-flow .elmo-node:not(:last-child)::after { content:"↓"; top:100%; left:50%; transform:translateX(-50%); height:1.4rem; }
  .elmo-project p { text-align:left; }
}
@media(max-width:460px) {
  .elmo-project .elmo-versions { grid-template-columns:minmax(0,1fr); }
  .elmo-project .elmo-diagram { padding:.7rem; }
  .elmo-project .elmo-branches { gap:.45rem; }
  .elmo-project .elmo-branch { padding:.45rem; }
  .elmo-project .elmo-branch h3 { font-size:.85rem; }
}
</style>

<div class="elmo-project" markdown="0">
  <section>
    <h2>Overview</h2>
    <p>I implemented ELMo (Embeddings from Language Models) from scratch in PyTorch to understand how contextual word embeddings are learned, starting with a smaller model before moving towards the architecture described by Peters et al. (2018).</p>
    <p>Unlike static word embeddings, ELMo represents a word based on the sentence it appears in. For example, the word <em>bank</em> should have different representations in “I deposited money at the bank” and “We sat by the river bank”.</p>
  </section>

  <section>
    <h2>Model Architecture</h2>
    <p>The model starts at the character level rather than directly using word embeddings. A character CNN extracts features from each word, and highway layers and a linear projection turn them into word vectors. Two separate LSTM networks then process the sentence in opposite directions.</p>
    <figure class="elmo-diagram" aria-label="Version 2 model architecture: character IDs, character embeddings, parallel character CNNs with max pooling, highway layers and linear projection. Separate forward and backward two-layer projected LSTMs process the word vectors, with a residual connection at the second layer. The aligned top-layer outputs are concatenated into contextual word embeddings.">
      <div class="elmo-flow">
        <div class="elmo-node"><strong>Character IDs</strong><small>Up to 50 per word</small></div>
        <div class="elmo-node"><strong>Character Embeddings</strong><small>16 dimensions</small></div>
        <div class="elmo-node"><strong>Character CNNs</strong><small>7 filter widths · max pooling</small><small>Concatenate → 2,048 features</small></div>
        <div class="elmo-node"><strong>Highway &amp; Projection</strong><small>2 highway layers</small><small>512-dimensional word vector</small></div>
      </div>
      <div class="elmo-down" aria-hidden="true">↓</div>
      <div class="elmo-stage">Bidirectional language model</div>
      <div class="elmo-branches">
        <div class="elmo-branch">
          <h3>Forward LSTM · left to right</h3>
          <div class="elmo-node"><strong>Projected LSTM 1</strong><small>4,096 hidden units → 512</small></div>
          <div class="elmo-down" aria-hidden="true">↓</div>
          <div class="elmo-node"><strong>Projected LSTM 2</strong><small>4,096 → 512 · residual addition</small></div>
        </div>
        <div class="elmo-branch">
          <h3>Backward LSTM · right to left</h3>
          <div class="elmo-node"><strong>Projected LSTM 1</strong><small>4,096 hidden units → 512</small></div>
          <div class="elmo-down" aria-hidden="true">↓</div>
          <div class="elmo-node"><strong>Projected LSTM 2</strong><small>4,096 → 512 · residual addition</small></div>
        </div>
      </div>
      <div class="elmo-down" aria-hidden="true">↓</div>
      <div class="elmo-node elmo-output"><strong>Contextual Word Embeddings</strong><small>Align backward states and concatenate the two top-layer outputs · 1,024 dimensions per word</small></div>
      <figcaption>Architecture of my second implementation, based on the PyTorch notebook. Intermediate representations are also available from the encoder.</figcaption>
    </figure>
    <p>During training, the forward LSTM predicts the next word, while the backward LSTM predicts the previous word. Both directions use the same vocabulary prediction layer and sampled-softmax loss. The encoder can then be used to extract contextual embeddings without the prediction layer.</p>
  </section>

  <section>
    <h2>Implementations</h2>
    <div class="elmo-versions">
      <div class="elmo-version">
        <h3>Version 1 — WikiText-2</h3>
        <p>A smaller implementation trained on WikiText-2 Raw to understand the core architecture and experiment within limited GPU resources.</p>
      </div>
      <div class="elmo-version">
        <h3>Version 2 — One Billion Word Benchmark</h3>
        <p>A closer reproduction of the original architecture, trained for 15 epochs on a subset of the One Billion Word Language Model Benchmark.</p>
      </div>
    </div>
    <p style="margin-top:1rem">The goal was to understand and implement the model rather than reproduce the original ELMo training at its full scale.</p>
  </section>

  <section>
    <h2>Resources</h2>
    <p><a href="https://github.com/adi18-ui/ELMo-from-scratch">GitHub repository</a></p>
  </section>
</div>
