---
layout: about
title: about
permalink: /
subtitle: Computational Neuroscience · Brain-Computer Interfaces · Machine Learning

profile:
  align: right
  image: profile_avatar.png
  image_circular: false

selected_papers: false
social: false

announcements:
  enabled: false
  scrollable: false
  limit: 5

latest_posts:
  enabled: false
  scrollable: false
  limit: 3
---

Hi, I'm Aditya, a Computer Science graduate interested in computational neuroscience and machine learning. I am particularly interested in understanding how information is represented in the brain and how these representations can be decoded from non-invasive neural recordings.

My research so far has focused on neural speech decoding, brain–computer interfaces, and the analysis of functional and effective connectivity.

For my final-year project, I worked on <strong class="portfolio-about-highlight">Hostile Content Detection in Hindi</strong> under the guidance of <a class="portfolio-about-highlight" href="https://hithaldia.ac.in/faculty-profile?id=17">Ms. Angana Chakraborty</a>.

<div class="portfolio-research-tag-group" role="group" aria-label="Research interests">
  <ul class="portfolio-research-tags">
    <li>Deep Learning</li>
    <li>Computational Neuroscience</li>
    <li>Speech Decoding</li>
  </ul>
  <ul class="portfolio-research-tags">
    <li>Neural Decoding</li>
    <li>Natural Language Processing</li>
  </ul>
</div>

<style>
@media (min-width: 768px) {
  .post > .post-header {
    float: left;
    width: calc(70% - 1.65rem);
  }
  .post > article > .profile.float-right {
    width: 30%;
    margin: calc(.75rem + 6%) 0 0 1.5rem;
  }
  .post > article > .profile.float-right figure {
    margin-top: 0;
  }
  .post > article > .clearfix {
    clear: left;
  }
  .post > article > .clearfix > p,
  .post > article > .clearfix > .portfolio-research-tag-group {
    max-width: calc(70% - 1.65rem);
  }
}
.post > article > .clearfix > p {
  text-align: justify;
}
.portfolio-about-highlight {
  color: var(--global-theme-color);
  font-weight: 700;
}
strong.portfolio-about-highlight {
  color: inherit;
}
.portfolio-research-tag-group {
  margin: 1.25rem 0 1.75rem;
}
.portfolio-research-tags {
  display: flex;
  flex-wrap: wrap;
  gap: .55rem;
  list-style: none;
  padding: 0;
  margin: 0;
}
.portfolio-research-tags + .portfolio-research-tags {
  margin-top: .65rem;
}
.portfolio-research-tags li {
  display: inline-block;
  margin: 0;
  padding: .3rem .8rem;
  border: 1px solid var(--global-divider-color);
  border-radius: 999px;
  background-color: var(--global-bg-color);
  background-color: color-mix(in srgb, var(--global-text-color) 5%, var(--global-bg-color));
  color: var(--global-text-color);
  font-size: .86rem;
  line-height: 1.5;
  font-weight: 400;
}
.portfolio-manuscripts {
  clear: both;
  margin: 4.275rem 0 0;
}
.portfolio-manuscripts h2 {
  font-size: 1.65rem;
  font-weight: 600;
  border-left: 3px solid var(--global-theme-color);
  padding-left: .8rem;
  margin: 0 0 1.35rem;
}
.portfolio-manuscript {
  border-top: 1px solid var(--global-divider-color);
  padding: 1.25rem 0 .25rem;
}
.portfolio-manuscript h3 {
  font-size: 1.22rem;
  line-height: 1.5;
  font-weight: 600;
  margin: 0 0 .5rem;
}
.portfolio-manuscript p {
  margin: 0 0 .45rem;
  line-height: 1.6;
}
.portfolio-manuscript-venue,
.portfolio-manuscript-status {
  color: var(--global-text-color-light);
  font-size: .95rem;
}
.portfolio-manuscript-link {
  display: inline-block;
  margin-top: .4rem;
  color: var(--global-theme-color);
  text-decoration: none;
}
.portfolio-manuscript-link:hover,
.portfolio-manuscript-link:focus-visible {
  text-decoration: underline;
}
.portfolio-contact {
  clear: both;
  margin: 2.7rem 0 1.5rem;
  padding: 1.5rem 0 .5rem;
  border-top: 1px solid var(--global-divider-color);
  text-align: center;
}
.portfolio-contact .portfolio-contact-links {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  align-items: center;
  gap: .8rem 0;
}
.portfolio-contact .portfolio-contact-links a {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: .6rem;
  padding: .15rem 1.05rem;
  color: var(--global-text-color);
  font-size: 1rem;
  line-height: 1.4;
  font-weight: 400;
  text-decoration: none;
  border-bottom: 0;
  white-space: nowrap;
  transition: color .18s ease;
}
.portfolio-contact .portfolio-contact-links a + a {
  border-left: 1px solid var(--global-divider-color);
}
.portfolio-contact .portfolio-contact-links a i {
  font-size: 1.4rem;
  line-height: 1;
}
.portfolio-contact .portfolio-contact-links a:hover,
.portfolio-contact .portfolio-contact-links a:focus-visible {
  color: var(--global-theme-color);
  text-decoration: none;
}
.portfolio-contact .portfolio-contact-links a:focus-visible {
  outline: 2px solid var(--global-theme-color);
  outline-offset: 3px;
  border-radius: 3px;
}
.portfolio-contact .portfolio-contact-note {
  margin: 1rem 0 0;
  color: var(--global-text-color);
  font-size: .98rem;
  line-height: 1.6;
}
@media (max-width: 480px) {
  .portfolio-contact .portfolio-contact-links {
    display: grid;
    grid-template-columns: repeat(2, max-content);
    justify-content: center;
    gap: .85rem 0;
  }
  .portfolio-contact .portfolio-contact-links a:nth-child(odd) {
    border-left: 0;
  }
  .portfolio-contact .portfolio-contact-links a:last-child:nth-child(odd) {
    grid-column: 1 / -1;
    justify-self: center;
  }
}
@media (prefers-reduced-motion: reduce) {
  .portfolio-contact .portfolio-contact-links a { transition: none; }
}
</style>

