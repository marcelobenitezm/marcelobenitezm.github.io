---
layout: home
ref: home
permalink: /en/
description: Industrial Engineer and Master in Operations Management (University of Chile). I bring together operations research, analytics and strategy.
---
<section class="hero{% if site.author.photo and site.author.photo != "" %} has-photo{% endif %}">
  {% include portrait.html %}
  <div class="hero-text">
    <h1>Marcelo Benítez Márquez</h1>
    <p class="lead">Industrial Engineer and Master in Operations Management, University of Chile.</p>
    <p>I bring together operations research, analytics and strategy: I structure complex problems, model them with data and turn the results into concrete decisions.</p>
    <p class="motto">Solve · Lead · Teach</p>
    <ul class="facts">
      <li>5 projects across 4 industries</li>
      <li>Outstanding Teaching Assistant Award 2025</li>
      <li>Exchange at the University of Geneva</li>
    </ul>
    <div class="actions">
      <a class="button" href="{{ '/en/contact/' | relative_url }}">Contact</a>
      <a class="button secondary" href="https://www.linkedin.com/in/{{ site.author.linkedin }}/">LinkedIn</a>
      {% include cv-button.html %}
    </div>
  </div>
</section>

<ul class="pillars">
  <li class="card">
    <h2>Solve</h2>
    <p>Consulting projects in logistics, transportation, strategy and workforce management across aquaculture, mining, construction and retail.</p>
    <p><a href="{{ '/en/projects/' | relative_url }}">See projects</a></p>
  </li>
  <li class="card">
    <h2>Research</h2>
    <p>Thesis on Bayesian inventory estimation under imperfect records in the Chilean Ministry of Health's Food Programs.</p>
    <p><a href="{{ '/en/research/' | relative_url }}">See research</a></p>
  </li>
  <li class="card">
    <h2>Lead and teach</h2>
    <p>Outstanding Teaching Assistant Award 2025 and co-founder of the Beauchef Consulting Club.</p>
    <p><a href="{{ '/en/teaching-and-leadership/' | relative_url }}">See teaching and leadership</a></p>
  </li>
</ul>
