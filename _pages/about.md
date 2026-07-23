---
layout: home
permalink: /
description: "Lorenzo Ravizzoni is an applied microeconomist and Economics PhD candidate at Duke University, working on the economics of education, parenting, development and norms."
redirect_from:
  - /about/
  - /about.html
---

<h1 class="hero__name">Lorenzo Ravizzoni</h1>

<p class="hero__meta">Applied microeconomist &middot; PhD candidate in Economics, <a href="https://econ.duke.edu/">Duke University</a></p>

<p class="hero__lead">I work at the intersection of economics and public policy to understand and tackle real-world problems. My research pairs reduced-form causal evidence with structural modelling &mdash; often drawing on behavioural science &mdash; and utilizes both administrative data and field work.

<section class="home-section" aria-labelledby="research-areas">
  <h2 class="section-label" id="research-areas">Research areas</h2>
  <ul class="field-tags">
    <li class="field-tag">Economics of Education</li>
    <li class="field-tag">Economics of Parenting</li>
    <li class="field-tag">Family Economics</li>
    <li class="field-tag">Development Economics</li>
    <li class="field-tag">Cultural &amp; Social Norms</li>
  </ul>
</section>

<section class="home-section" aria-labelledby="contact">
  <h2 class="section-label" id="contact">Contact</h2>
  <ul class="hero__contact">
    {% if site.author.email %}<li><a href="mailto:{{ site.author.email }}">Email</a></li>{% endif %}
    {% if site.author.googlescholar %}<li><a href="{{ site.author.googlescholar }}">Google&nbsp;Scholar</a></li>{% endif %}
    {% if site.author.orcid %}<li><a href="{{ site.author.orcid }}">ORCID</a></li>{% endif %}
    {% if site.author.github %}<li><a href="https://github.com/{{ site.author.github }}">GitHub</a></li>{% endif %}
    {% if site.author.linkedin %}<li><a href="https://www.linkedin.com/in/{{ site.author.linkedin }}">LinkedIn</a></li>{% endif %}
    <li><a href="{{ '/cv/' | relative_url }}">CV</a></li>
  </ul>
</section>
