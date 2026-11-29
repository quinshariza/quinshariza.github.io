---
layout: default
title: Home
description: "Academic, research, and engineering portfolio of Quinsha Masyitha Riza."
---

<section class="hero">
  <div class="container hero-grid">
    <div>
      <div class="eyebrow">HIGH SCHOOL STUDENT · RESEARCHER · BUILDER</div>
      <h1>Building things,<br><span>asking why.</span></h1>
      <p class="hero-lead">
        I am Quinsha Masyitha Riza, a high school student interested in
        computer science, engineering, research, and technology that solves
        meaningful problems.
      </p>
      <div class="hero-actions">
        <a class="btn btn-primary" href="{{ '/projects/' | relative_url }}">Explore projects</a>
        <a class="btn btn-secondary" href="{{ '/about/' | relative_url }}">About me</a>
      </div>
    </div>

    <aside class="hero-note">
      <div class="mono-label">CURRENT FOCUS</div>
      <ul>
        <li>Embedded systems</li>
        <li>Human-centered technology</li>
        <li>Data & software</li>
        <li>Research methodology</li>
      </ul>
    </aside>
  </div>
</section>

<section class="section">
  <div class="container">
    <div class="section-heading">
      <div>
        <div class="eyebrow">SELECTED WORK</div>
        <h2>Projects</h2>
      </div>
      <a class="text-link" href="{{ '/projects/' | relative_url }}">All projects →</a>
    </div>

    <div class="project-grid">
      {% assign featured_projects = site.data.projects | where: "featured", true %}
      {% for project in featured_projects limit:3 %}
        {% include project-card.html project=project %}
      {% endfor %}
    </div>
  </div>
</section>

<section class="dark-section">
  <div class="container split-section">
    <div>
      <div class="eyebrow light">HOW I WORK</div>
      <h2>Curiosity → Experiment → Evidence → Iteration</h2>
    </div>
    <div>
      <p>
        I enjoy turning questions into working prototypes, testing assumptions,
        documenting what fails, and improving the design based on evidence.
      </p>
      <a class="text-link light-link" href="{{ '/research/' | relative_url }}">See my research interests →</a>
    </div>
  </div>
</section>

<section class="section">
  <div class="container two-column">
    <div>
      <div class="eyebrow">ABOUT</div>
      <h2>Learning by making.</h2>
      <p>
        My interests sit at the intersection of computing, electronics,
        data, and human-centered problem solving. I am especially interested
        in projects where software and hardware have to work together.
      </p>
      <a class="text-link" href="{{ '/about/' | relative_url }}">More about me →</a>
    </div>

    <div class="fact-list">
      <div><span>01</span><strong>Research</strong><p>Designing experiments and learning how to turn ideas into evidence.</p></div>
      <div><span>02</span><strong>Engineering</strong><p>Building prototypes with microcontrollers, sensors, and software.</p></div>
      <div><span>03</span><strong>Communication</strong><p>Documenting technical work so that others can understand and reproduce it.</p></div>
    </div>
  </div>
</section>

<section class="section section-muted">
  <div class="container">
    <div class="section-heading">
      <div>
        <div class="eyebrow">ACHIEVEMENTS</div>
        <h2>Selected milestones</h2>
      </div>
      <a class="text-link" href="{{ '/achievements/' | relative_url }}">View all →</a>
    </div>

    <div class="timeline compact">
      <div class="timeline-item">
        <span class="timeline-year">2026</span>
        <div>
          <h3>International Smart Shoes Competition</h3>
          <p>Developed and presented a wireless bilateral smart-shoes research project.</p>
        </div>
      </div>
      <div class="timeline-item">
        <span class="timeline-year">2026</span>
        <div>
          <h3>Embedded Systems Exploration</h3>
          <p>Expanded hands-on work with ESP32, sensors, wireless communication, and real-time software.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<section class="section">
  <div class="container cta">
    <div>
      <div class="eyebrow">LET'S CONNECT</div>
      <h2>Interested in my work?</h2>
      <p>For academic, research, or technical collaboration, feel free to get in touch.</p>
    </div>
    <a class="btn btn-primary" href="{{ '/contact/' | relative_url }}">Contact</a>
  </div>
</section>
