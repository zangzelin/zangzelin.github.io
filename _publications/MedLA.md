---
title: "MedLA: A Logic-Driven Multi-Agent Framework for Complex Medical Reasoning with Large Language Models"
collection: publications
category: conferences
author_role: corresponding
rankings: [CCF-A, CAAI-A]
selected: true
permalink: /publication/2026-02-20-medla
excerpt: 'Siqi Ma, Jiajie Huang, Bolin Yang, Fan Zhang, Jinlin Wu, Yue Shen, Guohui Fan, Zhu Zhang, <b>Zelin Zang&dagger;</b>, <i>AAAI Conference on Artificial Intelligence (AAAI)</i>, 2026, <span class="badge">CCF-A, Oral</span>, <span class="badge">Corresponding Author</span>'
date: 2026-02-20
venue: 'AAAI Conference on Artificial Intelligence (AAAI)'
paperurl: 'https://arxiv.org/abs/2509.23725'
bibtexurl: '/files/bibtex/MedLA.bib'
citation: 'Siqi Ma, Jiajie Huang, Bolin Yang, Fan Zhang, Jinlin Wu, Yue Shen, Guohui Fan, Zhu Zhang, Zelin Zang. (2026). &quot;MedLA: A Logic-Driven Multi-Agent Framework for Complex Medical Reasoning with Large Language Models.&quot; <i>AAAI Conference on Artificial Intelligence (AAAI)</i>.'
---

When two medical AI agents disagree, the final answers alone do not reveal which step went wrong. MedLA organizes medical rules, patient facts and intermediate conclusions into logic trees so the agents can check and revise a disputed step. On the MedDDx diagnostic-question benchmark, mean accuracy with Llama 3.1 8B rose from 36.9% with the baseline to 44.3% with MedLA; this measures answers to benchmark questions, not clinical outcomes.

<details lang="zh" class="paper-zh-summary">
  <summary>中文导读</summary>
  <p>两个医学智能体给出不同答案时，分歧可能出在医学规则，也可能出在对患者事实的解读。MedLA 把前提和中间结论组织为逻辑树，让智能体逐步核对并修正分歧。在 MedDDx 诊断问答基准上，同用 Llama 3.1 8B，基线和 MedLA 的平均准确率分别为 36.9% 和 44.3%；这是答题表现，不是临床疗效。</p>
</details>

[Code on GitHub](https://github.com/alexander2618/MedLA)

<figure class="paper-result">
  <a href="/images/paper-figures/medla-discussion.png"><img src="/images/paper-figures/medla-discussion.png" alt="Two medical agents compare answers in a role-based discussion and compare reasoning steps with MedLA logic trees." loading="lazy"></a>
  <figcaption>In this example, two medical agents use logic trees to locate a disputed reasoning step rather than simply disagreeing about the final answer.</figcaption>
</figure>
