---
layout: page
permalink: /publications/index.html
title: Publications
description: "Research publications by Dane Malenfant on agentic and multi-agent reinforcement learning, reciprocity, memory, continual learning, generative modelling, and AI governance."
last_modified_at: 2026-12-17
---

<nav class="section-nav" aria-label="Research programmes">
  <div class="section-nav__scroll">
    <a href="#reciprocity">Reciprocity</a>
    <a href="#learning">Learning</a>
    <a href="#society">Society</a>
    <a href="#thesis">Thesis</a>
  </div>
</nav>

<section class="publication-family publication-family--reciprocity" id="reciprocity" aria-labelledby="reciprocity-title">
  <header class="publication-family__header" data-reveal>
    <div class="publication-family__summary">
      <p class="publication-family__eyebrow">Research programme · Ongoing</p>
      <h2 id="reciprocity-title">Reciprocity &amp; Multi-Agent Learning</h2>
      <p>How do agents learn to cooperate when they can’t see who helped them?</p>
    </div>
  </header>

  <div class="publication-family__papers">
    <article class="publication-feature" aria-labelledby="hidden-gifts-title" data-project-family="reciprocity" data-reveal>
      <span class="publication-record-number" aria-hidden="true">01</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Accepted</span>
      </div>
      <p class="publication-feature__eyebrow">RLC · Montréal · August 2026</p>
      <h3 id="hidden-gifts-title">The Challenge of Hidden Gifts in Multi-Agent Reinforcement Learning</h3>
      <p class="publication-feature__authors"><strong>Dane Malenfant</strong> and Blake Aaron Richards</p>

      <dl class="publication-feature__details">
        <dt>Key finding</dt>
        <dd>Agents learned to leave a shared key for the next player more reliably when we adjusted the policy gradient to account for how other agents learn.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for The Challenge of Hidden Gifts">
        <a href="https://rlj.org/papers/malenfant2026the">Paper</a>
        <a href="https://github.com/sfw3r43gegya/Manitokan">Code</a>
        <a href="https://arxiv.org/abs/2505.20579">arXiv</a>
      </nav>
      <details class="publication-method">
        <summary>Research details</summary>
        <p>In our gridworld, agents cannot observe how their help pays off. Several multi-agent reinforcement learning algorithms failed to earn the team reward. Our correction reduced the variance in collective success across training.</p>
      </details>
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
        <span class="status-badge">Accepted · ICLR 2027</span>
      </div>
      <p class="publication-feature__eyebrow">AI4GOOD @ NeurIPS 2026 (oral) · Social Simulation with LLMs @ COLM 2026 · arXiv v7, September 2026</p>
      <h3 id="moral-hazard-title">Moral Hazard in Multi-Agent Language Models</h3>
      <p class="publication-feature__authors"><strong>Dane Malenfant</strong></p>

      <dl class="publication-feature__details">
        <dt>Key finding</dt>
        <dd>A team can succeed without anyone checking for a hidden hazard. The Dialogue Moral Hazard Game reveals whether agents paid for information, shared it and acted on it.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Moral Hazard in Multi-Agent Language Models">
        <a href="/blogs/dialogue-moral-hazard/">Interactive blog</a>
        <a href="https://arxiv.org/pdf/2607.23982">Paper</a>
        <a href="https://github.com/Carndaenmal/dialogue-moral-hazard-game">Code</a>
        <a href="https://arxiv.org/abs/2607.23982">arXiv</a>
        <a href="https://arxiv.org/html/2607.23982">HTML</a>
      </nav>
      <details class="publication-method">
        <summary>Research details</summary>
        <p>I evaluated fourteen open-weight and four frontier models. I also developed CREDIT, a prompt optimizer that compares outcomes under different hidden conditions to reward actions that causally help the team. It preserved the use of queries as the information available to agents changed.</p>
      </details>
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
        <span class="status-badge">Accepted · ICLR 2027</span>
      </div>
      <p class="publication-feature__eyebrow">Continual World Models Workshop @ NeurIPS 2026 · World Modeling Workshop 2026 · arXiv v3, September 2026</p>
      <h3 id="worlds-edge-title">Reinforcing the World's Edge: A Continual Learning Problem in the Multi-Agent-World Boundary</h3>
      <p class="publication-feature__authors"><strong>Dane Malenfant</strong></p>

      <dl class="publication-feature__details">
        <dt>Key finding</dt>
        <dd>As other agents learn, a strategy that once worked can fail. Tracking when familiar patterns disappear from successful runs helped predict failure and showed when to intervene.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Reinforcing the World's Edge">
        <a href="https://arxiv.org/pdf/2603.06813">Paper</a>
        <a href="https://github.com/Carndaenmal/reinforcing-worlds-edge">Code</a>
        <a href="https://arxiv.org/abs/2603.06813">arXiv</a>
        <a href="https://arxiv.org/html/2603.06813">HTML</a>
      </nav>
      <details class="publication-method">
        <summary>Research details</summary>
        <p>I model peer learning as a continual reinforcement learning problem. I identify a core of patterns shared by successful trajectories and derive a tight worst-case survival bound of Ω(1/η) and a conditional first-exit time of Θ(1/η). In registered 64-stream studies of continual control and cue-MNIST, acting when the core eroded yielded near-oracle performance.</p>
      </details>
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
      <p>How can learning systems remember what mattered and reuse it in new situations?</p>
    </div>
  </header>

  <div class="publication-family__papers">
    <article class="publication-feature" aria-labelledby="kv-streams-title" data-project-family="learning" data-reveal>
      <span class="publication-record-number" aria-hidden="true">04</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Accepted · ICLR 2027</span>
      </div>
      <p class="publication-feature__eyebrow">arXiv v3 · October 2026</p>
      <h3 id="kv-streams-title">KV-streams for Efficient Compaction in Agentic Reinforcement Learning</h3>
      <p class="publication-feature__authors">Emiliano Penaloza, <strong>Dane Malenfant</strong>, Dheeraj Vattikonda, Roger Creus Castanyer, Siddarth Venkatraman, Abhay Puri, Jonathan Light, Matthew James Sargent, Augustine N. Mavor-Parker, Massimo Caccia, Lucas Caccia, Glen Berseth, Esmeralda S. Whitammer, Alessandro Sordoni, Minseon Kim, Marc-Alexandre Côté, Laurent Charlin, and Guillaume Lajoie</p>

      <dl class="publication-feature__details">
        <dt>Key finding</dt>
        <dd>Keeping the key–value cache when a model shortens its context made training 2.6–5× faster across three compaction strategies. We found no evidence of a drop in performance.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for KV-streams for Efficient Compaction in Agentic Reinforcement Learning">
        <a href="https://arxiv.org/pdf/2609.35750">Paper</a>
        <a href="https://arxiv.org/abs/2609.35750">arXiv</a>
        <a href="https://arxiv.org/html/2609.35750">HTML</a>
        <a href="https://doi.org/10.48550/arXiv.2609.35750">DOI</a>
      </nav>
      <details class="publication-method">
        <summary>Research details</summary>
        <p>KV-streams carries the cache across compaction steps so the model can avoid processing the full history again. Through reinforcement learning alone, the model can learn to use the cache as recurrent memory for information that has left its visible context.</p>
      </details>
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
      </div>
      <p class="publication-feature__eyebrow">NeurIPS · New Orleans · December 2023</p>
      <h3 id="conspec-title">Contrastive Retrospection: honing in on critical steps for rapid learning and generalization in RL</h3>
      <p class="publication-feature__authors">Chen Sun, Wannan Yang, Thomas Jiralerspong, <strong>Dane Malenfant</strong>, Benjamin Alsbury-Nealy, Yoshua Bengio, and Blake Aaron Richards</p>

      <dl class="publication-feature__details">
        <dt>Key finding</dt>
        <dd>Rewarding agents for reaching states that predict later success improved learning across tasks and helped them generalize when sensory inputs changed.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Contrastive Retrospection">
        <a href="https://proceedings.neurips.cc/paper_files/paper/2023/file/6357d6d068622c962391081d296bed69-Paper-Conference.pdf">Paper</a>
        <a href="https://github.com/sunchipsster1/ConSpec">Code</a>
        <a class="publication-citation-link" href="https://proceedings.neurips.cc/paper_files/paper/2023/hash/6357d6d068622c962391081d296bed69-Abstract-Conference.html">NeurIPS proceedings</a>
      </nav>
      <details class="publication-method">
        <summary>Research details</summary>
        <p>Contrastive Retrospection (ConSpec) uses offline contrastive learning to identify prototypes of critical states. It turns those prototypes into intrinsic rewards, giving agents feedback about decisions long before the task ends.</p>
      </details>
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
      </div>
      <p class="publication-feature__eyebrow">FoGen workshop @ ICML · Seoul · July 2026</p>
      <h3 id="factored-flow-title">Compositional Flow Matching with Factored Velocity Fields</h3>
      <p class="publication-feature__authors">Avery Hee-Woon Ryoo, <strong>Dane Malenfant</strong>, Matthew G. Perich, and Guillaume Lajoie</p>

      <dl class="publication-feature__details">
        <dt>Key finding</dt>
        <dd>Our model matched or outperformed a single network on combinations it had never seen. We could add a new factor without retraining the existing components.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Compositional Flow Matching with Factored Velocity Fields">
        <a href="https://openreview.net/pdf?id=77sT6Xaji7">Paper</a>
        <a href="https://openreview.net/forum?id=77sT6Xaji7">OpenReview</a>
      </nav>
      <details class="publication-method">
        <summary>Research details</summary>
        <p>The conditional flow-matching model combines a shared base velocity with a separate prediction head for each factor. It substantially reduced Fréchet Inception Distance (FID) on the hardest held-out combinations in Shapes3D.</p>
      </details>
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
      <p>How do governments describe AI policy, and how do models read cause and effect in fiction?</p>
    </div>
  </header>

  <div class="publication-family__papers">
    <article class="publication-feature" aria-labelledby="nato-policy-title" data-project-family="society" data-reveal>
      <span class="publication-record-number" aria-hidden="true">07</span>
      <div class="publication-record-copy">
      <div class="publication-feature__status" aria-label="Publication status">
        <span class="status-badge">Workshop paper</span>
      </div>
      <p class="publication-feature__eyebrow">Harms and Risks of AI in the Military · Montréal · December 2024</p>
      <h3 id="nato-policy-title">Inconsistencies in Artificial Intelligence Strategy Alignment of NATO Member States</h3>
      <p class="publication-feature__authors">Itai Epstein, <strong>Dane Malenfant</strong>, Sara Parker, and Cella Wardrop</p>

      <dl class="publication-feature__details">
        <dt>Key finding</dt>
        <dd>Of the 32 NATO members we studied, 28 (88%) had a national AI strategy. Only 11 (34%) had published an AI policy specifically for military use.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Inconsistencies in Artificial Intelligence Strategy Alignment of NATO Member States">
        <a href="https://openreview.net/pdf?id=apB72N0nxF">Paper</a>
        <a href="https://www.harms-risks-ai-military.org/posters/HRAIM_Inconsistencies_AI_Strategy_Alignment_NATO.pdf">Poster</a>
        <a class="publication-citation-link" href="https://openreview.net/forum?id=apB72N0nxF">OpenReview</a>
      </nav>
      <details class="publication-method">
        <summary>Research details</summary>
        <p>We compared official national strategies and public statements across member states. The dataset records which policies governments made public, including those covering digital strategy, security and defence.</p>
      </details>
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
      <p class="publication-feature__eyebrow">Text2Story @ ECIR · Stavanger · April 2022</p>
      <h3 id="causality-fiction-title">Causality Mining in Fiction</h3>
      <p class="publication-feature__authors">Margaret Meehan, <strong>Dane Malenfant</strong>, and Andrew Piper</p>

      <dl class="publication-feature__details">
        <dt>Key finding</dt>
        <dd>The language of cause and effect differs between fiction and benchmark texts. In both datasets, our random forest model relied most on semantic similarity to identify causal links.</dd>
      </dl>

      <nav class="publication-feature__links" aria-label="Resources for Causality Mining in Fiction">
        <a href="https://ceur-ws.org/Vol-3117/paper3.pdf">Paper</a>
        <a href="https://txtlab.org/2022/05/why-capturing-causal-reasoning-in-narrative/">Project</a>
        <a class="publication-citation-link" href="https://dblp.org/rec/conf/ecir/MalenfantP22">DBLP</a>
      </nav>
      <details class="publication-method">
        <summary>Research details</summary>
        <p>We annotated 548 causal event pairs from 141 passages of contemporary fiction and matched them with negative examples. We then compared feature-based models and BERT on the literary examples and the SemEval benchmark.</p>
      </details>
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
      <p class="publication-family__eyebrow">Graduate research</p>
      <h2 id="thesis-section-title">Master's Thesis</h2>
      <p>How can an agent learn that a small action today helped another agent succeed later?</p>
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
          <dt>Contribution</dt>
          <dd>My thesis introduces Manitokan, a task where agents share one key. Using only their own observations and action histories, agents learned to leave the key for others after opening their own doors.</dd>
        </dl>

        <nav class="publication-feature__links" aria-label="Resources for The Challenge of Hidden Gifts MSc thesis">
          <a href="https://mcgill.scholaris.ca/items/38076df2-5012-4385-b46b-2b43d8739fa8">McGill repository</a>
          <a href="https://mcgill.scholaris.ca/bitstreams/fb0f496b-990f-42f6-9961-59e91a4ffc71/download">Thesis PDF</a>
          <a href="https://doi.org/10.82308/56247">DOI</a>
        </nav>
        <details class="publication-method">
          <summary>Research details</summary>
          <p>I show how a policy-gradient correction enables implicit reciprocity even when the agent leaving the key cannot see who benefits. I connect the correction to learning-aware agents, inverse reinforcement learning and influence functions.</p>
        </details>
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
