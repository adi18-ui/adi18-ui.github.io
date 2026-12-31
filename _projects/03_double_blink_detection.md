---
layout: page
title: EEG-based Double-Blink Detection
description: Real-time ocular-signal detection for blink-confirmed object selection.
img: assets/img/eeg_double_blink_detection.png
importance: 3
category: Research
related_publications: false
---

<style>
.blink-project { --bp-accent:var(--global-theme-color); --bp-border:var(--global-divider-color); color:var(--global-text-color); }
.blink-project .bp-meta { display:flex; flex-wrap:wrap; gap:.45rem 1.1rem; font-size:.89rem; color:var(--bp-accent); margin:0 0 1.6rem; }
.blink-project section { margin:2.4rem 0; }
.blink-project section:first-of-type { margin-top:0; }
.blink-project h2 { font-size:1.5rem; font-weight:600; line-height:1.35; border-left:3px solid var(--bp-accent); padding-left:.75rem; margin:0 0 1rem; }
.blink-project h3 { font-size:1.08rem; font-weight:600; margin:1.35rem 0 .65rem; }
.blink-project p, .blink-project li { line-height:1.7; }
.blink-project p { text-align:justify; }
.blink-project figure { margin:1.2rem 0; min-width:0; }
.blink-project figure img { display:block; width:100%; height:auto; border:1px solid var(--bp-border); border-radius:8px; }
.blink-project figcaption { text-align:center; font-size:.82rem; opacity:.85; margin:.6rem 0 0; line-height:1.5; }
.blink-project .bp-grid { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:.75rem; margin:1.2rem 0; }
.blink-project .bp-stat { padding:.85rem; border:1px solid var(--bp-border); border-radius:8px; background:var(--global-card-bg-color); }
.blink-project .bp-stat strong { display:block; color:var(--bp-accent); font-size:1.5rem; line-height:1.3; }
.blink-project .bp-stat span { font-size:.85rem; }
.blink-project .bp-setup { display:grid; grid-template-columns:minmax(0,1.65fr) minmax(0,1fr); align-items:center; gap:1.5rem; }
.blink-project .bp-setup figure { margin:0; }
.blink-project .bp-setup img { max-height:350px; object-fit:contain; object-position:center; border:0; }
.blink-project .bp-flow { display:flex; align-items:stretch; gap:.45rem; margin:1rem 0 1.3rem; }
.blink-project .bp-stage { flex:1 1 0; min-width:0; padding:.8rem .55rem; border:1px solid var(--bp-border); background:var(--global-card-bg-color); border-radius:7px; text-align:center; }
.blink-project .bp-stage strong { display:block; color:var(--bp-accent); font-size:.9rem; }
.blink-project .bp-stage small { display:block; font-size:.75rem; margin-top:.35rem; line-height:1.45; }
.blink-project .bp-arrow { align-self:center; color:var(--bp-accent); }
.blink-project .bp-table { overflow-x:auto; margin:1.1rem 0; }
.blink-project table { border-collapse:collapse; width:100%; font-size:.9rem; min-width:440px; }
.blink-project th, .blink-project td { padding:.7rem .7rem; text-align:left; border-bottom:1px solid var(--bp-border); vertical-align:top; }
.blink-project th { font-weight:600; color:var(--bp-accent); }
.blink-project .bp-note { border-left:3px solid var(--bp-accent); background:var(--global-card-bg-color); border-radius:0 6px 6px 0; padding:.75rem .9rem; margin:1rem 0; }
.blink-project .bp-note p { margin:0; text-align:left; }
.blink-project .bp-results { display:grid; grid-template-columns:1fr; gap:.85rem; padding:1rem; border:1px solid var(--bp-border); border-radius:8px; background:var(--global-card-bg-color); margin:1.1rem 0; }
.blink-project .bp-result-label { display:flex; gap:.5rem; justify-content:space-between; font-size:.9rem; margin-bottom:.4rem; }
.blink-project .bp-track { height:12px; background:var(--bp-border); border-radius:4px; overflow:hidden; }
.blink-project .bp-bar { height:100%; background:var(--bp-accent); border-radius:4px; }
.blink-project .bp-demo { max-width:900px; margin-left:auto; margin-right:auto; }
@media(max-width:767px) { .blink-project .bp-flow { flex-wrap:wrap; } .blink-project .bp-stage { flex:1 1 28%; } .blink-project .bp-arrow { display:none; } .blink-project .bp-setup { grid-template-columns:1fr; } .blink-project .bp-setup figure { max-width:320px; margin:0 auto; } .blink-project .bp-grid { grid-template-columns:repeat(2,minmax(0,1fr)); } }
@media(max-width:460px) { .blink-project .bp-stage { flex:1 1 40%; } .blink-project p { text-align:left; } }
</style>

