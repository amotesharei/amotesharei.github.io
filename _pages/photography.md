---
layout: page
permalink: /photography/
title: photography
description:
nav: true
nav_order: 6
_styles: >
  .series-list { display: flex; flex-wrap: wrap; align-items: flex-end; gap: 2.5rem; margin-top: 1rem; }
  .series-card { display: block; text-decoration: none !important; color: inherit !important; }
  .series-card img { display: block; height: 300px; width: auto; object-fit: cover; transition: opacity 0.3s ease; }
  .series-card img.vertical { aspect-ratio: 4 / 5; }
  .series-card img.horizontal { aspect-ratio: 3 / 2; }
  .series-card:hover img { opacity: 0.8; }
  .series-card .series-title { margin-top: 0.75rem; font-size: 0.95rem; letter-spacing: 0.12em; text-transform: uppercase; }
  .series-card .series-count { margin-top: 0.1rem; font-family: 'EB Garamond', 'Latin Modern', serif !important; font-style: italic; font-size: 1.05rem; opacity: 0.7; }
  @media (max-width: 575px) { .series-card { width: 100%; } .series-card img { width: 100%; height: auto; } }
---

<!--
  Each series is one card below, linking to its own page in _pages/.
  To add a series: copy a card, change the link, cover image and title.
  Use class="vertical" or class="horizontal" on the cover image.
-->

<div class="series-list">
  <a class="series-card" href="{{ '/photography/portraits/' | relative_url }}">
    <img class="vertical" src="{{ '/assets/img/photography/portraits-of-trees/08.jpg' | relative_url }}" alt="Portraits" loading="lazy" style="object-position: center bottom;">
    <div class="series-title">Portraits</div>
    <div class="series-count">11 photographs</div>
  </a>
  <a class="series-card" href="{{ '/photography/the-natural-selection/' | relative_url }}">
    <img class="horizontal" src="{{ '/assets/img/photography/the-natural-selection/04.jpg' | relative_url }}" alt="The Natural Selection" loading="lazy">
    <div class="series-title">The Natural Selection</div>
    <div class="series-count">8 photographs</div>
  </a>
</div>
