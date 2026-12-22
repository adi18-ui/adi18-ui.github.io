---
layout: page
title: experience
permalink: /experience/
nav: true
nav_order: 2
---

<style>
.experience-page {
  --exp-accent: var(--global-theme-color);
  --exp-border: var(--global-divider-color);
  --exp-muted: var(--global-text-color);
  --exp-muted: color-mix(in srgb, var(--global-text-color) 72%, var(--global-bg-color));
  color: var(--global-text-color);
}
.experience-page .exp-section + .exp-section { margin-top: 2.25rem; }
.experience-page .exp-heading {
  margin: 0 0 1.15rem;
  padding: .12rem 0 .12rem .72rem;
  border-left: 3px solid var(--exp-accent);
  font-size: 1.45rem;
  font-weight: 600;
  line-height: 1.4;
}
.experience-page .exp-card {
  margin-bottom: .9rem;
  padding: 1.15rem 1.25rem;
  border: 1px solid var(--exp-border);
  border-radius: 9px;
  background: var(--global-card-bg-color);
}
.experience-page .exp-card:last-child { margin-bottom: 0; }
.experience-page .exp-card-header {
  display: flex;
  align-items: flex-start;
  justify-content: space-between;
  flex-wrap: wrap;
  gap: .45rem 1.2rem;
  margin-bottom: .42rem;
}
.experience-page .exp-card-header > :first-child { flex: 1 1 16rem; }
.experience-page .exp-organization {
  color: var(--exp-accent);
  font-size: 1.12rem;
  font-weight: 600;
  line-height: 1.4;
}
.experience-page .exp-role {
  margin: 0 0 .38rem;
  font-size: 1.12rem;
  font-weight: 600;
  line-height: 1.4;
}
.experience-page .exp-role-accent { color: var(--exp-accent); margin: 0; }
.experience-page .exp-meta { display: flex; align-items: center; flex-wrap: wrap; gap: .5rem; }
.experience-page .exp-date { color: var(--exp-muted); font-size: .86rem; line-height: 1.5; }
.experience-page .exp-status {
  border: 1px solid var(--exp-accent);
  border-radius: 999px;
  padding: .12rem .55rem;
  font-size: .74rem;
  font-weight: 500;
  color: var(--exp-accent);
}
.experience-page .exp-supervisor { margin: .35rem 0 .6rem; color: var(--exp-muted); font-size: .91rem; line-height: 1.55; }
.experience-page .exp-description { margin: .25rem 0 0; font-size: .98rem; line-height: 1.65; }
.experience-page .exp-compact { padding: .2rem 1.25rem; }
.experience-page .exp-row {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  flex-wrap: wrap;
  gap: .4rem 1rem;
  padding: .9rem 0;
}
.experience-page .exp-row + .exp-row { border-top: 1px solid var(--exp-border); }
.experience-page .exp-row-title { font-size: 1rem; font-weight: 600; margin: 0; line-height: 1.4; }
.experience-page .exp-row-detail { font-size: .92rem; color: var(--exp-muted); margin: .25rem 0 0; line-height: 1.5; }
.experience-page .exp-row-note { font-size: .9rem; color: var(--exp-muted); }
@media (max-width: 575px) {
  .experience-page .exp-card { padding: 1rem; }
  .experience-page .exp-card-header > :first-child { flex-basis: 100%; }
  .experience-page .exp-meta { gap: .4rem; }
  .experience-page .exp-compact { padding: .1rem 1rem; }
  .experience-page .exp-row { gap: .35rem; }
}
</style>

