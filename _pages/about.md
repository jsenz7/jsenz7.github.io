---
layout: faculty
title: About
permalink: /
nav_key: home
---

<section class="hero" aria-labelledby="home-title">
  <div class="hero-copy">
    <h1 id="home-title">Sen Zhang</h1>
    <p class="hero-role">{{ site.data.faculty.appointment.title }} · {{ site.data.faculty.appointment.institution }}</p>
    <p class="hero-statement">I design clothing that senses movement and gives tactile feedback.</p>
    <p class="hero-bio">I use knitting, weaving, and 3D printing to build sensors and actuators into fabric. My research ranges from a sleeve that tracks rehabilitation exercises to fabrics that draw moisture away from the skin.</p>
    <div class="hero-actions">
      <a class="button" href="{{ '/cv/' | relative_url }}">View CV</a>
      <a class="text-link" href="{{ site.data.faculty.scholar | escape }}">Google Scholar</a>
      <a class="text-link" href="mailto:{{ site.data.faculty.email }}">Email me</a>
    </div>
  </div>
  <figure class="portrait">
    <img src="{{ '/assets/faculty/sen-zhang.jpg' | relative_url }}" alt="Portrait of Sen Zhang" width="960" height="960" fetchpriority="high">
  </figure>
</section>

<section class="home-section" aria-labelledby="research-title">
  <div class="section-heading">
    <h2 id="research-title">Selected research</h2>
    <a class="text-link" href="{{ '/research/' | relative_url }}">All research</a>
  </div>
  <div class="research-grid">
    <article class="project-feature">
      <a class="project-image" href="{{ site.data.faculty.magtex }}" aria-label="Visit the MagTex project">
        <img src="{{ '/assets/faculty/magtex.jpg' | relative_url }}" alt="MagTex components alongside a gesture-sensing sleeve, a Braille glove, and a knee brace" width="912" height="288">
      </a>
      <div class="feature-copy">
        <p class="eyebrow">ACM UIST 2025 · Honorable Mention</p>
        <h3><a href="{{ site.data.faculty.magtex }}">MagTex</a></h3>
        <p>Machine-knitted magnetoactive textiles that sense motion and provide localized haptic feedback in the same fabric.</p>
        <div class="inline-links">
          <a href="{{ site.data.faculty.magtex }}">Project</a>
          <a href="https://doi.org/10.1145/3746059.3747648">Paper</a>
        </div>
      </div>
    </article>
    <div class="project-stack">
      <article class="project-summary">
        <p class="eyebrow">Wearable rehabilitation</p>
        <h3><a href="{{ '/research/#multisensknit' | relative_url }}">MultiSensKnit</a></h3>
        <p>A knitted sleeve that combines muscle activity, tissue impedance, and joint-angle sensing for upper-limb rehabilitation assessment.</p>
        <a class="text-link" href="{{ '/research/#multisensknit' | relative_url }}">Research overview</a>
      </article>
      <article class="project-summary">
        <p class="eyebrow">Textile science</p>
        <h3><a href="{{ '/research/#fabric-performance' | relative_url }}">Cooling and moisture transport</a></h3>
        <p>How can the structure of a fabric help move sweat away from the body while protecting skin from UV light?</p>
        <a class="text-link" href="{{ '/research/#fabric-performance' | relative_url }}">Fabric studies</a>
      </article>
    </div>
  </div>
</section>

<section class="home-section" aria-labelledby="publications-title">
  <div class="section-heading">
    <h2 id="publications-title">Selected publications</h2>
    <a class="text-link" href="{{ '/publications/' | relative_url }}">Publications</a>
  </div>
  {% assign highlights = site.data.faculty_publications | where_exp: 'paper', 'paper.featured' | sort: 'featured' %}
  <ul class="publication-list">
    {% for paper in highlights %}
      <li class="publication-item">
        <p class="publication-venue">{{ paper.venue | escape }} · {{ paper.year }}</p>
        <h3 class="publication-title"><a href="{{ paper.url }}">{{ paper.title | escape }}</a></h3>
        <p class="publication-authors">{{ paper.authors | escape | replace: 'Sen Zhang', '<strong>Sen Zhang</strong>' }}</p>
      </li>
    {% endfor %}
  </ul>
</section>

<section class="home-section background" aria-labelledby="background-title">
  <h2 id="background-title">Background</h2>
  <div>
    <p>I work with Hang Liu in the {{ site.data.faculty.appointment.department }} at {{ site.data.faculty.appointment.institution }}. My interests include smart apparel for fashion and interaction, sustainable approaches to digital manufacturing, and the influence of fiber and fabric structure on garment performance.</p>
    <p>At the University of Washington, I was a Postdoctoral Scholar in the <a href="{{ site.data.faculty.lab }}">Wearable Intelligence Lab</a> and an Entrepreneurial Fellow. I earned my Ph.D. in Fiber and Polymer Science at NC State, where I studied <a href="{{ '/research/#soft-origami' | relative_url }}">origami actuators</a>.</p>
    <a class="text-link" href="{{ '/teaching/' | relative_url }}">Teaching &amp; mentoring</a>
  </div>
</section>
