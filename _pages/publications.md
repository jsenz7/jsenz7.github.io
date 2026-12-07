---
layout: faculty
permalink: /publications/
title: Publications
description: Selected publications by Sen Zhang on smart textiles, wearable computing, soft robotics, and materials fabrication.
nav_key: publications
---

<div class="page-intro">
  <h1>Publications</h1>
  <p class="page-summary">Selected work on smart textiles, wearable computing, soft robotics, and materials fabrication.</p>
  <a class="text-link" href="{{ site.data.faculty.scholar | escape }}">View Google Scholar</a>
</div>

{% assign years = site.data.faculty_publications | group_by: 'year' %}
{% for group in years %}

<section class="publication-year" aria-labelledby="publications-{{ group.name }}">
  <h2 class="section-heading" id="publications-{{ group.name }}">{{ group.name }}</h2>
  <ul class="publication-list">
    {% for paper in group.items %}
    <li class="publication-item">
      <p class="publication-venue">{{ paper.venue | escape }}</p>
      <h3 class="publication-title"><a href="{{ paper.url | escape }}">{{ paper.title | escape }}</a></h3>
      <p class="publication-authors">{{ paper.authors | escape | replace: 'Sen Zhang', '<strong>Sen Zhang</strong>' }}</p>
      {% if paper.note %}
      <p class="publication-note">{{ paper.note | escape }}</p>
      {% endif %}
      {% if paper.project_url or paper.award %}
      <div class="inline-links">
        {% if paper.project_url %}
        <a href="{{ paper.project_url | escape }}">Project page</a>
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
