---
title: "HDTree: Generative Modeling of Cellular Hierarchies for Robust Lineage Inference"
collection: publications
category: conferences
author_role: first
rankings: [CCF-A, CAAI-A]
selected: true
permalink: /publication/2026-icml-hdtree
excerpt: '<b>Zelin Zang</b>, WenZhe Li, Yongjie Xu, Chang Yu, Changxi Chi, Jingbo Zhou, Zhen Lei, Stan Z. Li, <i>International Conference on Machine Learning (ICML)</i>, 2026, <span class="badge">CCF-A</span>, <span class="badge">First Author</span>'
date: 2026-05-01
venue: 'International Conference on Machine Learning (ICML)'
paperurl: 'https://arxiv.org/abs/2506.23287'
bibtexurl: '/files/bibtex/HDTree.bib'
citation: 'Zelin Zang, WenZhe Li, Yongjie Xu, Chang Yu, Changxi Chi, Jingbo Zhou, Zhen Lei, Stan Z. Li. (2026). &quot;HDTree: Generative Modeling of Cellular Hierarchies for Robust Lineage Inference.&quot; <i>International Conference on Machine Learning (ICML)</i>.'
---

Single-cell measurements capture cell states, but not the paths connecting them. HDTree learns a hierarchy of states and uses a diffusion model conditioned on paths through that hierarchy to reconstruct observations. In the synthetic example below, the inferred tree recovers the known branching pattern; a branch inferred from real cell measurements is a hypothesis, not direct evidence of ancestry.

<details lang="zh" class="paper-zh-summary">
  <summary>中文导读</summary>
  <p>单细胞测量记录了细胞的状态，却没有直接记录它们从哪里来。HDTree 学习状态之间的层级关系，再沿树上的路径重构观测数据。下图使用分支结构已知的模拟数据，因此能直接比较推断结果与真实结构；对真实细胞推断出的谱系，仍需独立验证。</p>
</details>

<figure class="paper-result">
  <a href="/images/paper-figures/hdtree-topology.png"><img src="/images/paper-figures/hdtree-topology.png" alt="Synthetic branching data: known structure, HDTree and three comparison methods, with their inferred trees underneath." loading="lazy"></a>
  <figcaption>Recovering a known branching structure in a synthetic benchmark. The top row shows the data and model outputs; the bottom row compares the inferred connections.</figcaption>
</figure>
