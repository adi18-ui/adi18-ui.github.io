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

I am Aditya Sahoo, with a background in Computer Science and Engineering from Haldia Institute of Technology, India.

My research interests lie at the intersection of computational neuroscience and machine learning. I am particularly interested in understanding how information is represented in the brain and how these representations can be decoded from non-invasive neural recordings such as EEG and MEG.

My work has explored neural speech decoding, intent detection, and the analysis of functional and effective connectivity. I am also interested in developing computational methods to better understand the spatial and temporal dynamics of neural activity.

### Research Interests

- Neural Speech Decoding and Inner Speech
- Brain-Computer Interfaces (BCIs)
- Neural Signal Processing (EEG/MEG)
- Functional and Effective Brain Connectivity
- Machine Learning for Neural Time Series

<style>
.portfolio-contact {
  margin: 2rem 0 1.5rem;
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
}
@media (prefers-reduced-motion: reduce) {
  .portfolio-contact .portfolio-contact-links a { transition: none; }
}
</style>

<div class="portfolio-contact">
  <div class="portfolio-contact-links" aria-label="Contact and professional profiles">
    <a href="mailto:{{ site.data.socials.email | escape }}"><i class="fa-solid fa-envelope" aria-hidden="true"></i><span>Email</span></a>
    <a href="https://github.com/{{ site.data.socials.github_username | escape }}" target="_blank" rel="external nofollow noopener"><i class="fa-brands fa-github" aria-hidden="true"></i><span>GitHub</span></a>
    <a href="https://www.linkedin.com/in/{{ site.data.socials.linkedin_username | escape }}" target="_blank" rel="external nofollow noopener"><i class="fa-brands fa-linkedin" aria-hidden="true"></i><span>LinkedIn</span></a>
    <a href="{{ site.data.socials.cv_pdf | relative_url }}"><i class="fa-solid fa-file-lines" aria-hidden="true"></i><span>CV</span></a>
  </div>
  <p class="portfolio-contact-note">{{ site.contact_note }}</p>
</div>
