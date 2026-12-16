---
layout: page
permalink: /photography/
title: photography
description:
nav: true
nav_order: 5
_styles: >
  .photo-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(220px, 1fr)); gap: 1rem; }
  .photo-grid figure { margin: 0; }
  .photo-grid img { width: 100%; aspect-ratio: 1 / 1; object-fit: cover; border-radius: 4px; cursor: zoom-in; }
---

<!--
  To add photos: upload .jpg or .png files into the folder assets/img/photography/
  They appear here automatically, sorted by file name. Click a photo to see it full size.
-->

{% assign photos = site.static_files | where_exp: "f", "f.path contains '/assets/img/photography/'" | sort: "path" %}

{% assign shown = 0 %}
<div class="photo-grid">
{% for f in photos %}
  {% assign ext = f.extname | downcase %}
  {% if ext == '.jpg' or ext == '.jpeg' or ext == '.png' %}
    {% assign rel = f.path | remove_first: '/' %}
    {% include figure.liquid path=rel sizes="(min-width: 576px) 33vw, 95vw" zoomable=true avoid_scaling=true alt=f.basename %}
    {% assign shown = shown | plus: 1 %}
  {% endif %}
{% endfor %}
</div>

{% if shown == 0 %}
<p>Photos coming soon.</p>
{% endif %}
