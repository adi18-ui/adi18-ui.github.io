---
layout: page
title: Hostile Content Detection
description: Hindi hostile-content classification using hybrid neural language models.
img: assets/img/hostile_content_detection.png
importance: 4
category: Research
related_publications: false
---

<style>
.hostile-project { --hp-accent:var(--global-theme-color); --hp-border:var(--global-divider-color); --hp-muted:#84939f; color:var(--global-text-color); }
.hostile-project .hp-meta { display:flex; flex-wrap:wrap; gap:.45rem 1.1rem; color:var(--hp-accent); font-size:.89rem; margin:0 0 1.5rem; }
.hostile-project section { margin:2.4rem 0; }
.hostile-project section:first-of-type { margin-top:0; }
.hostile-project h2 { font-size:1.5rem; font-weight:600; line-height:1.35; border-left:3px solid var(--hp-accent); padding-left:.75rem; margin:0 0 1rem; }
.hostile-project h3 { font-size:1.08rem; font-weight:600; margin:0 0 .6rem; }
.hostile-project p, .hostile-project li { line-height:1.7; }
.hostile-project p { text-align:justify; }
.hostile-project .hp-grid { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:.75rem; margin:1.2rem 0; }
.hostile-project .hp-card, .hostile-project .hp-panel { border:1px solid var(--hp-border); border-radius:9px; background:var(--global-card-bg-color); padding:.95rem 1rem; min-width:0; }
.hostile-project .hp-stat { display:block; color:var(--hp-accent); font-size:1.5rem; font-weight:600; line-height:1.3; }
.hostile-project .hp-label { font-size:.85rem; line-height:1.4; }
.hostile-project .hp-pair { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:1rem; margin:1rem 0; }
.hostile-project .hp-panel p:last-child { margin-bottom:0; }
.hostile-project .hp-tags { display:flex; flex-wrap:wrap; gap:.4rem; margin:.7rem 0 0; }
.hostile-project .hp-tags span { padding:.28rem .6rem; border:1px solid var(--hp-border); border-radius:5px; font-size:.8rem; background:var(--global-bg-color); }
.hostile-project .hp-composition { display:flex; overflow:hidden; height:15px; border-radius:5px; margin:.8rem 0 .55rem; background:var(--hp-border); }
.hostile-project .hp-hostile { background:var(--hp-accent); }
.hostile-project .hp-nonhostile { background:var(--hp-muted); }
.hostile-project .hp-legend { display:flex; flex-wrap:wrap; justify-content:space-between; gap:.5rem; font-size:.83rem; }
.hostile-project .hp-legend span { display:inline-flex; align-items:center; gap:.35rem; }
.hostile-project .hp-legend i { display:inline-block; width:.65rem; height:.65rem; border-radius:2px; }
.hostile-project .hp-table { overflow-x:auto; margin:1rem 0; }
.hostile-project table { width:100%; border-collapse:collapse; font-size:.89rem; min-width:340px; }
.hostile-project th, .hostile-project td { padding:.6rem .7rem; text-align:left; border-bottom:1px solid var(--hp-border); }
.hostile-project th { color:var(--hp-accent); font-weight:600; }
.hostile-project .hp-bars { display:grid; gap:.65rem; }
.hostile-project .hp-bar-label { display:flex; justify-content:space-between; align-items:baseline; gap:.5rem; font-size:.85rem; margin-bottom:.3rem; }
.hostile-project .hp-bar-label strong { font-variant-numeric:tabular-nums; }
.hostile-project .hp-track { height:11px; background:var(--hp-border); overflow:hidden; border-radius:4px; }
.hostile-project .hp-fill { height:100%; background:var(--hp-accent); border-radius:4px; }
.hostile-project .hp-baseline { background:var(--hp-muted); }
.hostile-project .hp-scale { display:flex; justify-content:space-between; font-size:.7rem; opacity:.75; margin-top:.3rem; }
.hostile-project .hp-diagram { padding:1.2rem; border:1px solid var(--hp-border); border-radius:10px; background:var(--global-card-bg-color); margin:1.2rem 0; }
.hostile-project .hp-flow { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:1.35rem; align-items:stretch; }
.hostile-project .hp-node { border:1px solid var(--hp-border); border-radius:7px; background:var(--global-bg-color); min-width:0; padding:.9rem .55rem; text-align:center; display:flex; flex-direction:column; align-items:center; justify-content:center; position:relative; }
.hostile-project .hp-node strong { display:block; font-size:.9rem; font-weight:600; line-height:1.35; }
.hostile-project .hp-node small { display:block; font-size:.76rem; line-height:1.4; margin-top:.35rem; opacity:.85; }
.hostile-project .hp-node.hp-key { border-color:var(--hp-accent); background:color-mix(in srgb,var(--hp-accent) 7%,var(--global-bg-color)); }
.hostile-project .hp-node.hp-key strong { color:var(--hp-accent); }
.hostile-project .hp-flow .hp-node:not(:last-child)::after { content:"→"; color:var(--hp-accent); position:absolute; left:100%; width:1.35rem; top:50%; transform:translateY(-50%); font-size:1.1rem; }
.hostile-project .hp-output-title { text-align:center; font-size:.86rem; color:var(--hp-accent); font-weight:600; margin:1.15rem 0 .6rem; }
.hostile-project .hp-output-title::before { content:"↓"; display:block; font-size:1.15rem; margin-bottom:.2rem; }
.hostile-project .hp-outputs { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:.8rem; }
.hostile-project .hp-output { border:1px solid var(--hp-accent); border-radius:7px; padding:.85rem; background:var(--global-bg-color); text-align:center; min-width:0; }
.hostile-project .hp-output strong { display:block; color:var(--hp-accent); font-size:.93rem; }
.hostile-project .hp-output small { display:block; margin-top:.35rem; font-size:.78rem; line-height:1.5; }
.hostile-project figcaption { text-align:center; font-size:.82rem; opacity:.83; line-height:1.5; margin:.85rem 0 0; }
.hostile-project .hp-note { border-left:3px solid var(--hp-accent); background:var(--global-card-bg-color); border-radius:0 6px 6px 0; padding:.75rem .95rem; margin:1rem 0; }
.hostile-project .hp-note p { margin:0; text-align:left; }
.hostile-project .hp-refs { padding-left:1.2rem; }
.hostile-project .hp-refs li + li { margin-top:.45rem; }
@media(max-width:767px) {
  .hostile-project .hp-grid { grid-template-columns:repeat(2,minmax(0,1fr)); }
  .hostile-project .hp-pair { grid-template-columns:minmax(0,1fr); }
  .hostile-project .hp-flow { grid-template-columns:minmax(0,1fr); gap:1.45rem; }
  .hostile-project .hp-flow .hp-node:not(:last-child)::after { content:"↓"; top:100%; left:50%; transform:translateX(-50%); height:1.45rem; }
}
@media(max-width:460px) {
  .hostile-project p { text-align:left; }
  .hostile-project .hp-outputs { grid-template-columns:minmax(0,1fr); }
  .hostile-project .hp-diagram { padding:.85rem; }
}
</style>

<div class="hostile-project" markdown="0">
  <div class="hp-meta">
    <span>Final-year research project · Haldia Institute of Technology</span>
    <span>Natural Language Processing · Deep Learning</span>
  </div>

  <section>
    <h2>Research Overview</h2>
    <p>This was my final-year research project at Haldia Institute of Technology, under the guidance of <a href="https://hithaldia.ac.in/faculty-profile?id=17">Ms. Angana Chakraborty</a>. We explored how deep learning could be used to identify hostile content in Hindi social media posts, both as a general category and by the type of hostility.</p>
    <p>Hindi is particularly challenging for this task because users often mix Hindi and English, write Hindi in Roman script, use informal spellings, and express hostility through sarcasm or emojis. Simply looking for offensive words is not enough; the model also needs to understand the context in which they appear.</p>
    <div class="hp-grid">
      <div class="hp-card"><span class="hp-stat">8,192</span><span class="hp-label">Labelled posts</span></div>
      <div class="hp-card"><span class="hp-stat">4</span><span class="hp-label">Hostility categories</span></div>
      <div class="hp-card"><span class="hp-stat">0.94</span><span class="hp-label">Best coarse-grained macro F1</span></div>
      <div class="hp-card"><span class="hp-stat">0.72</span><span class="hp-label">Best fine-grained macro F1</span></div>
    </div>
  </section>

  <section>
    <h2>Dataset &amp; Problem Formulation</h2>
    <p>We used the <a href="https://arxiv.org/abs/2011.03588">CONSTRAINT-2021 Hindi hostility benchmark</a>, which contains 8,192 social media posts. Of these, 3,834 posts have at least one hostile label, while the remaining 4,358 are non-hostile. The dataset provides two related classification tasks:</p>
    <div class="hp-pair">
      <div class="hp-panel">
        <h3>Coarse-grained classification</h3>
        <p>A binary classification task that determines whether a post contains any form of hostility.</p>
        <div class="hp-tags"><span>Hostile</span><span>Non-hostile</span></div>
      </div>
      <div class="hp-panel">
        <h3>Fine-grained classification</h3>
        <p>A multi-label classification task that identifies the type or types of hostility present in a post. A single post can have multiple labels.</p>
        <div class="hp-tags"><span>Hate speech</span><span>Offensive content</span><span>Fake news</span><span>Defamation</span></div>
      </div>
    </div>
    <div class="hp-pair">
      <div class="hp-panel">
        <h3>Dataset composition</h3>
        <div class="hp-composition" role="img" aria-label="3,834 hostile posts (46.8 percent) and 4,358 non-hostile posts (53.2 percent)">
          <div class="hp-hostile" style="width:46.8%"></div><div class="hp-nonhostile" style="width:53.2%"></div>
        </div>
        <div class="hp-legend">
          <span><i class="hp-hostile"></i> Hostile · 3,834</span>
          <span><i class="hp-nonhostile"></i> Non-hostile · 4,358</span>
        </div>
        <div class="hp-table">
          <table>
            <thead><tr><th>Split</th><th>Hostile</th><th>Non-hostile</th><th>Total</th></tr></thead>
            <tbody>
              <tr><td>Training</td><td>2,678</td><td>3,050</td><td>5,728</td></tr>
              <tr><td>Validation</td><td>376</td><td>435</td><td>811</td></tr>
              <tr><td>Test</td><td>780</td><td>873</td><td>1,653</td></tr>
            </tbody>
          </table>
        </div>
      </div>
      <div class="hp-panel">
        <h3>Fine-grained label distribution</h3>
        <div class="hp-bars" aria-label="Dataset label counts">
          <div><div class="hp-bar-label"><span>Fake news</span><strong>1,638</strong></div><div class="hp-track"><div class="hp-fill" style="width:100%"></div></div></div>
          <div><div class="hp-bar-label"><span>Hate speech</span><strong>1,132</strong></div><div class="hp-track"><div class="hp-fill" style="width:69.1%"></div></div></div>
          <div><div class="hp-bar-label"><span>Offensive content</span><strong>1,071</strong></div><div class="hp-track"><div class="hp-fill" style="width:65.4%"></div></div></div>
          <div><div class="hp-bar-label"><span>Defamation</span><strong>810</strong></div><div class="hp-track"><div class="hp-fill" style="width:49.5%"></div></div></div>
        </div>
        <div class="hp-scale"><span>0</span><span>1,638 labels</span></div>
        <p style="font-size:.82rem;margin:.8rem 0 0;text-align:left">The label counts overlap because some posts belong to more than one category.</p>
      </div>
    </div>
  </section>

  <section>
    <h2>Text Preprocessing</h2>
    <p>Before training the models, we experimented with different ways of preparing the text. Unlike formal written Hindi, social media posts contain URLs, inconsistent spacing, emojis and other characters that can affect how a model interprets a sentence.</p>
    <ul>
      <li><strong>Text normalisation:</strong> remove URLs and clean unnecessary spacing and separators while retaining words relevant to the context.</li>
      <li><strong>Emoji representation:</strong> explore replacing emojis with their textual meanings so emotional and sarcastic cues are not lost during preprocessing.</li>
      <li><strong>Label preparation:</strong> use a binary target for coarse-grained classification and independent labels for the four fine-grained categories.</li>
    </ul>
  </section>

  <section>
    <h2>High-Level Model Architecture</h2>
    <p>We explored hybrid architectures using Indian-language Transformer models, including MuRIL and IndicBERT v2, together with convolutional neural networks. The idea was to combine two types of information: the meaning of a word within its sentence and shorter patterns or phrases that may indicate hostility.</p>
    <figure class="hp-diagram" aria-label="Conceptual architecture: Hindi social media post, text preprocessing, language model for contextual representation, hybrid feature extraction, then separate task-specific prediction variants for binary and multi-label classification.">
      <div class="hp-flow">
        <div class="hp-node"><strong>Hindi social media post</strong><small>Raw text</small></div>
        <div class="hp-node"><strong>Text preprocessing</strong><small>Cleaning &amp; tokenisation</small></div>
        <div class="hp-node hp-key"><strong>Language model</strong><small>Contextual representations</small></div>
        <div class="hp-node hp-key"><strong>Hybrid feature extraction</strong><small>Local CNN features &amp; context</small></div>
      </div>
      <div class="hp-output-title">Task-specific classification variants</div>
      <div class="hp-outputs">
        <div class="hp-output"><strong>Coarse-grained model</strong><small>Hostile / Non-hostile</small></div>
        <div class="hp-output"><strong>Fine-grained model</strong><small>Hate speech · Offensive content<br>Fake news · Defamation</small></div>
      </div>
      <figcaption>Conceptual overview of the hybrid Transformer–CNN approach. The two tasks use separate prediction variants; this is not a layer-by-layer architecture diagram.</figcaption>
    </figure>
    <p>The Transformer helps account for the surrounding words, while the convolutional component captures local patterns within the text. Combining these representations gives the classifier a way to consider both explicit hostile phrases and more context-dependent expressions.</p>
  </section>

  <section>
    <h2>Research Progression</h2>
    <p>We started with a MuRIL-based CNN model and used it as our baseline. Over the course of the project, we investigated whether changes to text preprocessing and the way we extracted contextual and local features could improve the results.</p>
    <p>We later experimented with IndicBERT v2-based hybrid models. The improvements were particularly noticeable in the fine-grained task, where distinguishing different types of hostility was more difficult. We also explored regularisation to reduce overfitting. Rather than relying only on accuracy, we evaluated the models using macro F1, which gives equal importance to each class.</p>
  </section>

  <section>
    <h2>Results &amp; Analysis</h2>
    <p>The best-performing models reached a macro F1 of <strong>0.94</strong> for coarse-grained classification and <strong>0.72</strong> for fine-grained classification. The following comparison shows the reported baseline and best overall score for each task, rounded to two decimal places.</p>
    <div class="hp-pair">
      <div class="hp-panel">
        <h3>Coarse-grained classification</h3>
        <div class="hp-bars">
          <div><div class="hp-bar-label"><span>Baseline</span><strong>0.91</strong></div><div class="hp-track"><div class="hp-fill hp-baseline" style="width:91%"></div></div></div>
          <div><div class="hp-bar-label"><span>Best model</span><strong>0.94</strong></div><div class="hp-track"><div class="hp-fill" style="width:94%"></div></div></div>
        </div>
        <div class="hp-scale"><span>0</span><span>Macro F1</span><span>1.00</span></div>
      </div>
      <div class="hp-panel">
        <h3>Fine-grained classification</h3>
        <div class="hp-bars">
          <div><div class="hp-bar-label"><span>Baseline</span><strong>0.47</strong></div><div class="hp-track"><div class="hp-fill hp-baseline" style="width:47%"></div></div></div>
          <div><div class="hp-bar-label"><span>Best model</span><strong>0.72</strong></div><div class="hp-track"><div class="hp-fill" style="width:72%"></div></div></div>
        </div>
        <div class="hp-scale"><span>0</span><span>Macro F1</span><span>1.00</span></div>
      </div>
    </div>
    <p>The gap between the two tasks shows that identifying whether a post is hostile is easier than identifying the specific type of hostility. Fine-grained labels can overlap, and categories such as defamation may depend on the wider meaning of a sentence rather than explicit abusive words.</p>
  </section>

  <section>
    <h2>Challenges &amp; Key Takeaways</h2>
    <ul>
      <li><strong>Code-mixed language:</strong> the same meaning can be expressed in Hindi, English, or a mixture of both, with different writing styles.</li>
      <li><strong>Uneven label distribution:</strong> some types of hostility occur less often, making it important to evaluate the classes equally.</li>
      <li><strong>Overlapping categories:</strong> a post may contain multiple forms of hostility, making multi-label classification more challenging than binary detection.</li>
      <li><strong>Context:</strong> sarcasm and indirect expressions are harder to recognise than explicit hostile words.</li>
    </ul>
    <p>The project gave me practical experience with language models, text preprocessing and evaluating deep learning models on a real-world classification problem. It also taught me that the quality of the input data and the way a model is evaluated are just as important as the choice of architecture.</p>
  </section>

  <section>
    <h2>Manuscript Status &amp; Resources</h2>
    <div class="hp-note">
      <p><strong>Hindi Hostile Content Detection Using Hybrid Transformer CNN Models</strong><br>Submitted to the <a href="https://www.iccece.com/">International Conference on Computer, Electrical and Communication Engineering (ICCECE 2027)</a>. Currently under review.</p>
    </div>
    <p>This page presents an overview of the research and selected aggregate results. The full manuscript, source code, detailed architecture and training hyperparameters are not shared here while the paper is under review.</p>
    <ul class="hp-refs">
      <li><a href="https://arxiv.org/abs/2011.03588">Hostility Detection Dataset in Hindi</a> — benchmark dataset paper.</li>
      <li><a href="https://arxiv.org/abs/2103.10730">MuRIL: Multilingual Representations for Indian Languages</a> — language model background.</li>
    </ul>
  </section>
</div>
