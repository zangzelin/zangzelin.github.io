---
title: "DiffAug: Enhance Unsupervised Contrastive Learning with Domain-Knowledge-Free Diffusion-based Data Augmentation"
collection: publications
category: conferences
author_role: first
rankings: [CCF-A, CAAI-A]
selected: true
permalink: /publication/2024-07-01-boosting-contrastive
excerpt: '<b>Zelin Zang</b>, Hao Luo, Kai Wang, Panpan Zhang, Fan Wang, Stan Li, Yang You, <i>International Conference on Machine Learning (ICML)</i>, 2024, <span class="badge">CCF-A</span>, <span class="badge">First Author</span>'
date: 2024-07-01
venue: 'International Conference on Machine Learning (ICML)'
paperurl: 'https://proceedings.mlr.press/v235/zang24a.html'
bibtexurl: '/files/bibtex/DiffAug.bib'
citation: 'Zelin Zang, Hao Luo, Kai Wang, Panpan Zhang, Fan Wang, Stan Li, Yang You. (2024). &quot;DiffAug: Enhance Unsupervised Contrastive Learning with Domain-Knowledge-Free Diffusion-based Data Augmentation.&quot; <i>International Conference on Machine Learning (ICML)</i>.'
---

Contrastive learning needs different views of the same example, but choosing transformations by hand takes domain knowledge. DiffAug uses a diffusion model to generate alternative views for training without requiring a hand-designed augmentation rule for each domain. The downstream classification experiments test whether the resulting representations are useful, rather than judging the generated examples by appearance alone.

<details lang="zh" class="paper-zh-summary">
  <summary>中文导读</summary>
  <p>对比学习需要让模型从不同版本的样本中认出同一个对象，但人工选择变换往往依赖领域经验。DiffAug 用扩散模型生成训练所需的不同视图，而不是为每个领域手写增强规则。论文通过下游分类任务检验学到的表示是否有用，而不只看生成的样本像不像。</p>
</details>

[Code on GitHub](https://github.com/zangzelin/code_diffaug) · [ICML poster](https://icml.cc/virtual/2024/poster/32932)
