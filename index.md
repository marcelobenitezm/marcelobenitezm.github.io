---
layout: home
ref: home
permalink: /
description: Ingeniero Civil Industrial y Magíster en Gestión de Operaciones (Universidad de Chile). Uno la investigación de operaciones y el analytics con la estrategia.
---
{% comment %}[COMPLETAR: foto profesional: definir author.photo en _config.yml]{% endcomment %}
<section class="hero{% if site.author.photo and site.author.photo != "" %} has-photo{% endif %}">
  {% include portrait.html %}
  <div class="hero-text">
    <h1>Marcelo Benítez Márquez</h1>
    <p class="lead">Ingeniero Civil Industrial y Magíster en Gestión de Operaciones, Universidad de Chile.</p>
    <p>Uno la investigación de operaciones y el analytics con la estrategia: estructuro problemas complejos, los modelo con datos y traduzco los resultados en decisiones concretas.</p>
    <p class="motto">Resolver · Liderar · Enseñar</p>
    <ul class="facts">
      <li>5 proyectos en 4 industrias</li>
      <li>Premio Ayudante Docente Destacado 2025</li>
      <li>Intercambio en la Universidad de Ginebra</li>
    </ul>
    <div class="actions">
      <a class="button" href="{{ '/contacto/' | relative_url }}">Contacto</a>
      <a class="button secondary" href="https://www.linkedin.com/in/{{ site.author.linkedin }}/">LinkedIn</a>
      {% include cv-button.html %}
    </div>
  </div>
</section>

<ul class="pillars">
  <li class="card">
    <h2>Resolver</h2>
    <p>Proyectos de consultoría en logística, transporte, estrategia y gestión de personas en los sectores acuícola, minero, construcción y retail.</p>
    <p><a href="{{ '/proyectos/' | relative_url }}">Ver proyectos</a></p>
  </li>
  <li class="card">
    <h2>Investigar</h2>
    <p>Tesis sobre estimación bayesiana de inventario bajo registros imperfectos en los Programas Alimentarios del Ministerio de Salud.</p>
    <p><a href="{{ '/investigacion/' | relative_url }}">Ver investigación</a></p>
  </li>
  <li class="card">
    <h2>Liderar y enseñar</h2>
    <p>Premio Ayudante Docente Destacado 2025 y cofundador del Beauchef Consulting Club.</p>
    <p><a href="{{ '/docencia-y-liderazgo/' | relative_url }}">Ver docencia y liderazgo</a></p>
  </li>
</ul>
