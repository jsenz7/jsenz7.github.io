---
layout: faculty
permalink: /publications/
title: Publications
description: Journal articles, conference papers, and preprints by Sen Zhang on smart apparel, textile manufacturing, soft robotics, and materials science.
nav_key: publications
---

{% assign years = site.data.faculty_publications | group_by: 'year' %}

<header class="page-intro">
  <h1>Publications</h1>
  <p class="page-summary">My work spans smart apparel, textile manufacturing, soft robotics, and the environmental impact of textile materials.</p>
  <a class="text-link" href="{{ site.data.faculty.scholar | escape }}">View Google Scholar</a>
  <nav class="inline-links section-links" aria-label="Publications by year">
    {% for group in years %}
    <a href="#publications-{{ group.name }}">{{ group.name }}</a>
    {% endfor %}
  </nav>
</header>

{% for group in years %}

<section class="publication-year" aria-labelledby="publications-{{ group.name }}">
  <h2 class="section-heading" id="publications-{{ group.name }}">{{ group.name }}</h2>
  <ul class="publication-list">
    {% for paper in group.items %}
    <li class="publication-item">
      <p class="publication-venue">{{ paper.venue | escape }}</p>
      <h3 class="publication-title">
        {% if paper.url %}
        <a href="{{ paper.url | escape }}">{{ paper.title | escape }}</a>
        {% else %}
        {{ paper.title | escape }}
        {% endif %}
      </h3>
      <p class="publication-authors">{{ paper.authors | escape | replace: 'Sen Zhang', '<strong>Sen Zhang</strong>' }}</p>
      {% if paper.note %}
      <p class="publication-note">{{ paper.note | escape }}</p>
      {% endif %}
      {% if paper.project_url or paper.award or paper.cover_url %}
      <div class="inline-links">
        {% if paper.project_url %}
        <a href="{{ paper.project_url | escape }}">Project page</a>
        {% endif %}
        {% if paper.cover_url %}
        <a href="{{ paper.cover_url | escape }}">Journal cover</a>
        {% endif %}
        {% if paper.award_url %}
        <a href="{{ paper.award_url | escape }}">{{ paper.award | escape }}</a>
        {% elsif paper.award %}
        <span>{{ paper.award | escape }}</span>
        {% endif %}
      </div>
      {% endif %}
    </li>
    {% endfor %}
  </ul>
</section>
{% endfor %}
