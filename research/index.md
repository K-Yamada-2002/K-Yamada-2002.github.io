---
layout: page
lang: ja
title: 研究
site_name: 山田航輝
heading: 研究
description: 山田航輝の研究紹介。ディオファントス近似、Lagrange スペクトラムと Markov スペクトラム、Hall’s ray の左側の区間と Berstein 予想。
nav_current: research
lang_url: /en/research/
copyright_name: 山田航輝
---
<p class="lead narrow">
  エルゴード理論とディオファントス近似に関心があります。現在は Lagrange スペクトラムと Markov スペクトラムを研究し、これらの集合がどのような区間を含むかを調べています。
</p>

<section class="research-section">
  <h2>論文</h2>
  <div class="entry-list">
    <section class="entry" id="intervals">
      <h3>Intervals in the Lagrange and Markov Spectra</h3>
      <p>Hall’s ray の左側にある二つの閉区間 [4.51104888, 4.52] と [4.52173315, 4.52762938] が、Lagrange スペクトラムと Markov スペクトラムの両方に含まれることを示しました。どちらのスペクトラムでも、この二つの区間は異なる連結成分に属します。</p>
      <p>また、同じ被覆の手法を用いて、Freiman 定数（約 4.52783）を始点とする半直線が両スペクトラムに含まれるという Freiman の定理に、計算機援用証明を与えました。</p>
      <p><a href="https://arxiv.org/abs/2612.39774" target="_blank" rel="noopener noreferrer">arXiv:2612.39774</a> · <a href="https://github.com/K-Yamada-2002/verify-freiman-constant" target="_blank" rel="noopener noreferrer">GitHub (verify-freiman-constant)</a></p>
    </section>
  </div>
</section>

<section class="research-section">
  <h2>進行中の研究</h2>
  <div class="entry-list">
    <section class="entry">
      <h3>Berstein 予想</h3>
      <p>区間 [4.1, 4.52] が Lagrange スペクトラムに含まれるという Berstein 予想を研究しています。<a href="#intervals">論文</a>で用いた手法を発展させ、右端の 4.52 から左へどこまで両スペクトラムに共通する区間を延ばせるかを調べています。</p>
      <p>AI エージェントが定期的に、区間をさらに延ばすための被覆を自動で探索しています。候補が見つかると、厳密な数値計算で被覆の条件が成り立つかを検証します。</p>
      <p><a href="https://github.com/K-Yamada-2002/Berstein" target="_blank" rel="noopener noreferrer">GitHub (Berstein)</a></p>
    </section>
  </div>
</section>
