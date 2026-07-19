---
layout: home
permalink: /
description: "Lorenzo Ravizzoni is an applied microeconomist and Economics PhD candidate at Duke University, working on the economics of education, development, and political economy."
redirect_from:
  - /about/
  - /about.html
---

<h1 class="hero__name">Lorenzo Ravizzoni</h1>

<p class="hero__meta">Applied microeconomist &middot; PhD candidate in Economics, <a href="https://econ.duke.edu/">Duke University</a></p>

<p class="hero__lead">I work at the intersection of economics and public policy. My research pairs reduced-form causal evidence with structural modelling &mdash; often drawing on behavioural science &mdash; to understand real-world problems in education, development, and political economy.</p>

<section class="home-section" aria-labelledby="research-areas">
  <h2 class="section-label" id="research-areas"><span class="section-label__index" aria-hidden="true">01</span> Research areas</h2>
  <ul class="field-tags">
    <li class="field-tag">Economics of Education</li>
    <li class="field-tag">Economics of Parenting</li>
    <li class="field-tag">Development Economics</li>
    <li class="field-tag">Political Economy</li>
    <li class="field-tag">Culture, Religion &amp; Norms</li>
  </ul>
</section>

<section class="home-section" aria-labelledby="contact">
  <h2 class="section-label" id="contact"><span class="section-label__index" aria-hidden="true">02</span> Contact</h2>
  <ul class="hero__contact">
    {% if site.author.email %}<li><a href="mailto:{{ site.author.email }}">Email</a></li>{% endif %}
    {% if site.author.googlescholar %}<li><a href="{{ site.author.googlescholar }}">Google&nbsp;Scholar</a></li>{% endif %}
    {% if site.author.orcid %}<li><a href="{{ site.author.orcid }}">ORCID</a></li>{% endif %}
    {% if site.author.github %}<li><a href="https://github.com/{{ site.author.github }}">GitHub</a></li>{% endif %}
    {% if site.author.linkedin %}<li><a href="https://www.linkedin.com/in/{{ site.author.linkedin }}">LinkedIn</a></li>{% endif %}
    <li><a href="{{ '/cv/' | relative_url }}">CV</a></li>
  </ul>
</section>