<div class="blink-project" markdown="0">
  <div class="bp-meta">
    <span>IIIT Sri City · Human-Computer Interface Lab</span>
    <span>May – July 2026</span>
    <span>Supervisor: Dr. Annushree Bablani</span>
  </div>

  <section>
    <h2>Overview</h2>
    <p>This project was part of my second research internship at IIIT Sri City. Initially, we planned to work on EEG-based intent detection, but the Emotiv headset we were going to use turned out to be faulty. We decided to build our own signal acquisition setup and work on a different problem: detecting deliberate double blinks in real time and distinguishing them from normal single blinks.</p>
    <p>The idea was to use a double blink as a confirmation gesture for selecting an object on a screen. Although we used EEG electrode positions, the signals used for blink detection were mainly electrooculographic (EOG) signals, which are generated by eye movements and blinks. Our goal was to build a working prototype, from collecting the signals to using them to control an interface.</p>
    <figure class="bp-demo">
      <img src="{{ '/assets/img/eeg_double_blink_detection.png' | relative_url }}" alt="Browser-based double-blink object selection prototype" loading="lazy">
      <figcaption>The browser-based interface developed to test real-time double-blink selection.</figcaption>
    </figure>
  </section>

  <section>
    <h2>Data Collection &amp; Hardware Setup</h2>
    <p>Unlike my previous project, where we had a readily available dataset, this time we collected the data ourselves. We used an ESP32-based setup to record two channels of EOG at 256 Hz and send the samples to a computer through a USB serial connection.</p>
    <div class="bp-grid">
      <div class="bp-stat"><strong>ESP32</strong><span>Microcontroller</span></div>
      <div class="bp-stat"><strong>256 Hz</strong><span>Sampling rate</span></div>
      <div class="bp-stat"><strong>2</strong><span>Recording channels</span></div>
      <div class="bp-stat"><strong>247</strong><span>Signal windows for ML</span></div>
    </div>
    <div class="bp-setup">
      <div>
        <h3>Electrode placement</h3>
        <p>We placed the two recording electrodes at Fp1 and Fp2 on the forehead, with a reference electrode behind the ear and a ground electrode on the forehead. These frontal positions pick up strong changes in the signal when a person blinks.</p>
        <p>For our deep learning experiments, we recorded sessions containing single blinks, deliberate double blinks and periods of rest. We prepared three-second windows of these signals and labelled them as double blink or non-double blink. The dataset used for the model contained 247 windows from several sessions.</p>
      </div>
      <figure>
        <img src="{{ '/assets/img/journey_iiit_eog.png' | relative_url }}" alt="Collecting EOG recordings with forehead electrodes at IIIT Sri City" loading="lazy">
        <figcaption>Collecting data using our setup. The background was slightly extended for framing.</figcaption>
      </figure>
    </div>
  </section>

  <section>
    <h2>System Architecture</h2>
    <p>We divided the system into a Python backend that acquires and processes the signals, and a browser interface that receives the selection command. Keeping signal collection separate from processing helped prevent delays in the live system.</p>
    <div class="bp-flow" role="img" aria-label="System pipeline: frontal electrodes and ESP32, serial reader and queue, signal filtering, blink detection, selection event, browser interface.">
      <div class="bp-stage"><strong>Signal acquisition</strong><small>Frontal electrodes + ESP32</small></div>
      <span class="bp-arrow" aria-hidden="true">→</span>
      <div class="bp-stage"><strong>Data stream</strong><small>USB serial reader + queue</small></div>
      <span class="bp-arrow" aria-hidden="true">→</span>
      <div class="bp-stage"><strong>Preprocessing</strong><small>Real-time filters</small></div>
      <span class="bp-arrow" aria-hidden="true">→</span>
      <div class="bp-stage"><strong>Blink detector</strong><small>Rule-based or CNN–Transformer</small></div>
      <span class="bp-arrow" aria-hidden="true">→</span>
      <div class="bp-stage"><strong>Selection</strong><small>SELECT event → browser</small></div>
    </div>
    <p>The reader collects incoming samples, while a separate worker filters the signal and runs the detector. When a double blink is detected, a SELECT event is sent to the browser through a Server-Sent Events connection. The interface then selects the highlighted object.</p>
  </section>

  <section>
    <h2>Signal Preprocessing</h2>
    <p>Before detecting blinks, we needed to remove some of the noise from the raw recordings. We used the same filtering steps for our recorded data and live signals so that the detector would work with signals processed in the same way.</p>
    <div class="bp-table">
      <table>
        <thead><tr><th>Filter</th><th>Frequency</th><th>Purpose</th></tr></thead>
        <tbody>
          <tr><td>High-pass filter</td><td>0.5 Hz</td><td>Reduce slow changes in the signal baseline.</td></tr>
          <tr><td>Notch filter</td><td>50 Hz</td><td>Remove power-line interference.</td></tr>
          <tr><td>Low-pass filter</td><td>45 Hz</td><td>Reduce higher-frequency noise.</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <section>
    <h2>Double-Blink Detection</h2>
    <p>We explored two approaches for detecting double blinks: a rule-based algorithm and a deep learning model. Both were connected to the same interface, allowing us to switch between them without changing the rest of the system.</p>
    <h3>Rule-based approach</h3>
    <p>Instead of training a model, this approach detects changes in the amplitude of the signal. It uses one channel (ch0) and adjusts the detection threshold based on the recent noise level.</p>
    <ol>
      <li><strong>Estimate the noise:</strong> Use the last ten seconds of the signal to estimate its baseline and normal fluctuations.</li>
      <li><strong>Detect a blink:</strong> Identify a large change in the signal relative to the noise level and record its peak amplitude.</li>
      <li><strong>Confirm a double blink:</strong> Check whether two blinks occur close together and have comparable peak amplitudes. A short waiting period after selection prevents repeated commands for the same gesture.</li>
    </ol>
    <p>One problem we faced was that filtering sometimes produced a smaller second peak after a single blink. Looking only at the time between peaks could cause the system to count it as a double blink. Comparing their amplitudes helped us reject these false detections without missing genuine fast double blinks.</p>
    <h3>Deep learning approach</h3>
    <p>We also developed a CNN–Transformer model called EOG_NET, which takes both channels as input. The CNN extracts patterns from short sections of the signal, while the Transformer learns how these patterns change over time. The model then predicts whether the input contains a double blink.</p>
    <div class="bp-flow" role="img" aria-label="EOG_NET model: two channels by 768 samples, CNN feature extraction, four Transformer layers, binary prediction, smoothing and threshold to confirm selection.">
      <div class="bp-stage"><strong>Input</strong><small>2 channels × 768 samples (3 s)</small></div>
      <span class="bp-arrow" aria-hidden="true">→</span>
      <div class="bp-stage"><strong>CNN</strong><small>Extract signal features</small></div>
      <span class="bp-arrow" aria-hidden="true">→</span>
      <div class="bp-stage"><strong>Transformer</strong><small>4 encoder layers</small></div>
      <span class="bp-arrow" aria-hidden="true">→</span>
      <div class="bp-stage"><strong>Classification</strong><small>Double blink / non-double blink</small></div>
      <span class="bp-arrow" aria-hidden="true">→</span>
      <div class="bp-stage"><strong>Confirmation</strong><small>Smoothing + threshold</small></div>
    </div>
    <p>During live testing, the model needed a full three-second window, both recording channels and the normalisation values used during training. This introduced a delay and made it more sensitive to poor electrode contact. We eventually chose the rule-based approach for the final demonstration.</p>
  </section>

  <section>
    <h2>Prototype Interface</h2>
    <p>We developed a browser-based prototype using React to test whether the detected double blinks could be used for object selection. When an object is highlighted, the user performs a deliberate double blink to confirm the selection. The interface also displays the live signal so we can check electrode contact and see when a blink or selection is detected.</p>
    <p>We experimented with webcam-based gaze tracking to highlight the objects. However, its calibration was not reliable enough for the final demo, so we used a mouse or trackpad for highlighting while the double-blink detector handled selection.</p>
  </section>

  <section>
    <h2>Results &amp; Evaluation</h2>
    <p>We tested the two approaches by replaying the same continuous reference recording containing 50 labelled double blinks. Rather than evaluating only short, pre-cut windows, this allowed us to see how the detectors behaved on continuous signals.</p>
    <div class="bp-results" role="img" aria-label="Reference recording double-blink recall: CNN–Transformer 41 out of 50, 82 percent; rule-based 50 out of 50, 100 percent.">
      <div>
        <div class="bp-result-label"><strong>CNN–Transformer</strong><span>41 / 50 · 82%</span></div>
        <div class="bp-track"><div class="bp-bar" style="width:82%;opacity:.7"></div></div>
      </div>
      <div>
        <div class="bp-result-label"><strong>Rule-based detector</strong><span>50 / 50 · 100%</span></div>
        <div class="bp-track"><div class="bp-bar" style="width:100%"></div></div>
      </div>
    </div>
    <p>The CNN–Transformer detected 41 of the 50 intended double blinks and produced two false triggers with the selected settings. The rule-based detector caught all 50 and did not produce any false triggers during rest, although some extra triggers occurred near single-blink cues.</p>
    <p>With stable electrode contact, the final prototype could detect deliberate double blinks and select the highlighted object in real time. Most of the delay came from performing the double-blink gesture itself.</p>
    <div class="bp-note"><p><strong>Evaluation note:</strong> These results are from a single participant and one labelled reference recording. The 100% figure refers to double-blink recall in that recording, not overall accuracy or performance across different users. Further labelled live sessions are needed to measure false selections and reliability more accurately.</p></div>
  </section>

  <section>
    <h2>Challenges &amp; Limitations</h2>
    <p>Most of the challenges we faced came from working with live signals and hardware, rather than just training a model.</p>
    <div class="bp-table">
      <table>
        <thead><tr><th>Problem</th><th>How we dealt with it</th></tr></thead>
        <tbody>
          <tr><td>Poor electrode contact</td><td>Checked the live signal before each session and used a detector that could work with one reliable channel.</td></tr>
          <tr><td>Delay in reading the signal</td><td>Read incoming samples in batches and separated data collection from signal processing.</td></tr>
          <tr><td>Single blinks mistaken for double blinks</td><td>Compared the peak amplitudes in addition to the time between blinks.</td></tr>
          <tr><td>Changes in gaze direction</td><td>Kept gaze conditions consistent during the demo. Collecting data across different gaze directions remains future work.</td></tr>
        </tbody>
      </table>
    </div>
    <p>The system was mainly tuned and tested on me. Its reliability depends on electrode contact and where the user looks, so it is still a proof of concept rather than a system that has been validated across different users.</p>
  </section>

  <section>
    <h2>Future Work</h2>
    <ul>
      <li>Collect labelled recordings from more participants and across different gaze directions.</li>
      <li>Evaluate missed blinks, false selections and response time in more live sessions.</li>
      <li>Improve electrode contact and webcam gaze tracking for a fully hands-free interface.</li>
    </ul>
    <p>By the end of the internship, we had a working prototype that connected signal acquisition, blink detection and object selection. Working on this project made me realise that sometimes, understanding the data and the system itself matters more than the complexity of the model we use.</p>
  </section>

  <section>
    <h2>Resources</h2>
    <p><a href="https://github.com/adi18-ui/Double-blink-object-selection">Source code and project documentation on GitHub →</a></p>
  </section>
</div>
