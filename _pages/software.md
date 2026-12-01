---
layout: page
title: software
permalink: /software/
description: Tools and learning platforms I have developed.
nav: true
nav_order: 3
---

<div class="software">
  <div class="row row-cols-1 row-cols-md-3">
    {% for sw in site.data.software %}
      <div class="col mb-4">
        <div class="card h-100 hoverable">
          <a href="{{ sw.url }}" target="_blank" rel="noopener noreferrer" class="software-thumb" aria-label="{{ sw.title }}">
            {% if sw.img %}
              <img src="{{ sw.img | relative_url }}" alt="{{ sw.title }} screenshot" loading="lazy">
            {% elsif sw.icon %}
              <i class="{{ sw.icon }}"></i>
            {% endif %}
          </a>
          <div class="card-body d-flex flex-column">
            <h3 class="card-title">
              <a href="{{ sw.url }}" target="_blank" rel="noopener noreferrer">{{ sw.title }}</a>
            </h3>
            <p class="card-text">{{ sw.description }}</p>
            <div class="software-links mt-auto">
              <a href="{{ sw.url }}" target="_blank" rel="noopener noreferrer">
                <i class="fa-solid fa-arrow-up-right-from-square"></i> Website
              </a>
              {% if sw.github %}
                <a href="{{ sw.github }}" target="_blank" rel="noopener noreferrer"> <i class="fa-brands fa-github"></i> Code </a>
              {% endif %}
              {% if sw.paper %}
                <a href="{{ sw.paper }}" target="_blank" rel="noopener noreferrer"> <i class="fa-solid fa-file-lines"></i> Paper </a>
              {% endif %}
            </div>
          </div>
        </div>
      </div>
    {% endfor %}
  </div>
</div>
