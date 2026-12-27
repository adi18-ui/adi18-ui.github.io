---
layout: page
title: My Research Journey
permalink: /research-journey/
nav: true
nav_order: 2.5
---

<style>
.post > .post-header { border-left: 3px solid var(--global-theme-color); padding: .06rem 0 .1rem 1rem; margin-bottom: 2rem; }
.post > .post-header .post-title { font-size: clamp(2.1rem, 4vw, 2.6rem); font-weight: 500; line-height: 1.2; margin: 0; }
.post > .post-header .post-description:empty { display: none; }
.research-journey { --journey-accent: var(--global-theme-color); --journey-border: var(--global-divider-color); --journey-muted: var(--global-text-color); --journey-muted: color-mix(in srgb, var(--global-text-color) 72%, var(--global-bg-color)); display: grid; grid-template-columns: minmax(125px, 17%) minmax(0, 1fr); gap: clamp(1.15rem, 3vw, 1.8rem); align-items: stretch; margin: 0 0 3rem; }
.research-journey .journey-sidebar { border-right: 1px solid var(--journey-border); padding-right: .9rem; }
.research-journey .journey-toc { position: sticky; top: 5.5rem; display: flex; flex-direction: column; gap: .8rem; }
.research-journey .journey-toc-label { font-size: .76rem; font-weight: 600; text-transform: uppercase; letter-spacing: .09em; color: var(--journey-muted); margin: 0 0 .35rem; }
.research-journey .journey-toc a { font-size: .92rem; line-height: 1.5; text-decoration: none; color: var(--global-text-color); border: 0; overflow-wrap: anywhere; transition: color .15s ease; }
.research-journey .journey-toc a:hover, .research-journey .journey-toc a[aria-current="location"] { color: var(--journey-accent); }
.research-journey .journey-content { min-width: 0; }
.research-journey .journey-chapter { scroll-margin-top: 5.25rem; }
.research-journey .journey-chapter + .journey-chapter { border-top: 1px solid var(--journey-border); margin-top: 2.2rem; padding-top: 1.85rem; }
.research-journey .journey-chapter h2 { font-size: clamp(1.4rem, 2.5vw, 1.82rem); font-weight: 500; line-height: 1.3; margin: 0 0 1rem; }
.research-journey .journey-chapter p { font-size: 1.02rem; line-height: 1.76; margin: 0 0 1.1rem; text-align: justify; }
.research-journey .journey-chapter p:last-child { margin-bottom: 0; }
.research-journey .journey-photo { margin: 1.35rem auto 1.65rem; width: 100%; max-width: 640px; }
.research-journey .journey-photo img { display: block; width: 100%; height: auto; border-radius: 6px; }
.research-journey .journey-photo figcaption { font-size: .83rem; line-height: 1.5; text-align: center; color: var(--journey-muted); margin: .6rem 0 0; }
.research-journey .journey-portrait { max-width: 420px; }
.research-journey .journey-project-link { display: inline-block; margin: .1rem 0 .3rem; color: var(--journey-accent); font-weight: 500; text-decoration: none; font-size: .95rem; }
.research-journey .journey-project-link:hover { text-decoration: underline; }
@media(max-width: 767px) {
  .research-journey { grid-template-columns: minmax(0, 1fr); gap: 1.5rem; }
  .research-journey .journey-sidebar { border-right: 0; border-bottom: 1px solid var(--journey-border); padding: 0 0 1.2rem; }
  .research-journey .journey-toc { position: static; gap: .5rem; }
  .research-journey .journey-toc a { font-size: .94rem; }
  .research-journey .journey-chapter + .journey-chapter { margin-top: 1.85rem; padding-top: 1.45rem; }
}
@media(prefers-reduced-motion: reduce) { .research-journey .journey-toc a { transition: none; } }
</style>

