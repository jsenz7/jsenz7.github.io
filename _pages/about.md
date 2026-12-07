---
layout: faculty
title: About
permalink: /
nav_key: home
---

<section class="hero" aria-labelledby="home-title">
  <div class="hero-copy">
    <p class="eyebrow">{{ site.data.faculty.appointment.title }} · {{ site.data.faculty.appointment.institution }}</p>
    <h1 id="home-title">Sen Zhang</h1>
    <p class="hero-statement">Applied researcher of all-textile sensors and actuators for Physical AI and telehealth.</p>
    <p class="hero-bio">I combine digital knitting, functional materials, and wearable electronics to build systems that sense movement and deliver tactile feedback.</p>
    <div class="hero-actions">
      <a class="button" href="{{ '/cv/' | relative_url }}">View CV <span aria-hidden="true">↗</span></a>
      <a class="text-link" href="{{ site.data.faculty.scholar | escape }}">Google Scholar <span aria-hidden="true">↗</span></a>
      <a class="text-link" href="{{ site.data.faculty.linkedin }}">LinkedIn <span aria-hidden="true">↗</span></a>
    </div>
  </div>
  <figure class="portrait">
    <img src="{{ '/assets/faculty/sen-zhang.jpg' | relative_url }}" alt="Portrait of Sen Zhang" width="960" height="960" fetchpriority="high">
  </figure>
</section>

<section class="home-section" aria-labelledby="research-title">
  <div class="section-heading">
    <h2 id="research-title">Selected research</h2>
    <a class="text-link" href="{{ '/research/' | relative_url }}">All research <span aria-hidden="true">↗</span></a>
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
          <a href="{{ site.data.faculty.magtex }}">Project <span aria-hidden="true">↗</span></a>
          <a href="https://doi.org/10.1145/3746059.3747648">Paper <span aria-hidden="true">↗</span></a>
        </div>
      </div>
    </article>
    <div class="project-stack">
      <article class="project-summary">
        <p class="eyebrow">Wearable rehabilitation</p>
        <h3><a href="{{ '/research/#multisensknit' | relative_url }}">MultiSensKnit</a></h3>
        <p>A knitted sleeve that combines muscle activity, tissue impedance, and joint-angle sensing for upper-limb rehabilitation assessment.</p>
        <a class="text-link" href="{{ '/research/#multisensknit' | relative_url }}">Research overview <span aria-hidden="true">↗</span></a>
      </article>
      <article class="project-summary">
        <p class="eyebrow">Soft robotics</p>
        <h3><a href="{{ '/research/#soft-origami' | relative_url }}">Soft origami actuators</a></h3>
        <p>3D-printed magnetic films drive foldable structures for untethered soft actuation.</p>
        <a class="text-link" href="https://doi.org/10.1002/adfm.202516404">Paper <span aria-hidden="true">↗</span></a>
      </article>
    </div>
  </div>
</section>

<section class="home-section" aria-labelledby="publications-title">
  <div class="section-heading">
    <h2 id="publications-title">Selected publications</h2>
    <a class="text-link" href="{{ '/publications/' | relative_url }}">Publications <span aria-hidden="true">↗</span></a>
  </div>
  {% assign highlights = site.data.faculty_publications | where_exp: 'paper', 'paper.featured' | sort: 'featured' %}
  <ul class="publication-list">
    {% for paper in highlights %}
      <li class="publication-item">
        <p class="publication-venue">{{ paper.venue }} · {{ paper.year }}</p>
        <h3 class="publication-title"><a href="{{ paper.url }}">{{ paper.title | escape }}</a></h3>
        <p class="publication-authors">{{ paper.authors | escape | replace: 'Sen Zhang', '<strong>Sen Zhang</strong>' }}</p>
      </li>
    {% endfor %}
  </ul>
</section>

<section class="home-section background" aria-labelledby="background-title">
  <h2 id="background-title">Background</h2>
  <div>
    <p>Before joining Washington State University, I was a Postdoctoral Scholar in the University of Washington’s <a href="{{ site.data.faculty.lab }}">Wearable Intelligence Lab</a>, where I worked with Prof. Yiyue Luo, and a Postdoctoral Entrepreneurship Fellow at UW CoMotion. I earned my Ph.D. in Fiber and Polymer Science at NC State’s Wilson College of Textiles, where I worked with Prof. Xiaomeng Fang.</p>
    <p>My teaching and mentoring focus on hands-on textile fabrication, prototyping, and experimental design.</p>
    <a class="text-link" href="{{ '/teaching/' | relative_url }}">Teaching &amp; mentoring <span aria-hidden="true">↗</span></a>
  </div>
</section>