<div class="experience-page">
  <section class="exp-section" aria-labelledby="research-experience">
    <h2 class="exp-heading" id="research-experience">Research Experience</h2>
    <div class="exp-card">
      <div class="exp-card-header">
        <h3 class="exp-role exp-role-accent">EEG Functional Connectivity Model Benchmarking</h3>
        <div class="exp-meta"><span class="exp-status">Ongoing</span> <span class="exp-date">September 2026 – Present</span></div>
      </div>
      
      <p class="exp-supervisor">Supervisors: Prof. Amir Jahanian and Khaled Bagh</p>
      <p class="exp-description">Developing a unified EEG analysis pipeline based on MVARICA to compare functional connectivity estimation methods across synthetic and real EEG datasets.</p>
    </div>
    <div class="exp-card">
      <div class="exp-card-header">
        <div class="exp-organization">IIIT Sri City</div>
        <div class="exp-meta"><span class="exp-date">May 2026 – July 2026</span></div>
      </div>
      <h3 class="exp-role">Brain–Computer Interface Research Intern</h3>
      <p class="exp-supervisor">Supervisors: Prof. Himangshu Sarma and Annushree Bablani</p>
      <p class="exp-description">Worked on an EOG-based blink detection system as part of EEG-based intent detection research.</p>
    </div>
    <div class="exp-card">
      <div class="exp-card-header">
        <h3 class="exp-role exp-role-accent">Detection of Hostile Content in Hindi</h3>
        <div class="exp-meta"><span class="exp-date">August 2025 – May 2026</span></div>
      </div>
      
      <p class="exp-supervisor">Supervisor: Prof. Angana Chakraborty</p>
      <p class="exp-description">Developed and investigated deep learning models for detecting and classifying hostile content in Hindi, combining contextual language representations with neural classification architectures.</p>
    </div>
    <div class="exp-card">
      <div class="exp-card-header">
        <div class="exp-organization">IIT Madras</div>
        <div class="exp-meta"><span class="exp-date">June 2025 – September 2025</span></div>
      </div>
      <h3 class="exp-role">Research Intern — IASc-INSA-NASI Summer Research Fellowship</h3>
      <p class="exp-supervisor">Supervisor: Dr. Sheetal Kalyani</p>
      <p class="exp-description">Developed neural decoding pipelines for speech detection and phoneme classification from MEG recordings for the NeurIPS 2025 PNPL LibriBrain Competition.</p>
    </div>
  </section>
  <section class="exp-section" aria-labelledby="industry-experience">
    <h2 class="exp-heading" id="industry-experience">Industry Experience</h2>
    <div class="exp-card">
      <div class="exp-card-header">
        <div class="exp-organization">Ardent Computech Pvt. Ltd.</div>
        <div class="exp-meta"><span class="exp-date">January 2026 – February 2026</span></div>
      </div>
      <h3 class="exp-role">Machine Learning &amp; Cloud Computing Intern</h3>
      
      <p class="exp-description">Developed a machine learning-based diabetes detection system using Django and deployed it on AWS.</p>
    </div>
  </section>
  <section class="exp-section" aria-labelledby="education">
    <h2 class="exp-heading" id="education">Education</h2>
    <div class="exp-card exp-compact">
      <div class="exp-row">
        <div><h3 class="exp-row-title">B.Tech in Computer Science</h3><p class="exp-row-detail">Haldia Institute of Technology, Haldia</p></div>
        <span class="exp-row-note">2026 · CGPA: 8.99</span>
      </div>
      <div class="exp-row">
        <div><h3 class="exp-row-title">CBSE Class XII</h3><p class="exp-row-detail">Atomic Energy Central School, Jaduguda</p></div>
        <span class="exp-row-note">2022 · 87.8%</span>
      </div>
      <div class="exp-row">
        <div><h3 class="exp-row-title">CBSE Class X</h3><p class="exp-row-detail">Atomic Energy Central School, Jaduguda</p></div>
        <span class="exp-row-note">2020 · 90%</span>
      </div>
    </div>
  </section>
  <section class="exp-section" aria-labelledby="competitions-achievements">
    <h2 class="exp-heading" id="competitions-achievements">Competitions &amp; Achievements</h2>
    <div class="exp-card exp-compact">
      <div class="exp-row">
        <div><h3 class="exp-row-title">NeurIPS 2025 PNPL LibriBrain Competition</h3><p class="exp-row-detail">10th place internationally (team)</p></div>
        <span class="exp-row-note">2025</span>
      </div>
      <div class="exp-row">
        <div><h3 class="exp-row-title">IASc-INSA-NASI Summer Research Fellowship</h3></div>
        <span class="exp-row-note">2025</span>
      </div>
    </div>
  </section>
  <section class="exp-section" aria-labelledby="leadership-activities">
    <h2 class="exp-heading" id="leadership-activities">Leadership &amp; Activities</h2>
    <div class="exp-card exp-compact">
      <div class="exp-row">
        <div><h3 class="exp-row-title">Secretary, Association for Computing Machinery (ACM)</h3><p class="exp-row-detail">Haldia Institute of Technology</p></div>
        <span class="exp-row-note">March 2024 – May 2026</span>
      </div>
      <div class="exp-row">
        <div><h3 class="exp-row-title">Member, Computing Society of India (CSI)</h3><p class="exp-row-detail">Haldia Institute of Technology</p></div>
        <span class="exp-row-note">August 2023 – September 2024</span>
      </div>
    </div>
  </section>
</div>