<section class="portfolio-manuscripts" aria-labelledby="current-research-heading">
  <h2 id="current-research-heading">Current Research</h2>
  <article class="portfolio-manuscript">
    <h3>Covert (Silent) Speech Decoding</h3>
    <p>I am currently conducting independent research on covert speech decoding using the BCI Competition 2020 Track 3 dataset. My work focuses on exploring spatial and temporal patterns in EEG signals and developing deep learning models to improve the decoding of imagined speech.</p>
  </article>
</section>

<section class="portfolio-manuscripts" aria-labelledby="manuscripts-heading">
  <h2 id="manuscripts-heading">Manuscripts Under Review</h2>
  <article class="portfolio-manuscript">
    <h3>Hindi Hostile Content Detection Using Hybrid Transformer CNN Models</h3>
    <p class="portfolio-manuscript-authors">Angana Chakraborty, <strong>Aditya Sahoo</strong></p>
    <p class="portfolio-manuscript-venue">Submitted to the International Conference on Computer, Electrical and Communication Engineering (ICCECE 2027)</p>
    <p class="portfolio-manuscript-status">Under review · November 2026</p>
    <a class="portfolio-manuscript-link" href="{{ '/projects/04_hostile_content_detection/' | relative_url }}">View research project <span aria-hidden="true">→</span></a>
  </article>
</section>

<div class="portfolio-contact">
  <div class="portfolio-contact-links" aria-label="Contact and professional profiles">
    <a href="mailto:{{ site.data.socials.email | escape }}"><i class="fa-solid fa-envelope" aria-hidden="true"></i><span>Email</span></a>
    <a href="https://github.com/{{ site.data.socials.github_username | escape }}" target="_blank" rel="external nofollow noopener"><i class="fa-brands fa-github" aria-hidden="true"></i><span>GitHub</span></a>
    <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username | escape }}" target="_blank" rel="external nofollow noopener"><i class="fa-brands fa-linkedin" aria-hidden="true"></i><span>LinkedIn</span></a>
    <a href="https://x.com/latentbrain_uc" target="_blank" rel="external nofollow noopener"><i class="fa-brands fa-twitter" aria-hidden="true"></i><span>Twitter</span></a>
    <a href="{{ site.data.socials.cv_pdf | relative_url }}"><i class="fa-solid fa-file-lines" aria-hidden="true"></i><span>CV</span></a>
  </div>
  <p class="portfolio-contact-note">{{ site.contact_note }}</p>
</div>
