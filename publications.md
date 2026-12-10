---
layout: page
permalink: /publications/index.html
title: Publications
description: "Research publications by Dane Malenfant on agentic and multi-agent reinforcement learning, reciprocity, memory, continual learning, generative modelling, and AI governance."
last_modified_at: 2026-12-10
---

<nav class="section-nav" aria-label="Research programmes">
  <div class="section-nav__scroll">
    <a href="#reciprocity">Reciprocity</a>
    <a href="#learning">Learning, memory, and generalization</a>
    <a href="#society">AI in society and culture</a>
    <a href="#thesis">MSc thesis</a>
  </div>
</nav>

<header class="publication-page-intro">
  <p class="eyebrow">Research programmes</p>
  <h2>Questions that connect the papers</h2>
  <p>My work spans several publication venues, but it is organized here by the research problems that connect it: cooperation among learning agents, memory and credit across time and structure, and the wider social and cultural contexts of AI.</p>
</header>

<section class="publication-family publication-family--reciprocity" id="reciprocity" aria-labelledby="reciprocity-title">
  <header class="publication-family__header" data-reveal>
    <div class="publication-family__summary">
      <p class="publication-family__eyebrow">Research programme · Ongoing</p>
      <h2 id="reciprocity-title">Reciprocity &amp; Multi-Agent Learning</h2>
      <p>How can adaptive agents learn to cooperate when benefits are delayed, hidden, costly to produce, or mediated by another learner?</p>
    </div>
  </header>

  <div class="publication-family__papers">
    <article class="publication-feature" aria-labelledby="hidden-gifts-title" data-project-family="reciprocity" data-reveal>
      <span class="publication-record-number" aria-hidden="true">01</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Accepted</span>
        <span class="status-badge status-badge--secondary">Code available</span>
      </div>
      <p class="publication-feature__eyebrow">RLC 2026 · Montréal, Canada · August 2026</p>
      <h3 id="hidden-gifts-title">The Challenge of Hidden Gifts in Multi-Agent Reinforcement Learning</h3>
      <p class="publication-feature__authors"><strong>Dane Malenfant</strong> and Blake Aaron Richards</p>

      <dl class="publication-feature__details">
        <dt>Question</dt>
        <dd>How can agents learn reciprocal behaviour when helpful actions produce delayed or difficult-to-observe benefits?</dd>

        <dt>Contribution</dt>
        <dd>We introduce a shared-key grid-world that makes helpful actions unobservable, show that several state-of-the-art multi-agent reinforcement learning algorithms fail to obtain the collective reward, and derive a learning-aware policy-gradient correction that reduces variance and improves reliable convergence to collective success.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for The Challenge of Hidden Gifts">
        <a href="https://rlj.org/papers/malenfant2026the">Paper</a>
        <a href="https://github.com/sfw3r43gegya/Manitokan">Code</a>
        <a href="https://arxiv.org/abs/2505.20579">arXiv</a>
        <a href="https://rlj.org/papers/malenfant2026the">BibTeX</a>
      </nav>
      <div class="publication-copy-sources" hidden>
        <span data-copy-source="citation">Malenfant, D., &amp; Richards, B. A. (2026). The challenge of hidden gifts in multi-agent reinforcement learning. Reinforcement Learning Journal, 7.</span>
        <pre data-copy-source="bibtex">@article{malenfant2026the,
  title={The challenge of hidden gifts in multi-agent reinforcement learning},
  author={Dane Malenfant and Blake Aaron Richards},
  journal={Reinforcement Learning Journal},
  volume={7},
  year={2026},
  url={https://rlj.org/papers/malenfant2026the}
}</pre>
      </div>
      </div>
      <figure class="publication-record-figure">
        <img
          src="/images/hidden-gifts-variance-480.webp"
          srcset="/images/hidden-gifts-variance-480.webp 480w, /images/hidden-gifts-variance-960.webp 960w"
          sizes="(max-width: 650px) calc(100vw - 73px), (max-width: 850px) 220px, 290px"
          data-full-src="/images/var_pic.png"
          class="publication-feature__image"
          alt="Variance in collective success across training for four policy-gradient variants"
          data-figure-caption="Figure 5b. Variance in collective success across training for vanilla policy-gradient, maximum-entropy, correction, and self-correction agents. Self-correction produces the lowest variance, making cooperative learning more reliable."
          width="1528"
          height="1398"
          loading="lazy"
          decoding="async"
        >
        <figcaption class="publication-record-caption">Figure 5b. Variance in collective success across training for vanilla policy-gradient, maximum-entropy, correction, and self-correction agents. Self-correction produces the lowest variance, making cooperative learning more reliable.</figcaption>
      </figure>
    </article>

    <article class="publication-feature" aria-labelledby="moral-hazard-title" data-project-family="reciprocity" data-reveal>
      <span class="publication-record-number" aria-hidden="true">02</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Accepted · Oral</span>
        <span class="status-badge status-badge--secondary">Revised v7</span>
        <span class="status-badge status-badge--secondary">Code available</span>
      </div>
      <p class="publication-feature__eyebrow">AI4GOOD @ NeurIPS 2026 · Social Simulation with LLMs @ COLM 2026 · arXiv v7, September 2026</p>
      <h3 id="moral-hazard-title">Moral Hazard in Multi-Agent Language Models</h3>
      <p class="publication-feature__authors"><strong>Dane Malenfant</strong></p>

      <dl class="publication-feature__details">
        <dt>Question</dt>
        <dd>How do language agents cooperate when gathering useful information is costly, hidden, and primarily benefits another agent?</dd>

        <dt>Contribution</dt>
        <dd>I introduce the Dialogue Moral Hazard Game and evaluate fourteen open-weight and four frontier models across acquisition, communication, downstream use, and team success. I also introduce CREDIT, a counterfactual mechanism-aligned prompt optimizer that rewards robust causal contribution and preserves query-mediated behaviour across changing information structures.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Moral Hazard in Multi-Agent Language Models">
        <a href="/blogs/dialogue-moral-hazard/">Interactive blog</a>
        <a href="https://arxiv.org/pdf/2607.23982">Paper</a>
        <a href="https://github.com/Carndaenmal/dialogue-moral-hazard-game">Code</a>
        <a href="https://arxiv.org/abs/2607.23982">arXiv</a>
        <a href="https://arxiv.org/html/2607.23982">HTML</a>
        <a href="https://arxiv.org/abs/2607.23982">BibTeX</a>
      </nav>
      <div class="publication-copy-sources" hidden>
        <span data-copy-source="citation">Malenfant, D. (2026). Moral hazard in multi-agent language models. arXiv preprint arXiv:2607.23982. https://doi.org/10.48550/arXiv.2607.23982</span>
        <pre data-copy-source="bibtex">@article{malenfant2026moral,
  title={Moral Hazard in Multi-Agent Language Models},
  author={Malenfant, Dane},
  journal={arXiv preprint arXiv:2607.23982},
  year={2026},
  doi={10.48550/arXiv.2607.23982},
  url={https://arxiv.org/abs/2607.23982}
}</pre>
        <span data-copy-source="doi">10.48550/arXiv.2607.23982</span>
      </div>
      </div>
      <figure class="publication-record-figure">
        <img
          src="/images/gepa.png"
          class="publication-feature__image"
          alt="GPT-5.6 Sol query, team-success, and local-reward rates across query costs"
          data-figure-caption="Figure 2A. GPT-5.6 Sol's query-cost sweep. As querying becomes more expensive, querying and team success decline while preservation of local reward increases."
          width="1058"
          height="730"
          loading="lazy"
        >
        <figcaption class="publication-record-caption">Figure 2A. GPT-5.6 Sol's query-cost sweep. As querying becomes more expensive, querying and team success decline while preservation of local reward increases.</figcaption>
      </figure>
    </article>

    <article class="publication-feature" aria-labelledby="worlds-edge-title" data-project-family="reciprocity" data-reveal>
      <span class="publication-record-number" aria-hidden="true">03</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Accepted</span>
        <span class="status-badge status-badge--secondary">Revised v3</span>
        <span class="status-badge status-badge--secondary">Code available</span>
      </div>
      <p class="publication-feature__eyebrow">Accepted to Continual World Models Workshop · NeurIPS 2026 · arXiv v3, revised September 2026 · Previously presented at World Modeling Workshop 2026</p>
      <h3 id="worlds-edge-title">Reinforcing the World's Edge: A Continual Learning Problem in the Multi-Agent-World Boundary</h3>
      <p class="publication-feature__authors"><strong>Dane Malenfant</strong></p>

      <dl class="publication-feature__details">
        <dt>Question</dt>
        <dd>How long can success-conditioned reusable structure remain valid when peer learning changes the focal agent's induced rewards and dynamics?</dd>

        <dt>Contribution</dt>
        <dd>I recast decentralized peer learning as an agent-centric continual-RL problem and define an invariant core of high-coverage abstract patterns in successful trajectories. A worst-case-tight stability theorem yields Ω(1/η) survival and conditional Θ(1/η) first-exit laws; registered 64-stream continual-control and cue-MNIST studies show that core erosion predicts failure and enables near-oracle intervention.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Reinforcing the World's Edge">
        <a href="https://arxiv.org/pdf/2603.06813">Paper</a>
        <a href="https://github.com/Carndaenmal/reinforcing-worlds-edge">Code</a>
        <a href="https://arxiv.org/abs/2603.06813">arXiv</a>
        <a href="https://arxiv.org/html/2603.06813">HTML</a>
        <a href="https://arxiv.org/abs/2603.06813">BibTeX</a>
      </nav>
      <div class="publication-copy-sources" hidden>
        <span data-copy-source="citation">Malenfant, D. (2026). Reinforcing the world's edge: A continual learning problem in the multi-agent-world boundary. arXiv preprint arXiv:2603.06813. https://doi.org/10.48550/arXiv.2603.06813</span>
        <pre data-copy-source="bibtex">@article{malenfant2026reinforcing,
  title={Reinforcing the World's Edge: A Continual Learning Problem in the Multi-Agent-World Boundary},
  author={Malenfant, Dane},
  journal={arXiv preprint arXiv:2603.06813},
  year={2026},
  doi={10.48550/arXiv.2603.06813},
  url={https://arxiv.org/abs/2603.06813}
}</pre>
        <span data-copy-source="doi">10.48550/arXiv.2603.06813</span>
      </div>
      </div>
      <figure class="publication-record-figure">
        <img
          src="/images/core_trigger_recovers_reward.png"
          class="publication-feature__image"
          alt="Mean reward comparison for core-triggered, oracle, random-matched, never-switch, and return-trigger control"
          data-figure-caption="Figure 2c. In the registered 64-stream continual-control confirmation, core-triggered control achieves mean reward 0.994, matching the oracle and outperforming random-matched (0.536), never-switch (0.460), and return-trigger (0.458) controls."
          width="1754"
          height="1170"
          loading="lazy"
        >
        <figcaption class="publication-record-caption">Figure 2c. In the registered 64-stream continual-control confirmation, core-triggered control achieves mean reward 0.994, matching the oracle and outperforming random-matched (0.536), never-switch (0.460), and return-trigger (0.458) controls.</figcaption>
      </figure>
    </article>
  </div>
</section>

<section class="publication-family publication-family--learning" id="learning" aria-labelledby="learning-title">
  <header class="publication-family__header" data-reveal>
    <div class="publication-family__summary">
      <p class="publication-family__eyebrow">Research programme · Ongoing</p>
      <h2 id="learning-title">Credit Assignment, Memory &amp; Compositional Learning</h2>
      <p>How can learning systems isolate, retain, and reuse the information that matters across long horizons or unseen combinations?</p>
    </div>
  </header>

  <div class="publication-family__papers">
    <article class="publication-feature" aria-labelledby="kv-streams-title" data-project-family="learning" data-reveal>
      <span class="publication-record-number" aria-hidden="true">04</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Preprint</span>
        <span class="status-badge status-badge--secondary">Revised v3</span>
      </div>
      <p class="publication-feature__eyebrow">arXiv v3 · Revised October 2026</p>
      <h3 id="kv-streams-title">KV-streams for Efficient Compaction in Agentic Reinforcement Learning</h3>
      <p class="publication-feature__authors">Emiliano Penaloza, <strong>Dane Malenfant</strong>, Dheeraj Vattikonda, Roger Creus Castanyer, Siddarth Venkatraman, Abhay Puri, Jonathan Light, Matthew James Sargent, Augustine N. Mavor-Parker, Massimo Caccia, Lucas Caccia, Glen Berseth, Esmeralda S. Whitammer, Alessandro Sordoni, Minseon Kim, Marc-Alexandre Côté, Laurent Charlin, and Guillaume Lajoie</p>

      <dl class="publication-feature__details">
        <dt>Question</dt>
        <dd>How can agentic language models compact increasingly long interaction traces without repeatedly prefilling the full context or losing information needed later?</dd>

        <dt>Contribution</dt>
        <dd>We introduce KV-streams, a plug-and-play mechanism that streams the KV cache across compaction events instead of flushing it. Across three compaction strategies, it delivers 2.6–5× wall-clock training speedups without evidence of performance loss, while the streamed cache can learn through reinforcement learning alone to act as recurrent state carrying information no longer present in context.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for KV-streams for Efficient Compaction in Agentic Reinforcement Learning">
        <a href="https://arxiv.org/pdf/2609.35750">Paper</a>
        <a href="https://arxiv.org/abs/2609.35750">arXiv</a>
        <a href="https://arxiv.org/html/2609.35750">HTML</a>
        <a href="https://doi.org/10.48550/arXiv.2609.35750">DOI</a>
      </nav>
      <div class="publication-copy-sources" hidden>
        <span data-copy-source="citation">Penaloza, E., Malenfant, D., Vattikonda, D., Creus Castanyer, R., Venkatraman, S., Puri, A., Light, J., Sargent, M. J., Mavor-Parker, A. N., Caccia, M., Caccia, L., Berseth, G., Whitammer, E. S., Sordoni, A., Kim, M., Côté, M.-A., Charlin, L., &amp; Lajoie, G. (2026). KV-streams for efficient compaction in agentic reinforcement learning. arXiv preprint arXiv:2609.35750. https://doi.org/10.48550/arXiv.2609.35750</span>
        <pre data-copy-source="bibtex">@article{penaloza2026kvstreams,
  title={KV-streams for Efficient Compaction in Agentic Reinforcement Learning},
  author={Penaloza, Emiliano and Malenfant, Dane and Vattikonda, Dheeraj and Creus Castanyer, Roger and Venkatraman, Siddarth and Puri, Abhay and Light, Jonathan and Sargent, Matthew James and Mavor-Parker, Augustine N. and Caccia, Massimo and Caccia, Lucas and Berseth, Glen and Whitammer, Esmeralda S. and Sordoni, Alessandro and Kim, Minseon and Côté, Marc-Alexandre and Charlin, Laurent and Lajoie, Guillaume},
  journal={arXiv preprint arXiv:2609.35750},
  year={2026},
  doi={10.48550/arXiv.2609.35750},
  url={https://arxiv.org/abs/2609.35750}
}</pre>
        <span data-copy-source="doi">10.48550/arXiv.2609.35750</span>
      </div>
      </div>
      <figure class="publication-record-figure">
        <img
          src="/images/kv-streams-actor-recall.png"
          class="publication-feature__image"
          alt="Five actor-name candidates and the actor recalled after context eviction"
          data-figure-caption="Detail from Figure 8B. After the assigned actor name leaves the visible context, the model must recover it from the candidates using information carried by retained KV-cache entries. This tests whether KV-streams trained on fruit assignments generalizes to actor names."
          width="498"
          height="150"
          loading="lazy"
        >
        <figcaption class="publication-record-caption">Detail from Figure 8B. After the assigned actor name leaves the visible context, the model must recover it from the candidates using information carried by retained KV-cache entries. This tests whether KV-streams trained on fruit assignments generalizes to actor names.</figcaption>
      </figure>
    </article>

    <article class="publication-feature" aria-labelledby="conspec-title" data-project-family="learning" data-reveal>
      <span class="publication-record-number" aria-hidden="true">05</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Published</span>
        <span class="status-badge status-badge--secondary">Code available</span>
      </div>
      <p class="publication-feature__eyebrow">NeurIPS 2023 · New Orleans, USA · December 2023</p>
      <h3 id="conspec-title">Contrastive Retrospection: honing in on critical steps for rapid learning and generalization in RL</h3>
      <p class="publication-feature__authors">Chen Sun, Wannan Yang, Thomas Jiralerspong, <strong>Dane Malenfant</strong>, Benjamin Alsbury-Nealy, Yoshua Bengio, and Blake Aaron Richards</p>

      <dl class="publication-feature__details">
        <dt>Question</dt>
        <dd>How can reinforcement-learning agents identify the few temporally distant decisions that determine eventual success?</dd>

        <dt>Contribution</dt>
        <dd>We introduce Contrastive Retrospection (ConSpec), a plug-in method that uses offline contrastive learning to discover interpretable prototypes of critical states and turn them into intrinsic rewards. ConSpec improves learning across diverse tasks and supports out-of-distribution generalization when sensory features change.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Contrastive Retrospection">
        <a href="https://proceedings.neurips.cc/paper_files/paper/2023/file/6357d6d068622c962391081d296bed69-Paper-Conference.pdf">Paper</a>
        <a href="https://github.com/sunchipsster1/ConSpec">Code</a>
        <a href="https://proceedings.neurips.cc/paper_files/paper/2023/hash/6357d6d068622c962391081d296bed69-Abstract-Conference.html">BibTeX</a>
      </nav>
      <div class="publication-copy-sources" hidden>
        <span data-copy-source="citation">Sun, C., Yang, W., Jiralerspong, T., Malenfant, D., Alsbury-Nealy, B., Bengio, Y., &amp; Richards, B. A. (2023). Contrastive retrospection: Honing in on critical steps for rapid learning and generalization in RL. Advances in Neural Information Processing Systems, 36. https://doi.org/10.52202/075280-1356</span>
        <pre data-copy-source="bibtex">@inproceedings{sun2023contrastive,
  title={Contrastive Retrospection: Honing in on Critical Steps for Rapid Learning and Generalization in RL},
  author={Sun, Chen and Yang, Wannan and Jiralerspong, Thomas and Malenfant, Dane and Alsbury-Nealy, Benjamin and Bengio, Yoshua and Richards, Blake Aaron},
  booktitle={Advances in Neural Information Processing Systems},
  volume={36},
  year={2023},
  doi={10.52202/075280-1356},
  url={https://proceedings.neurips.cc/paper_files/paper/2023/hash/6357d6d068622c962391081d296bed69-Abstract-Conference.html}
}</pre>
        <span data-copy-source="doi">10.52202/075280-1356</span>
      </div>
      </div>
      <figure class="publication-record-figure">
        <img
          src="/images/conspec.png"
          class="publication-feature__image"
          alt="Reward curves for ConSpec with PPO and three reinforcement-learning baselines"
          data-figure-caption="Figure 2b. Reward on the 3D OrangeTree task. ConSpec with PPO approaches the maximum reward, while PPO, SynthRs with PPO, and CURL with PPO remain substantially lower."
          width="802"
          height="546"
          loading="lazy"
        >
        <figcaption class="publication-record-caption">Figure 2b. Reward on the 3D OrangeTree task. ConSpec with PPO approaches the maximum reward, while PPO, SynthRs with PPO, and CURL with PPO remain substantially lower.</figcaption>
      </figure>
    </article>

    <article class="publication-feature" aria-labelledby="factored-flow-title" data-project-family="learning" data-reveal>
      <span class="publication-record-number" aria-hidden="true">06</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Spotlight</span>
        <span class="status-badge status-badge--secondary">Workshop paper</span>
      </div>
      <p class="publication-feature__eyebrow">FoGen @ ICML 2026 · Seoul, South Korea · July 2026</p>
      <h3 id="factored-flow-title">Compositional Flow Matching with Factored Velocity Fields</h3>
      <p class="publication-feature__authors">Avery Hee-Woon Ryoo, <strong>Dane Malenfant</strong>, Matthew G. Perich, and Guillaume Lajoie</p>

      <dl class="publication-feature__details">
        <dt>Question</dt>
        <dd>How can conditional generative models generalize to novel combinations of factors that were absent from training?</dd>

        <dt>Contribution</dt>
        <dd>We propose a factored conditional flow-matching architecture with a shared base velocity and factor-specific heads. It matches or outperforms a monolithic baseline on zero-shot combinations, substantially lowers held-out FID on the hardest Shapes3D splits, and supports adding a new factor without retraining existing components.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Compositional Flow Matching with Factored Velocity Fields">
        <a href="https://openreview.net/pdf?id=77sT6Xaji7">Paper</a>
        <a href="https://openreview.net/forum?id=77sT6Xaji7">OpenReview</a>
        <a href="https://openreview.net/forum?id=77sT6Xaji7">BibTeX</a>
      </nav>
      <div class="publication-copy-sources" hidden>
        <span data-copy-source="citation">Ryoo, A. H.-W., Malenfant, D., Perich, M. G., &amp; Lajoie, G. (2026). Compositional flow matching with factored velocity fields. 1st Workshop on Foundation Models (FoGen), ICML 2026.</span>
        <pre data-copy-source="bibtex">@inproceedings{ryoo2026compositional,
  title={Compositional Flow Matching with Factored Velocity Fields},
  author={Ryoo, Avery Hee-Woon and Malenfant, Dane and Perich, Matthew G. and Lajoie, Guillaume},
  booktitle={1st Workshop on Foundation Models (FoGen), ICML},
  year={2026},
  url={https://openreview.net/forum?id=77sT6Xaji7}
}</pre>
      </div>
      </div>
      <figure class="publication-record-figure">
        <img
          src="/images/ff.png"
          class="publication-feature__image"
          alt="Shared encoder-decoder architecture with factor-specific velocity heads"
          data-figure-caption="Figure 1. Factored velocity field for zero-shot compositional generalization. A shared encoder-decoder base velocity is augmented by factor-specific conditioned heads whose outputs are combined at the bottleneck."
          width="1157"
          height="1240"
          loading="lazy"
        >
        <figcaption class="publication-record-caption">Figure 1. Factored velocity field for zero-shot compositional generalization. A shared encoder-decoder base velocity is augmented by factor-specific conditioned heads whose outputs are combined at the bottleneck.</figcaption>
      </figure>
    </article>
  </div>
</section>

<section class="publication-family publication-family--society" id="society" aria-labelledby="society-title">
  <header class="publication-family__header" data-reveal>
    <div class="publication-family__summary">
      <p class="publication-family__eyebrow">Interdisciplinary programme</p>
      <h2 id="society-title">AI in Society &amp; Culture</h2>
      <p>How do technical systems interact with institutions, public policy, language, and the narratives through which people interpret causality?</p>
    </div>
  </header>

  <div class="publication-family__papers">
    <article class="publication-feature" aria-labelledby="nato-policy-title" data-project-family="society" data-reveal>
      <span class="publication-record-number" aria-hidden="true">07</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Workshop paper</span>
        <span class="status-badge status-badge--secondary">Poster available</span>
      </div>
      <p class="publication-feature__eyebrow">Harms and Risks of AI in the Military 2024 · Montréal, Canada · December 2024</p>
      <h3 id="nato-policy-title">Inconsistencies in Artificial Intelligence Strategy Alignment of NATO Member States</h3>
      <p class="publication-feature__authors">Itai Epstein, <strong>Dane Malenfant</strong>, Sara Parker, and Cella Wardrop</p>

      <dl class="publication-feature__details">
        <dt>Question</dt>
        <dd>How consistently have NATO member states publicly articulated policies for military uses of artificial intelligence?</dd>

        <dt>Contribution</dt>
        <dd>We build a comparative dataset from official national strategies and public statements. Although 88% of NATO members had a national AI strategy, only 34% had published military-specific AI policy, revealing a substantial transparency and alignment gap.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Inconsistencies in Artificial Intelligence Strategy Alignment of NATO Member States">
        <a href="https://openreview.net/pdf?id=apB72N0nxF">Paper</a>
        <a href="https://www.harms-risks-ai-military.org/posters/HRAIM_Inconsistencies_AI_Strategy_Alignment_NATO.pdf">Poster</a>
        <a href="https://openreview.net/forum?id=apB72N0nxF">BibTeX</a>
      </nav>
      <div class="publication-copy-sources" hidden>
        <span data-copy-source="citation">Epstein, I., Malenfant, D., Parker, S., &amp; Wardrop, C. (2024). Inconsistencies in artificial intelligence strategy alignment of NATO member states. Harms and Risks of AI in the Military.</span>
        <pre data-copy-source="bibtex">@inproceedings{epstein2024inconsistencies,
  title={Inconsistencies in Artificial Intelligence Strategy Alignment of NATO Member States},
  author={Epstein, Itai and Malenfant, Dane and Parker, Sara and Wardrop, Cella},
  booktitle={Harms and Risks of AI in the Military},
  year={2024},
  url={https://openreview.net/forum?id=apB72N0nxF}
}</pre>
      </div>
      </div>
      <figure class="publication-record-figure">
        <img
          src="/images/policy.png"
          class="publication-feature__image"
          alt="Stacked policy-strategy coverage bars for eleven NATO member states"
          data-figure-caption="Derived visualization of public national AI, digital, national security, military-AI, and cybersecurity strategies among the NATO members shown. The complete analysis covers all 32 members, finding national AI strategies for 28 members but military-AI-specific policies for only 11."
          width="742"
          height="514"
          loading="lazy"
        >
        <figcaption class="publication-record-caption">Derived visualization of public national AI, digital, national security, military-AI, and cybersecurity strategies among the NATO members shown. The complete analysis covers all 32 members, finding national AI strategies for 28 members but military-AI-specific policies for only 11.</figcaption>
      </figure>
    </article>

    <article class="publication-feature" aria-labelledby="causality-fiction-title" data-project-family="society" data-reveal>
      <span class="publication-record-number" aria-hidden="true">08</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Published</span>
      </div>
      <p class="publication-feature__eyebrow">Text2Story @ ECIR 2022 · Stavanger, Norway · April 2022</p>
      <h3 id="causality-fiction-title">Causality Mining in Fiction</h3>
      <p class="publication-feature__authors">Margaret Meehan, <strong>Dane Malenfant</strong>, and Andrew Piper</p>

      <dl class="publication-feature__details">
        <dt>Question</dt>
        <dd>Do causal-relation models developed on standard NLP benchmarks transfer reliably to literary fiction?</dd>

        <dt>Contribution</dt>
        <dd>We introduce a labeled dataset containing 548 positive causal event pairs from 141 contemporary literary passages, together with matched negative examples. Comparing feature-based and BERT models against SemEval data reveals linguistic and domain differences that complicate causal-relation extraction from fiction.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Causality Mining in Fiction">
        <a href="https://ceur-ws.org/Vol-3117/paper3.pdf">Paper</a>
        <a href="https://txtlab.org/2022/05/why-capturing-causal-reasoning-in-narrative/">Project</a>
        <a href="https://dblp.org/rec/conf/ecir/MalenfantP22">BibTeX</a>
      </nav>
      <div class="publication-copy-sources" hidden>
        <span data-copy-source="citation">Meehan, M., Malenfant, D., &amp; Piper, A. (2022). Causality mining in fiction. In Proceedings of the 5th Workshop on Narrative Extraction from Texts (Text2Story 2022) (pp. 25–34).</span>
        <pre data-copy-source="bibtex">@inproceedings{MalenfantP22,
  author={Meehan, Margaret and Malenfant, Dane and Piper, Andrew},
  title={Causality Mining in Fiction},
  booktitle={Proceedings of the 5th Workshop on Narrative Extraction from Texts (Text2Story 2022)},
  pages={25--34},
  year={2022},
  url={https://ceur-ws.org/Vol-3117/paper3.pdf}
}</pre>
      </div>
      </div>
      <figure class="publication-record-figure">
        <img
          src="/images/fiction.png"
          class="publication-feature__image"
          alt="Random Forest feature weights for literary and SemEval causal-relation data"
          data-figure-caption="Figure 2. Feature weights from Random Forest models trained on annotated literary and SemEval data. Semantic similarity is the strongest indicator of causal relations in both datasets, with verb-related features also contributing."
          width="1640"
          height="1448"
          loading="lazy"
        >
        <figcaption class="publication-record-caption">Figure 2. Feature weights from Random Forest models trained on annotated literary and SemEval data. Semantic similarity is the strongest indicator of causal relations in both datasets, with verb-related features also contributing.</figcaption>
      </figure>
    </article>
  </div>
</section>

<section class="publication-family" id="thesis" aria-labelledby="thesis-section-title">
  <header class="publication-family__header" data-reveal>
    <div class="publication-family__summary">
      <p class="publication-family__eyebrow">Graduate research · 2026</p>
      <h2 id="thesis-section-title">Master's Thesis</h2>
      <p>Cooperation, delayed reciprocity, and credit assignment in decentralized learning.</p>
    </div>
  </header>

  <div class="publication-family__papers">
    <article class="publication-feature publication-feature--text-only" aria-labelledby="hidden-gifts-thesis-title" data-reveal>
      <span class="publication-record-number" aria-hidden="true">09</span>
      <div class="publication-record-copy">
        <div class="publication-feature__status" aria-label="Publication type">
          <span class="status-badge">MSc thesis</span>
        </div>
        <p class="publication-feature__eyebrow">McGill University · School of Computer Science · 2026</p>
        <h3 id="hidden-gifts-thesis-title">The Challenge of Hidden Gifts in Multi-Agent Reinforcement Learning</h3>
        <p class="publication-feature__authors"><strong>Dane Malenfant</strong> · Supervisor: Blake Richards</p>

        <dl class="publication-feature__details">
          <dt>Question</dt>
          <dd>How can decentralized agents learn to help one another when the benefits of their actions are delayed and difficult to observe?</dd>

          <dt>Contribution</dt>
          <dd>My thesis develops the hidden-gifts framework and the Manitokan shared-key task to study implicit reciprocity. It shows how action history and a policy-gradient correction enable cooperative key-sharing using only local observations and trajectories, connecting the method to learning-aware agents, inverse reinforcement learning, and influence functions.</dd>
        </dl>

        <nav class="publication-feature__links" aria-label="Resources for The Challenge of Hidden Gifts MSc thesis">
          <a href="https://mcgill.scholaris.ca/items/38076df2-5012-4385-b46b-2b43d8739fa8">McGill repository</a>
          <a href="https://mcgill.scholaris.ca/bitstreams/fb0f496b-990f-42f6-9961-59e91a4ffc71/download">Thesis PDF</a>
          <a href="https://doi.org/10.82308/56247">DOI</a>
        </nav>
        <div class="publication-copy-sources" hidden>
          <span data-copy-source="citation">Malenfant, D. (2026). The challenge of hidden gifts in multi-agent reinforcement learning [Master's thesis, McGill University]. https://doi.org/10.82308/56247</span>
          <pre data-copy-source="bibtex">@mastersthesis{malenfant2026hiddengiftsthesis,
  title={The Challenge of Hidden Gifts in Multi-Agent Reinforcement Learning},
  author={Malenfant, Dane},
  school={McGill University},
  type={Master of Science thesis},
  year={2026},
  doi={10.82308/56247},
  url={https://mcgill.scholaris.ca/items/38076df2-5012-4385-b46b-2b43d8739fa8}
}</pre>
          <span data-copy-source="doi">10.82308/56247</span>
        </div>
      </div>
    </article>
  </div>
</section>
