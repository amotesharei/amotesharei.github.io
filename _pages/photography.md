---
layout: page
permalink: /photography/
title: photography
description:
nav: true
nav_order: 6
_styles: >
  .series-list { display: grid; grid-template-columns: repeat(auto-fill, minmax(230px, 1fr)); gap: 2.5rem; margin-top: 1rem; }
  .series-card { display: block; text-decoration: none !important; color: inherit !important; }
  .series-card img { width: 100%; aspect-ratio: 4 / 5; object-fit: cover; transition: opacity 0.3s ease; }
  .series-card:hover img { opacity: 0.8; }
  .series-card .series-title { margin-top: 0.75rem; font-size: 0.95rem; letter-spacing: 0.12em; text-transform: uppercase; }
  .series-card .series-count { margin-top: 0.15rem; }
  .series-card .series-count { font-size: 0.8rem; opacity: 0.6; letter-spacing: 0.08em; text-transform: uppercase; }
---

<!--
  Each series is one card below, linking to its own page in _pages/.
  To add a series: copy a card, change the link, cover image and title.
-->

<div class="series-list">
  <a class="series-card" href="{{ '/photography/portraits-of-trees/' | relative_url }}">
    <img src="{{ '/assets/img/photography/portraits-of-trees/08.jpg' | relative_url }}" alt="Portraits of Trees" loading="lazy" style="object-position: center bottom;">
    <div class="series-title">Portraits of Trees</div>
    <div class="series-count">11 photographs</div>
  </a>
  <a class="series-card" href="{{ '/photography/the-natural-selection/' | relative_url }}">
    <img src="{{ '/assets/img/photography/the-natural-selection/04.jpg' | relative_url }}" alt="The Natural Selection" loading="lazy">
    <div class="series-title">The Natural Selection</div>
    <div class="series-count">8 photographs</div>
  </a>
</div>
