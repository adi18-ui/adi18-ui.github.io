---
layout: page
title: EEG Signal Explorer
description: Interactive EEG visualization and analysis with Streamlit and MNE-Python.
img: assets/img/eeg_signal_explorer.png
importance: 5
category: Engineering
related_publications: false
---

<style>
.eegx { --eegx-accent:var(--global-theme-color); --eegx-border:var(--global-divider-color); color:var(--global-text-color); }
.eegx section { margin:2.8rem 0; }
.eegx section:first-of-type { margin-top:0; }
.eegx h2 { border-left:3px solid var(--eegx-accent); padding-left:.8rem; font-size:1.55rem; font-weight:600; line-height:1.35; margin:0 0 1.15rem; }
.eegx h3 { font-size:1.06rem; font-weight:600; line-height:1.4; margin:0 0 .7rem; }
.eegx p { line-height:1.7; text-align:justify; margin:0 0 1rem; }
.eegx .eegx-actions { display:flex; flex-wrap:wrap; align-items:center; gap:.75rem; margin:1.25rem 0 1.5rem; }
.eegx .eegx-actions a { display:inline-flex; gap:.5rem; align-items:center; border:1px solid var(--eegx-border); border-radius:6px; padding:.58rem 1rem; color:var(--global-text-color); font-weight:500; font-size:.94rem; text-decoration:none; }
.eegx .eegx-actions a:first-child { border-color:var(--eegx-accent); color:var(--eegx-accent); font-weight:600; }
.eegx .eegx-actions a:hover,.eegx .eegx-actions a:focus-visible { border-color:var(--eegx-accent); background:var(--global-card-bg-color); color:var(--eegx-accent); text-decoration:none; }
.eegx .eegx-note { font-size:.84rem; opacity:.8; margin:.25rem 0 1.15rem; text-align:left; }
.eegx .eegx-grid { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:1.65rem 1.25rem; }
.eegx figure.eegx-figure { display:flex; flex-direction:column; margin:0; padding:0; min-width:0; }
.eegx figure.eegx-wide { margin:1.35rem 0 1.95rem; }
.eegx .eegx-plot { display:block; border:1px solid var(--eegx-border); border-radius:7px; overflow:hidden; background:#171615; }
.eegx .eegx-plot:hover,.eegx .eegx-plot:focus-visible { border-color:var(--eegx-accent); outline:1px solid var(--eegx-accent); outline-offset:2px; }
.eegx .eegx-plot img { display:block; width:100%; max-width:100%; height:auto; aspect-ratio:970 / 450; object-fit:contain; }
.eegx figcaption { text-align:left; font-size:.88rem; line-height:1.55; margin:.65rem 0 0; color:var(--global-text-color); opacity:.85; }
.eegx .eegx-features { display:grid; grid-template-columns:repeat(2,minmax(0,1fr)); gap:1rem 1.25rem; margin:1.15rem 0; }
.eegx .eegx-feature { border-top:1px solid var(--eegx-border); padding:.95rem 0 .1rem; }
.eegx .eegx-feature h3 { margin:0 0 .35rem; }
.eegx .eegx-feature p { margin:0; font-size:.92rem; text-align:left; }
.eegx .eegx-flow { display:grid; grid-template-columns:repeat(4,minmax(0,1fr)); gap:1.25rem; margin:1.3rem 0 1.5rem; }
.eegx .eegx-node { display:flex; flex-direction:column; align-items:center; justify-content:center; text-align:center; padding:1rem .6rem; border:1px solid var(--eegx-border); border-radius:7px; background:var(--global-card-bg-color); position:relative; min-width:0; }
.eegx .eegx-node strong { font-size:.92rem; line-height:1.4; color:var(--eegx-accent); }
.eegx .eegx-node small { display:block; font-size:.78rem; line-height:1.45; margin-top:.35rem; }
.eegx .eegx-node:not(:last-child)::after { content:"→"; position:absolute; left:100%; width:1.25rem; top:50%; transform:translateY(-50%); color:var(--eegx-accent); text-align:center; font-size:1rem; }
.eegx .eegx-stack { display:flex; flex-wrap:wrap; gap:.5rem; margin:1.1rem 0 1.4rem; }
.eegx .eegx-stack span { border:1px solid var(--eegx-border); border-radius:999px; padding:.3rem .85rem; font-size:.85rem; background:var(--global-card-bg-color); }
@media(max-width:767px) {
  .eegx section { margin:2rem 0; }
  .eegx .eegx-grid,.eegx .eegx-features,.eegx .eegx-flow { grid-template-columns:minmax(0,1fr); }
  .eegx .eegx-flow { gap:1.35rem; }
  .eegx .eegx-node:not(:last-child)::after { content:"↓"; left:50%; top:100%; width:1.25rem; height:1.35rem; transform:translateX(-50%); }
  .eegx p { text-align:left; }
}
</style>

<div class="eegx">
  <section>
    <h2>Overview</h2>
    <p>EEG Signal Explorer is an interactive web application I built for loading, visualising and analysing EEG recordings directly in a browser. It brings the tools needed for an initial exploration of neural data into one interface, without having to write a separate script for each step.</p>
    <p>The application allows users to inspect recording information, browse individual EEG channels, explore the frequency content of signals and export their findings. It supports standard EEG file formats, including EDF, FIF and BrainVision.</p>
    <div class="eegx-actions">
      <a href="https://eeg-signal-explorer.streamlit.app/" target="_blank" rel="noopener"><i class="fa-solid fa-arrow-up-right-from-square" aria-hidden="true"></i> Live Application</a>
      <a href="https://github.com/adi18-ui/EEG-Signal-Explorer" target="_blank" rel="noopener"><i class="fa-brands fa-github" aria-hidden="true"></i> Source Code</a>
    </div>
  </section>

  <section>
    <h2>Application Preview</h2>
    <p>The signal viewer lets users explore EEG activity in the time domain, select channels and adjust the visible time window, scaling and filters.</p>
    <figure class="eegx-figure eegx-wide">
      <h3>Interactive Signal Viewer</h3>
      <a class="eegx-plot" href="{{ '/assets/img/eeg-explorer-fc5-signal.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="Open Interactive Signal Viewer plot at full size"><img src="{{ '/assets/img/eeg-explorer-fc5-signal.webp' | relative_url }}" alt="Time-domain EEG signal trace from channel FC5" width="970" height="450"></a>
      <figcaption>An example time-domain EEG trace from channel FC5. The plot is from the actual application.</figcaption>
    </figure>
    <h2>Frequency Analysis</h2>
    <p>Beyond the raw waveform, the application provides several ways to explore the frequency content of an EEG recording. These views make it easier to examine changes in power over time and compare activity across frequency bands.</p>
    <p class="eegx-note">Screenshots from the application; select a plot to view it at full size.</p>
    <div class="eegx-grid">
    <figure class="eegx-figure">
      <h3>Power Spectral Density (PSD)</h3>
      <a class="eegx-plot" href="{{ '/assets/img/eeg-explorer-psd-c2.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="Open Power Spectral Density (PSD) plot at full size"><img src="{{ '/assets/img/eeg-explorer-psd-c2.webp' | relative_url }}" alt="Power spectral density curve for channel C2" width="970" height="450" loading="lazy"></a>
      <figcaption>Example from channel C2, showing how signal power is distributed across frequencies.</figcaption>
    </figure>
    <figure class="eegx-figure">
      <h3>Time-Frequency Analysis</h3>
      <a class="eegx-plot" href="{{ '/assets/img/eeg-explorer-spectrogram-fc4.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="Open Time-Frequency Analysis plot at full size"><img src="{{ '/assets/img/eeg-explorer-spectrogram-fc4.webp' | relative_url }}" alt="Spectrogram of channel FC4" width="970" height="450" loading="lazy"></a>
      <figcaption>A spectrogram of channel FC4 showing how power changes over time and frequency.</figcaption>
    </figure>
    <figure class="eegx-figure">
      <h3>Relative Band Power</h3>
      <a class="eegx-plot" href="{{ '/assets/img/eeg-explorer-relative-band-power-c2.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="Open Relative Band Power plot at full size"><img src="{{ '/assets/img/eeg-explorer-relative-band-power-c2.webp' | relative_url }}" alt="Relative frequency-band power chart for channel C2" width="970" height="450" loading="lazy"></a>
      <figcaption>The proportion of total power in the delta, theta, alpha, beta and gamma bands for C2.</figcaption>
    </figure>
    <figure class="eegx-figure">
      <h3>Band Activity Over Time</h3>
      <a class="eegx-plot" href="{{ '/assets/img/eeg-explorer-band-activity-over-time-fc4.webp' | relative_url }}" target="_blank" rel="noopener" aria-label="Open Band Activity Over Time plot at full size"><img src="{{ '/assets/img/eeg-explorer-band-activity-over-time-fc4.webp' | relative_url }}" alt="Frequency-band power over time for channel FC4" width="970" height="450" loading="lazy"></a>
      <figcaption>Tracking the power of the five frequency bands throughout the FC4 recording.</figcaption>
    </figure>
    </div>
  </section>

  <section>
    <h2>Additional Features</h2>
    <div class="eegx-features">
      <div class="eegx-feature"><h3>Recording Overview</h3><p>Inspect sampling frequency, recording duration, channel information and bad-channel labels before analysing the data.</p></div>
      <div class="eegx-feature"><h3>Signal Preprocessing</h3><p>Apply high-pass, low-pass and notch filters, adjust signal scaling and mark channels that should be excluded from analysis.</p></div>
      <div class="eegx-feature"><h3>Scalp Topography</h3><p>Explore the spatial distribution of frequency-band power across the scalp using interactive topographical maps.</p></div>
      <div class="eegx-feature"><h3>Report Generation</h3><p>Compile visualisations and recording information into a downloadable report.</p></div>
    </div>
  </section>

  <section>
    <h2>Application Architecture</h2>
    <p>The application is organised into separate modules, with MNE-Python handling the EEG data and signal analysis, while Streamlit provides the interactive browser interface.</p>
    <div class="eegx-flow" aria-label="Application workflow: load EEG data, inspect and prepare signals, explore analysis views, and export a report.">
      <div class="eegx-node"><strong>Load EEG Data</strong><small>EDF · FIF · BrainVision</small></div>
      <div class="eegx-node"><strong>Inspect &amp; Prepare</strong><small>Metadata · Filters · Channels</small></div>
      <div class="eegx-node"><strong>Explore &amp; Analyse</strong><small>Signals · PSD · Band power · Topomaps</small></div>
      <div class="eegx-node"><strong>Export Results</strong><small>Downloadable report</small></div>
    </div>
    <div class="eegx-stack" aria-label="Technology stack"><span>Python</span><span>Streamlit</span><span>MNE-Python</span></div>
    <p>The code is divided into modules for data loading, recording overview, signal visualisation, frequency analysis, topographical maps and reporting. This makes it easier to update one part of the application without changing the entire system.</p>
  </section>

  <section>
    <h2>Motivation</h2>
    <p>Having worked with neural recordings in my research projects, I wanted to bring the common steps involved in EEG exploration into a single application. The aim was to make it easier to inspect the data and experiment with signal-processing methods before moving on to more detailed analysis or model development.</p>
  </section>
</div>