<div class="research-journey" markdown="0">
  <aside class="journey-sidebar">
    <nav class="journey-toc" aria-label="Table of contents">
      <p class="journey-toc-label">Table of contents</p>
      <a href="#discovering-research" aria-current="location">Discovering Research</a>
      <a href="#language-to-brain">From Language Models to Brain Models</a>
      <a href="#learning-through-experimentation">Learning Through Experimentation</a>
      <a href="#second-attempt">Beyond Speech Detection</a>
      <a href="#building-bcis">Brain Computer Interfaces</a>
    </nav>
  </aside>
  <div class="journey-content">

    <section class="journey-chapter" id="discovering-research">
      <h2>Discovering Research</h2>
      <p>My background is primarily in computer science, having pursued a four-year B.Tech degree in India. In my second year, I was exploring different fields and decided to start with machine learning. I had always wanted to conduct research, so I contacted my professor, Angana Chakraborty, for guidance. She asked me to read her ongoing work on hostile content detection in Hindi. At that time, I had no idea that this would eventually become my final-year project.</p>
      <p>That was my first time reading a research paper and trying to understand and replicate its results. Initially, I was completely clueless about language models like BERT and GPT, but as I read more papers and implemented different methods, I slowly gained a better understanding of these models.</p>
      <p>I spent an entire semester working on the project, but I didn't get any fruitful results. All my implementations performed below the benchmark, and newer methods, such as Graph Neural Networks, which I was asked to explore, were completely unfamiliar to me.</p>
      <p>I temporarily dropped the project as I needed to focus on my end-semester examinations. Although I didn't get the results I had hoped for, I got first hand experience of what research was like. I wanted to explore it further which eventually led me to apply for research internship in my 3rd year.</p>
    </section>

    <section class="journey-chapter" id="language-to-brain">
      <h2>From Language Models to Brain Models</h2>
      <p>In my third year, I miraculously landed a research internship at IIT Madras through the IASc fellowship, under the guidance of Dr. Sheetal Kalyani, who was incredibly helpful and motivating. I was excited to start and learn from my first research internship.</p>
      <figure class="journey-photo">
        <img src="{{ '/assets/img/journey_iit_experiments.webp' | relative_url }}" alt="My laptop running model training with research notes alongside during my IIT Madras internship" loading="lazy" width="2048" height="1152">
        <figcaption>Training deep learning models for MEG-based speech detection during the PNPL 2025 competition.</figcaption>
      </figure>
      <p>Initially, I thought I would be working on language models, something related to my previous research. Instead, I was offered something I had no experience in: “Neural Signal Decoding”.</p>
      <p>It was part of the <strong>NeurIPS 2025 PNPL competition</strong>, which consisted of two stages. Since my internship began in July, we had only one month remaining for the first stage: <strong>Speech Detection</strong> from MEG Signals.</p>
      <p>The initial weeks were pretty chaotic for me, as I had never worked in a research lab before, read extensive research papers, or attended formal research meetings every day. Given the scale of the project, several other people joined our team, including two PhD researchers from the same lab.</p>
    </section>

    <section class="journey-chapter" id="learning-through-experimentation">
      <h2>Learning Through Experimentation</h2>
      <p>I primarily focused on exploring different machine learning algorithms to improve our leaderboard performance. We started with CNN architectures but switched to Transformers midway when we weren't getting the expected results. Although our models performed well on the training dataset, their performance dropped sharply on the test dataset.</p>
      <figure class="journey-photo">
        <img src="{{ '/assets/img/journey_iit_madras.webp' | relative_url }}" alt="A photograph of me during my IIT Madras research internship" loading="lazy" width="2048" height="1152">
        <figcaption>A moment from my first research internship at IIT Madras, 2025.</figcaption>
      </figure>
      <p>I read a ton of research papers and experimented with various methods, hoping one of them might work for our case. I learned a lot more by actually running algorithms and seeing how the results turned out than I ever did from just studying theory.</p>
      <p>Working with brain signals for over a month gave me an overall idea of what it was like to work with neural data. I learned about signal processing, dealing with noisy recordings, and domain shift. I also realised how important it was to understand the data itself rather than simply experimenting with different model architectures.</p>
      <p>One particularly exciting part of the experience was gaining access to the lab's A100 GPUs, which allowed me to run our experiments at lightning speed.</p>
      <p>Our team didn't secure the position we had hoped for on the leaderboard, but I gained tons of knowledge and experience working on the project.</p>
    </section>

    <section class="journey-chapter" id="second-attempt">
      <h2>Beyond Speech Detection</h2>
      <p>The second stage of the PNPL 2025 competition focused on <strong>Phoneme Classification</strong> using the LibriBrain dataset.</p>
      <p>We lost a few days messing around with the starter Colab notebook from the organizers. It just wasn't giving us the results we wanted, so we scrapped that route, went back to our old architecture, and built on top of it instead.</p>
      <p>This time, we also experimented with signal averaging to reduce noise in the neural recordings. Fortunately, the second stage allowed us two full months to explore different methodologies without the same urgency we had experienced during the first stage.</p>
      <p>Ultimately, our team, “Mind Readers”, secured the 10th position on the final leaderboard. While we had hoped for a single-digit rank, the experience and learning I gained were truly rewarding.</p>
      <p>Later, I discovered that many of the top-ranked participants were PhD researchers from leading laboratories, which put our achievement into perspective, considering that we were working with brain data for the first time.</p>
    </section>

    <section class="journey-chapter" id="building-bcis">
      <h2>Brain Computer Interfaces</h2>
      <p>My second research internship was in May 2026 at IIIT Sri City. This time, I specifically applied for a BCI internship because, by then, I had decided that computational neuroscience was the field I wanted to work in.</p>
      <p>Initially, I was supposed to work on EEG-based intent detection, but the Emotiv headset we were planning to use turned out to be faulty. So, we decided to build our own DIY signal acquisition setup and switched our focus from intent detection to distinguishing deliberate double blinks from normal single blinks.</p>
      <p>Unlike my previous internship, where we had a readily available dataset, this time we built our own signal acquisition setup using an ESP32 and collected the data ourselves.</p>
      <figure class="journey-photo journey-portrait">
        <img src="{{ '/assets/img/journey_iiit_eog.png' | relative_url }}" alt="Wearing forehead electrodes with red and yellow leads while collecting EOG data at IIIT Sri City" loading="lazy" width="1122" height="1402">
        <figcaption>Collecting EOG data using our custom-built signal acquisition setup at IIIT Sri City, 2026. <span>(Background slightly extended for framing.)</span></figcaption>
      </figure>
      <p>This was my first experience working directly with signal acquisition hardware. I learned about electrode placement, contact quality, and the practical challenges of recording neural and ocular signals.</p>
      <p>We initially experimented with deep learning models but eventually switched to a simpler rule-based approach, which was more suitable for real-time detection. Surprisingly, we spent more time debugging the entire system than improving the detection algorithm itself.</p>
      <p>By the end of the internship, we had built a working prototype that allowed users to select an on-screen object by deliberately blinking twice. The system was mainly tested on me.</p>
      <p>The biggest lesson I learned from this internship was that more complex models don't always give better results. But working on this project made me realise that sometimes, understanding the data and the system itself matters more than the complexity of the model we use.</p>
    </section>

  </div>
</div>

<script>
(function () {
  const root = document.querySelector('.research-journey');
  if (!root) return;
  const links = Array.from(root.querySelectorAll('.journey-toc a'));
  const chapters = Array.from(root.querySelectorAll('.journey-chapter'));
  function update() {
    let active = chapters[0];
    for (const chapter of chapters) {
      if (chapter.getBoundingClientRect().top <= 130) active = chapter;
    }
    for (const link of links) {
      if (link.getAttribute('href') === '#' + active.id) link.setAttribute('aria-current', 'location');
      else link.removeAttribute('aria-current');
    }
  }
  let frame = 0;
  function onScroll() {
    if (frame) return;
    frame = requestAnimationFrame(function () { frame = 0; update(); });
  }
  window.addEventListener('scroll', onScroll, { passive: true });
  window.addEventListener('resize', onScroll);
  update();
})();
</script>
