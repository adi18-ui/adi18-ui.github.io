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
      <a href="#second-attempt">A Second Attempt</a>
      <a href="#building-bcis">Building Brain–Computer Interfaces</a>
    </nav>
  </aside>
  <div class="journey-content">

    <section class="journey-chapter" id="discovering-research">
      <h2>Discovering Research</h2>
      <p>My background is primarily in computer science, having pursued a standard four-year B.Tech degree in India. In my second year, I had to choose between various fields, so I decided to start with machine learning. I had always wanted to conduct research, so I contacted my professor, Angana Chakraborty, for guidance.</p>
      <p>That was my first time reading a research paper and trying to figure out how to understand and replicate it. I started working on “Detection of Hostile Content in Hindi Language”. Initially, I was completely clueless about language models like BERT and GPT, but I gradually developed a deeper understanding by implementing methods from research papers to get a stronger grip on the concepts.</p>
      <p>I spent an entire semester working on the project, but I didn't get any fruitful results. All my implementations performed below the benchmark, and newer methodologies, such as Graph Neural Networks, which I was asked to implement, were completely unfamiliar to me.</p>
      <p>I temporarily dropped the project as I needed to focus on my end-semester examinations.</p>
    </section>

    <section class="journey-chapter" id="language-to-brain">
      <h2>From Language Models to Brain Models</h2>
      <p>In my third year, I miraculously landed a research internship at IIT Madras through the IASc fellowship, under the guidance of Dr. Sheetal Kalyani, who was incredibly helpful and motivating. I was excited to start and learn from my first research internship.</p>
      <figure class="journey-photo">
        <img src="{{ '/assets/img/journey_iit_madras.webp' | relative_url }}" alt="A photograph of me during my IIT Madras research internship" loading="lazy" width="2048" height="1152">
        <figcaption>A moment from my first research internship at IIT Madras, 2025.</figcaption>
      </figure>
      <p>Initially, I thought I would be working on language models, something related to my previous research. Instead, I was offered something I had no experience in: “Decoding Brain Signals”.</p>
      <p>It was part of the NeurIPS 2025 PNPL competition. The competition consisted of two stages, each lasting two months, starting in June. However, since my internship began in July, we had only one month remaining for Stage 1: Speech Detection from MEG Signals.</p>
      <p>The initial weeks were pretty chaotic for me, as I had never worked in a research lab before, read extensive research papers, or attended formal research meetings every day. Given the scale of the project, several other people joined our team, including two PhD researchers from the same lab.</p>
    </section>

    <section class="journey-chapter" id="learning-through-experimentation">
      <h2>Learning Through Experimentation</h2>
      <p>I primarily focused on exploring different machine learning algorithms to improve our leaderboard performance. We started with traditional CNN architectures but switched to Transformers midway when we weren't getting the expected results. Although we achieved satisfactory results on our training dataset, the accuracy and F1 score dropped sharply on the test dataset.</p>
      <figure class="journey-photo">
        <img src="{{ '/assets/img/journey_iit_experiments.webp' | relative_url }}" alt="My laptop running model training with research notes alongside during my IIT Madras internship" loading="lazy" width="2048" height="1152">
        <figcaption>Training deep learning models for MEG-based speech detection during the PNPL 2025 competition.</figcaption>
      </figure>
      <p>Another area we had not focused on initially was data preprocessing. We had not applied standardisation or methods such as Independent Component Analysis (ICA) to the provided dataset. Given the low signal-to-noise ratio of the neural recordings, insufficient preprocessing may have contributed to our poor results. I read a ton of research papers and implemented various methods, hoping one of them might work for our case.</p>
      <p>Having worked with brain signals for over a month gave me an overall idea of what it was like to work with neural data. I learned a lot about signal processing, methods for dealing with noisy data, and domain shift, which was likely one of the reasons our model struggled to generalise from the training dataset to the test dataset.</p>
      <p>One particularly exciting part of the experience was gaining access to the lab's A100 GPUs, which allowed me to run our experiments at lightning speed.</p>
      <p>Our team didn't secure the position we had hoped for on the leaderboard, but I gained tons of knowledge and experience working on the project.</p>
    </section>

    <section class="journey-chapter" id="second-attempt">
      <h2>A Second Attempt</h2>
      <p>The second stage of the PNPL 2025 competition focused on phoneme classification using the LibriBrain dataset. Unlike the previous stage, this was a multiclass classification task.</p>
      <p>We made a mistake that cost us several days: we used the starter Colab notebook provided by the competition organisers as the foundation for our work. After a while, we realised that this approach was not effective for our experiments, as the loss kept increasing with each epoch. We decided to abandon that setup and return to our previous architecture, building upon it instead.</p>
      <p>This time, we experimented with signal averaging, where multiple instances of the same phoneme from the training data were averaged together. This approach helped reduce random fluctuations and suppress background noise.</p>
      <p>We began our experiments by averaging 100 samples and subsequently tested different sample sizes. Selecting the optimal sample size was crucial. If too few samples were averaged, substantial noise could remain; conversely, averaging too many samples could obscure subtle neural characteristics important for phoneme classification.</p>
      <p>Fortunately, the second stage allowed us two full months to explore different methodologies without the same urgency we had experienced during the first stage.</p>
      <p>Ultimately, our team, “Mind Readers”, secured the 10th position on the final leaderboard. While we had hoped for a single-digit rank, the experience and learning I gained were truly rewarding.</p>
      <p>Later, I discovered that many of the top-ranked participants were PhD researchers from leading laboratories, which put our achievement into perspective, considering that we were working with brain data for the first time.</p>
    </section>

    <section class="journey-chapter" id="building-bcis">
      <h2>From Decoding Brain Signals to Building Brain–Computer Interfaces</h2>
      <p>My second research internship was in May 2026 at IIIT Sri City. This time, I specifically applied for a BCI internship because, by then, I had decided that computational neuroscience was the field I wanted to work in.</p>
      <p>Initially, I was supposed to work on EEG-based intent detection, but the Emotiv headset we were planning to use turned out to be faulty. So, we decided to build our own DIY signal acquisition setup and switched our focus from intent detection to blink detection. Our goal was to distinguish deliberate double blinks from normal single blinks.</p>
      <p>Unlike my previous internship, where we had a readily available dataset, this time we had to collect the data ourselves. Our setup consisted of an ESP32 microcontroller and two channels of electrodes placed at Fp1 and Fp2. We recorded EOG signals at 256 Hz and streamed them to our computer through serial communication.</p>
      <figure class="journey-photo journey-portrait">
        <img src="{{ '/assets/img/journey_iiit_eog.png' | relative_url }}" alt="Wearing forehead electrodes with red and yellow leads while collecting EOG data at IIIT Sri City" loading="lazy" width="1122" height="1402">
        <figcaption>Collecting EOG data using our custom-built signal acquisition setup at IIIT Sri City, 2026. <span>(Background slightly extended for framing.)</span></figcaption>
      </figure>
      <p>This was my first experience working directly with signal acquisition hardware. Collecting our own data helped me understand the importance of electrode placement, contact quality, and the challenges of dealing with noisy signals.</p>
      <p>We initially experimented with a deep learning model combining CNNs and Transformers. However, the model required a three-second window of data to make a prediction, which introduced a delay in real-time detection. So, we switched to a simpler rule-based approach.</p>
      <p>We faced several other issues, including poor electrode contact, delays in serial communication, and changes in signal patterns depending on the direction of gaze. Surprisingly, we spent more time debugging the entire system than improving the detection algorithm itself.</p>
      <p>We also built a simple prototype to test our double-blink detection system in real time. The idea was to allow users to select an on-screen object by deliberately blinking twice. We experimented with webcam-based gaze tracking as well, but faced some issues with its accuracy and calibration.</p>
      <p>By the end of the internship, we had a working prototype that could detect double blinks in real time. Although the system was mainly tested on me, it worked well when the electrode contact was stable.</p>
      <p>The biggest lesson I learned was that more complex models don't always give better results. Sometimes, a simpler approach works better if we understand the signals and the hardware properly.</p>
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
