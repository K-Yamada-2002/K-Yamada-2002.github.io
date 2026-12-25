---
layout: page
lang: en
title: Research
site_name: Koki Yamada
description: Koki Yamada’s research on the Lagrange and Markov spectra, including intervals below Hall’s ray and Berstein’s conjecture.
nav_current: research
lang_url: /research/
copyright_name: Koki Yamada
---
<p class="lead narrow">
  I am interested in ergodic theory and Diophantine approximation. My current work concerns the Lagrange and Markov spectra, particularly the intervals they contain.
</p>

<section class="research-section">
  <h2>Papers</h2>
  <div class="entry-list">
    <section class="entry" id="intervals">
      <h3>Intervals in the Lagrange and Markov Spectra</h3>
      <p>I showed that the Lagrange and Markov spectra both contain two closed intervals below Hall’s ray, [4.51104888, 4.52] and [4.52173315, 4.52762938]. In each spectrum, the two intervals lie in distinct connected components.</p>
      <p>Using the same covering argument, I also gave a computer-assisted proof of Freiman’s theorem that both spectra contain the half-line beginning at Freiman’s constant (approximately 4.52783).</p>
      <p><a href="https://arxiv.org/abs/2612.39774" target="_blank" rel="noopener noreferrer">arXiv:2612.39774</a> · <a href="https://github.com/K-Yamada-2002/verify-freiman-constant" target="_blank" rel="noopener noreferrer">GitHub (verify-freiman-constant)</a></p>
    </section>
  </div>
</section>

<section class="research-section">
  <h2>Ongoing Research</h2>
  <div class="entry-list">
    <section class="entry">
      <h3>Berstein’s Conjecture</h3>
      <p>Berstein conjectured that the Lagrange spectrum contains the interval [4.1, 4.52]. Building on the method in <a href="#intervals">my paper on the two spectra</a>, I am investigating how far to the left of 4.52 I can extend an interval common to both spectra.</p>
      <p>AI agents run scheduled searches for covers that could extend the interval further. A verification program uses exact arithmetic to check whether the proposed covers satisfy the required conditions.</p>
      <p><a href="https://github.com/K-Yamada-2002/Berstein" target="_blank" rel="noopener noreferrer">GitHub (Berstein)</a></p>
    </section>
  </div>
</section>
