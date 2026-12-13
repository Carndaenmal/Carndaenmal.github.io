---
layout: page
title: About Me
permalink: /
description: "Dane Malenfant is a machine learning researcher studying reciprocity, credit assignment, continual learning, and AI safety."
last_modified_at: 2026-12-12
identity_masthead: true
masthead_eyebrow: Machine learning researcher
masthead_title: Dane Malenfant
masthead_focus: I study cooperation, credit assignment, and behavioural control in adaptive learning systems.
---

<section class="home-news" aria-labelledby="selected-news-and-updates">
  <h2 id="selected-news-and-updates">Latest news</h2>
  {% assign latest = site.data.news | slice: 0, 3 %}
  {% include news-list.html items=latest %}
  {% if site.data.news.size > 3 %}
  <details class="news-archive">
    <summary>Earlier news</summary>
    {% assign older = site.data.news | slice: 3, site.data.news.size %}
    {% include news-list.html items=older %}
  </details>
  {% endif %}
</section>

<div class="home-intro" markdown="1">
<div class="home-intro__text" markdown="1">
Tānishi, wīpēsākāstēw. I received my [MSc in Computer Science](/publications/#thesis) from [McGill University](https://www.mcgill.ca/) in October 2026. I conducted my research at [Mila – The Québec AI Institute](https://mila.quebec/en) under the supervision of [Dr. Blake Richards](https://mila.quebec/en/directory/blake-richards) in the [Learning in Neural Circuits (LiNC) lab](https://linclab.mila.quebec/).

I recently completed an AI Engineering and Software internship at [Veris AI](https://veris.ai/) in New York, working on compositional task generation and evaluation infrastructure for AI agents.

I am based in [Mile End](https://www.thetribune.ca/the-mile-end-music-history-montreal-artist/), Montréal.

</div>
<figure class="home-intro__figure">
  <img class="home-hero" src="/images/rathlyn-hero.jpg" alt="Dane Malenfant speaking at an event" width="1200" height="688" decoding="async">
  <figcaption>Research / Community / Conversation</figcaption>
</figure>
</div>

Previously, I completed a bachelor's degree in Computer Science, with additional studies in psychology, at McGill University in 2022 as a first-generation student.

Before that, I earned a certificate in French as a Second Language from the [University of Regina](https://www.uregina.ca/) in 2018 and later passed the B2 DELF.

---

## Research Interests

- **Cooperation and Coordination** in multi-agent environments, with a particular focus on formalizing what constitutes an agent in an interactive environment.
- The **Credit Assignment Problem** in learning systems, especially in its structural, temporal, and long-horizon forms.
- **Self-Monitoring** in gradient-based systems, focusing on how learning systems represent and use information about their own adaptation dynamics and how those dynamics affect the learning process.
- **AI Safety** for adaptive agents, motivated by the inevitability of continual learning in real-world environments and focused on preserving behavioural control under ongoing adaptation.

---

During my undergraduate studies, I was involved with [Encode Canada](https://encodecanada.ca/#/team), where I contributed to AI literacy and ethics initiatives by writing [blog posts](https://montrealethics.ai/category/columns/recess/) for the [Montréal AI Ethics Institute](https://montrealethics.ai/) and judging hackathons.

I also co-led the machine learning division of [McGill Neurotech](https://github.com/NTX-McGill/NeuroTechX-McGill-2021), where we developed a [brain–computer interface speller](https://youtu.be/NdMm_riAEsY?si=R1XNsxR7Mtio7dLj) that used EEG responses to visually presented letters.

In my final year, I co-authored a [paper on causal reasoning in narrative](https://txtlab.org/2022/05/why-capturing-causal-reasoning-in-narrative/).

Currently, I serve on the advisory board of [Indigenous Pathfinders in AI](https://mila.quebec/en/ai4humanity/learning/indigenous-pathfinders-in-ai) and am a citizen of [Métis Nation—Saskatchewan](https://metisnationsk.com/about-metis/).

---

## Research support

I received computing support from the Digital Research Alliance of Canada (DRAC), the Innovation, Development and Technologies (IDT) team at Mila, and the National Energy Research Scientific Computing Center (NERSC), a U.S. Department of Energy Office of Science User Facility.
