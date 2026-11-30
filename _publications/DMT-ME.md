---
title: "DMT-ME: MOE-Enhanced Explainable Deep Manifold Transformation for Complex Data Embedding and Visualization"
collection: publications
category: manuscripts
author_role: first
rankings: [CCF-A, CAAI-A, SCI-Q1]
selected: true
permalink: /publication/2026-01-01-dmt-me
excerpt: '<b>Zelin Zang</b>, Yuhao Wang, Jinlin Wu, Hong Liu, Yue Shen, Zhen Lei, Stan Z. Li, <i>IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)</i>, 2026, <span class="badge">CCF-A, SCI Q1, IF=20</span>, <span class="badge">First Author</span>'
date: 2026-01-01
venue: 'IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)'
paperurl: 'https://doi.org/10.1109/tpami.2026.3705888'
bibtexurl: '/files/bibtex/DMT-ME.bib'
citation: 'Zelin Zang, Yuhao Wang, Jinlin Wu, Hong Liu, Yue Shen, Zhen Lei, Stan Z. Li. (2026). &quot;DMT-ME: MOE-Enhanced Explainable Deep Manifold Transformation for Complex Data Embedding and Visualization.&quot; <i>IEEE Transactions on Pattern Analysis and Machine Intelligence (TPAMI)</i>.'
---

How can a low-dimensional map tell us which input features distinguish one region from another? DMT-ME trains several expert networks on different feature subsets and combines their representations into a shared map. In the handwritten-character example below, the selected regions link back to individual characters and the strokes emphasized by different experts.

<details lang="zh" class="paper-zh-summary">
  <summary>中文导读</summary>
  <p>降维图上相邻的点代表哪些字符？哪些笔画让它们聚在一起？DMT-ME 让不同的专家网络关注不同的输入特征，再把它们学到的表示汇成一张图。下图从选区回到原始字形，可以对照各专家关注的笔画，而不只是看点云的形状。</p>
</details>

[Code on GitHub](https://github.com/zangzelin/code_dmtme)

<figure class="paper-result">
  <a href="/images/paper-figures/dmt-me-kmnist.png"><img src="/images/paper-figures/dmt-me-kmnist.png" alt="Handwritten characters on the DMT-ME map, with samples from six regions and examples of the strokes highlighted by the model." loading="lazy"></a>
  <figcaption>The map at left groups handwritten characters. The middle panels show examples from the six marked regions; the right panels highlight strokes associated with selected experts.</figcaption>
</figure>
