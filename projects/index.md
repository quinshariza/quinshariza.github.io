---
layout: default
title: Projects
permalink: /projects/
---

<section class="page-hero">
  <div class="container narrow">
    <div class="eyebrow">PROJECTS</div>
    <h1>From ideas to working systems.</h1>
    <p class="lead">
      A selection of research, software, electronics, and embedded-system
      projects. The focus is on the process as much as the final result.
    </p>
  </div>
</section>

<section class="section">
  <div class="container">
    <div class="project-grid project-grid-wide">
      {% for project in site.data.projects %}
        {% include project-card.html project=project %}
      {% endfor %}
    </div>
  </div>
</section>
