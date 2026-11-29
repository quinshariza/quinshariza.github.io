---
layout: default
title: Wireless Bilateral Smart Shoes
permalink: /projects/smart-shoes/
description: "Wireless bilateral smart shoes for center-of-pressure assessment and gamified balance training."
---

<section class="case-hero">
  <div class="container narrow">
    <div class="eyebrow">RESEARCH · EMBEDDED SYSTEMS · IOT · 2026</div>
    <h1>Wireless Bilateral Smart Shoes</h1>
    <p class="lead">
      Development of a Wireless Bilateral Smart Shoes System for Center-of-Pressure
      Assessment and Gamified Balance Training in Children.
    </p>
  </div>
</section>

<section class="section">
  <div class="container case-grid">
    <aside class="case-sidebar">
      <div class="case-fact"><span>TEAM</span><strong>Kue Shoes</strong></div>
      <div class="case-fact"><span>PLATFORM</span><strong>ESP32-C3</strong></div>
      <div class="case-fact"><span>COMMUNICATION</span><strong>Wireless / UDP</strong></div>
      <div class="case-fact"><span>OUTPUT</span><strong>CoP + Game</strong></div>
    </aside>

    <article class="prose case-content">
      <div class="eyebrow">01 · PROBLEM</div>
      <h2>Making balance data understandable and interactive</h2>
      <p>
        Balance assessment can produce numerical measurements that are difficult
        for children to interpret. The project explores whether plantar-pressure
        information can be captured from both feet and transformed into a
        simple, interactive training experience.
      </p>

      <div class="eyebrow">02 · IDEA</div>
      <h2>A wireless pair of smart shoes</h2>
      <p>
        The system uses two ESP32-C3 Super Mini boards, one on each shoe.
        Pressure information is collected from multiple points on each foot,
        transmitted wirelessly, and visualized on a laptop.
      </p>

      <div class="architecture">
        <div><span>01</span><strong>Pressure sensors</strong><small>Left & right foot</small></div>
        <div><span>02</span><strong>ESP32-C3</strong><small>Local acquisition</small></div>
        <div><span>03</span><strong>Wireless link</strong><small>UDP communication</small></div>
        <div><span>04</span><strong>Game interface</strong><small>Real-time feedback</small></div>
      </div>

      <div class="eyebrow">03 · CONTRIBUTION</div>
      <h2>Beyond a sensor prototype</h2>
      <p>
        The project combines hardware, wireless communication, center-of-pressure
        calculation, visualization, and gamification into one prototype.
        The intended contribution is not only to collect data, but to make
        balance information actionable and engaging.
      </p>

      <div class="eyebrow">04 · IMPLEMENTATION</div>
      <h2>System architecture</h2>
      <ul>
        <li>Two independent ESP32-C3 nodes for bilateral sensing.</li>
        <li>Pressure sensing at multiple foot regions.</li>
        <li>Wireless transmission to a laptop-based application.</li>
        <li>Real-time CoP visualization and target-zone feedback.</li>
        <li>Interactive control using a simple game interface.</li>
      </ul>

      <div class="eyebrow">05 · CHALLENGES & ITERATION</div>
      <h2>What did not work immediately</h2>
      <p>
        Building the prototype required repeated hardware and software
        debugging. Sensor stability, wiring, ADC acquisition, wireless
        communication, and the interaction between the physical prototype
        and the visualization all had to be tested separately before being
        combined.
      </p>
      <p>
        This part of the project is intentionally documented because failed
        experiments are useful evidence of the engineering process.
      </p>

      <div class="callout">
        <strong>Important:</strong>
        <p>
          Detailed quantitative results, competition outcomes, photographs,
          circuit diagrams, and experimental measurements should be added here
          once the final verified data is available.
        </p>
      </div>

      <div class="eyebrow">06 · WHAT I LEARNED</div>
      <h2>Integration is harder than individual components</h2>
      <p>
        A sensor can work correctly on its own and a program can work correctly
        on its own, yet the complete system can still fail. The project taught
        me to divide a complex problem into smaller testable components,
        establish interfaces between them, and document assumptions.
      </p>

      <div class="eyebrow">07 · FUTURE WORK</div>
      <h2>From prototype to stronger evidence</h2>
      <ul>
        <li>Improve sensor calibration and repeatability.</li>
        <li>Design a more robust physical enclosure.</li>
        <li>Validate CoP calculations against a reference method.</li>
        <li>Conduct structured user testing with appropriate ethical safeguards.</li>
        <li>Improve the game design and feedback mechanism.</li>
        <li>Evaluate whether the system can provide useful longitudinal data.</li>
      </ul>
    </article>
  </div>
</section>
