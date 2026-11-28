---
layout: single
permalink: /
title: ""
excerpt: "Aleksandar Slavov, independent AI researcher. Research on foundation models, attention mechanisms, AI agents, and video world models."
author_profile: false
redirect_from:
  - /about/
  - /about.html
---

<style>
#main .page { width: 100%; float: none; padding: 0; }
.page__content { font-size: .95rem; line-height: 1.65; }
.section-heading { font-size: 1.32rem; letter-spacing: .01em; font-weight: 700; margin: 1.4em 0 .6em; display: flex; align-items: center; gap: .5rem; border-bottom: 0; padding-bottom: 0; }
.section-heading::after { content: ""; flex: 1; height: 1px; background: linear-gradient(90deg, rgba(17,134,89,.35), rgba(17,134,89,0)); }
.page__content a { color: #118659; text-decoration: none; }
.page__content a:hover, .page__content a:focus { text-decoration: underline; }
.hero-title { margin: 0 0 .25rem; }
.hero-subtitle { color: #6c7380; font-size: .98rem; font-weight: 600; margin: -.25rem 0 .9rem; }
.about-photo { float: right; width: clamp(220px,32vw,300px); max-width: 300px; height: auto; margin: 6px 0 12px 22px; border-radius: 10px; box-shadow: 0 10px 24px rgba(0,0,0,.12); }
.quick-links { margin: .4em 0 1em; font-size: .92rem; text-align: center; }
.quick-links .divider { color: #b0b7c3; margin: 0 .35em; }
.news-box { max-height: 260px; overflow-y: auto; padding: 2px 0; margin-bottom: 18px; }
.news-box ul { list-style: disc; padding-left: 1.5rem; margin: .75rem 0; }
.news-hint { text-align: right; font-size: .82rem; color: #9aa3b5; margin: -6px 0 6px; }
.pub-title { font-size: 1.08rem; font-weight: 700; }
.pub-list, .entry-list { list-style: none; padding: 0; margin: 0; }
.pub-item { padding: 0 0 1rem; margin: 0 0 1rem; border-bottom: 1px solid #e3ece6; }
.pub-item:last-child { border-bottom: 0; }
.entry { padding: .75rem 0; }
.entry__meta { font-size: .88rem; color: #6c7380; margin-bottom: .25rem; }
.entry__title { font-weight: 700; }
.entry__details { margin: .2rem 0 .1rem; }
.achievement-list { display: grid; gap: .9rem; margin: 0 0 1.3rem; }
.achievement-card { background: linear-gradient(135deg,#fbfdfc 0%,#f0f7f3 100%); border: 1px solid #d3e8db; border-radius: 12px; box-shadow: 0 8px 18px rgba(0,0,0,.06); padding: .95rem 1rem; }
.achievement__meta { font-size: .8rem; color: #6c7380; letter-spacing: .04em; text-transform: uppercase; margin-bottom: .28rem; }
.achievement__title { font-size: 1rem; font-weight: 700; }
.achievement-card p { margin: .32rem 0 0; }
.talk-meta { color: #6c7380; font-size: .88rem; }
@media (max-width:700px) { .about-photo { float: none; display:block; margin:8px auto 16px; } }
</style>

<h1 class="hero-title">Aleksandar Slavov</h1>
<div class="hero-subtitle">Independent AI Researcher</div>
<img src="{{ '/images/portrait.png' | relative_url }}" alt="Aleksandar Slavov" class="about-photo">

<p>I am a high school student at <strong>Baba Tonka High School of Mathematics and Informatics</strong> in Ruse, Bulgaria, and an independent AI researcher. My research focuses on the architecture, behavior, and evaluation of foundation models. I represented Bulgaria at the International Olympiad in Artificial Intelligence (IOAI) in Beijing in 2025 and Astana in 2026.</p>

<p>My recent work includes research on tool allocation in foundation-model agents and physical surprise in video world models. Both papers were accepted at NeurIPS 2026 workshops. I also work on attention mechanisms for language models and the interpretability of instruction-following behavior.</p>

<p>I am interested in <strong>Machine Learning (ML)</strong>, <strong>Natural Language Processing (NLP)</strong>, and <strong>AI Safety</strong>. I am particularly interested in designing and understanding better LLM architectures, LLM agents, and world models.</p>

<div class="quick-links"><a href="{{ '/assets/Aleksandar-Slavov-CV.pdf' | relative_url }}">CV</a><span class="divider">|</span><a href="mailto:slavov2009@outlook.com">Email</a><span class="divider">|</span><a href="https://github.com/Slavov88">Github</a></div>

<h2 class="section-heading" id="news">News</h2>
<div class="news-hint">scroll ↓</div><div class="news-box"><ul>
<li><strong>Nov.2026</strong>: Our paper <a href="https://arxiv.org/abs/2611.01815">When Does Latent Prediction Error Support Physical Surprise Claims in Video World Models?</a> is available on arXiv. <a href="https://3-ml.github.io/jepa-surprise/">Project page</a>.</li>
<li><strong>Oct.2026</strong>: My paper <a href="https://iab-agents.github.io/accepted-papers/">Availability Is Not Utilization: Trace-Based Evaluation of Tool Allocation in Foundation-Model Agents</a> was accepted to the IAB Workshop at NeurIPS 2026.</li>
<li><strong>Aug.2026</strong>: Represented Bulgaria at IOAI 2026 in Astana and received an <strong>Honorable Mention</strong>.</li>
<li><strong>2026</strong>: Placed first nationally in the National Artificial Intelligence Competition.</li>
<li><strong>2025</strong>: Represented Bulgaria at IOAI 2025 in Beijing and received an <strong>Honorable Mention</strong>.</li>
<li><strong>2024, 2026</strong>: Received the CompSysTech Crystal Prize in both years.</li>
<li><strong>Nov.2026</strong>: New blog post <a href="{{ '/blog/thinkcompute/' | relative_url }}">Giving an AI Agent Tools Is Not Enough</a>, on tool allocation and verified reasoning in foundation-model agents.</li>
</ul></div>

<h2 class="section-heading" id="publications">Publications</h2>
<ol class="pub-list">
<li class="pub-item"><span class="pub-title">Availability Is Not Utilization: Trace-Based Evaluation of Tool Allocation in Foundation-Model Agents</span><br><strong>Aleksandar Slavov</strong>. 2026.<br><em>IAB Workshop, NeurIPS 2026</em>.<br><a href="https://iab-agents.github.io/accepted-papers/">workshop</a></li>
<li class="pub-item"><span class="pub-title">When Does Latent Prediction Error Support Physical Surprise Claims in Video World Models?</span><br>Anton I. Hristov<sup>*</sup>, <strong>Aleksandar Slavov<sup>*</sup></strong>, Vasil Vasilev<sup>*</sup>. 2026.<br><em>World Models in Physical AI Workshop, NeurIPS 2026</em>.<br><a href="https://arxiv.org/abs/2611.01815">arXiv</a> | <a href="https://3-ml.github.io/jepa-surprise/">project page</a> | <a href="https://github.com/3-ml/jepa-surprise">code</a> | <a href="https://huggingface.co/papers/2611.01815">Hugging Face</a></li>
<li class="pub-item"><span class="pub-title">Authority Firewall: A Latent-Space Defense Against Prompt Injection and Agent Hijacking</span><br><strong>Aleksandar Slavov</strong> and Cynthia Lambov. 2026.<br><em>SafeAI Workshop, UAI 2026</em>.<br><a href="https://openreview.net/forum?id=VC47GBzgeO">OpenReview</a> | <a href="{{ '/assets/authority-firewall-paper.pdf' | relative_url }}">PDF</a></li>
<li class="pub-item"><span class="pub-title">Authority Firewall: Latent Instruction-Hierarchy Monitoring for Safe Personalized Agents</span><br><strong>Aleksandar L. Slavov</strong> and Cynthia Lambov. 2026.<br><em>PILA Workshop, KDD 2026</em>.<br><a href="https://pila26-workshop.github.io/accepted_papers.csv">workshop</a></li>
</ol>
<p><sup>*</sup> Equal contribution.</p>

<h2 class="section-heading" id="blog">Blog</h2>
<ol class="pub-list">
{%- for post in site.data.blog %}
  <li class="pub-item">
    <a class="pub-title" href="{{ post.url | relative_url }}">{{ post.title }}</a><br>
    {{ post.date }} · {{ post.read_time }}<br>
    {{ post.teaser }}
    {%- if post.links %}<br>
    {% for link in post.links %}<a href="{{ link.url }}">{{ link.label }}</a>{% unless forloop.last %} | {% endunless %}{% endfor %}
    {%- endif %}
  </li>
{%- endfor %}
</ol>

<h2 class="section-heading" id="experience">Experience</h2>
<ul class="entry-list"><li class="entry"><div class="entry__meta">Apr 2026 - Jun 2026 · Bulgaria</div><div class="entry__title">Software and Data Engineering, JEDI Coders</div></li>
<li class="entry"><div class="entry__meta">2024 - Present · Ruse, Bulgaria</div><div class="entry__title">Independent AI Researcher</div></li></ul>

<h2 class="section-heading" id="achievements">Achievements</h2>
<div class="achievement-list"><article class="achievement-card"><div class="achievement__meta">Aug 2026 · IOAI 2026</div><div class="achievement__title">International Olympiad in Artificial Intelligence</div><p>Represented Bulgaria in Astana and received an <strong>Honorable Mention</strong>.</p></article>
<article class="achievement-card"><div class="achievement__meta">2026 · National Artificial Intelligence Competition</div><div class="achievement__title">First Place</div><p>Placed <strong>first nationally</strong> in the National Artificial Intelligence Competition.</p></article>
<article class="achievement-card"><div class="achievement__meta">2025–2026 · Bulgarian National AI Team</div><div class="achievement__title">Two IOAI Honorable Mentions</div><p>Represented Bulgaria in Beijing in 2025 and Astana in 2026.</p></article>
<article class="achievement-card"><div class="achievement__meta">2024 and 2026 · CompSysTech</div><div class="achievement__title">Crystal Prize</div><p>Received the Crystal Prize for research and applied intelligent systems in both years.</p></article></div>

<h2 class="section-heading" id="talks">Selected Invited Talks</h2>
<p>No invited talks are listed.</p>
