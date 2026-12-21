---
layout: page
permalink: /philosolifing/
title: philosolifing
description:
nav: true
nav_order: 5
_styles: >
  .logos-list { list-style: none; padding: 0; margin-top: 2.5rem; }
  .logos-item { padding: 1.6rem 0; border-top: 1px solid var(--global-divider-color); }
  .logos-item:last-child { border-bottom: 1px solid var(--global-divider-color); }
  .logos-title { font-size: 1.3rem; font-weight: 700; margin: 0 0 1.4rem; line-height: 1.35; }
  .logos-title a { color: var(--global-text-color) !important; }
  .logos-title a:hover { color: var(--global-theme-color) !important; text-decoration: none; }
  .logos-subtitle { font-style: italic; margin: -0.7rem 0 1rem; opacity: 0.85; }
  .logos-row { display: flex; gap: 1.6rem; align-items: flex-start; }
  .logos-item:nth-child(even) .logos-row { flex-direction: row-reverse; }
  .logos-thumb { flex: 0 0 120px; }
  .logos-thumb img { width: 120px; height: auto; display: block; border: 1px solid var(--global-divider-color);
    box-shadow: 0 3px 10px rgba(0,0,0,0.12); }
  .logos-abstract { flex: 1; margin: -0.3rem 0 0; font-size: 0.97rem; line-height: 1.6; }
  .logos-links { margin-top: 0.6rem; font-size: 0.85rem; }
  @media (max-width: 575px) { .logos-thumb { flex-basis: 85px; } .logos-thumb img { width: 85px; } }
---

<!--
  To add an entry: create a file in the _posts folder named YYYY-MM-DD-short-title.md
  (see _drafts/example-entry.md for the format). Newest entries appear first.
-->

<p>Philosophy is not just my job; it's been my passion since I was 15. Actually, passion may not be the proper word here. There is a Persian word called 'حکمت' which is rooted in Iran's long-standing philosophical tradition. 'Hekmat' calls for a comprehensive approach: philosophy is not just a technical field, but a way of living and seeing the world; a way of blurring the borders between external and internal, outside and inside; a way of integrating life and philosophy.</p>

<p>I call it 'PhilosoLifing'! I post some of my philosolifings here.</p>

{% if site.posts.size > 0 %}
<ul class="logos-list">
{% for post in site.posts %}
  <li class="logos-item">
    <h2 class="logos-title"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h2>
    {% if post.description %}<p class="logos-subtitle">{{ post.description }}</p>{% endif %}
    <div class="logos-row">
      {% if post.image %}
      <a class="logos-thumb" href="{{ post.url | relative_url }}"><img src="{{ post.image | relative_url }}" alt="{{ post.title }}" loading="lazy"></a>
      {% endif %}
      <div>
        {% if post.abstract %}<p class="logos-abstract">{{ post.abstract }}</p>{% endif %}
        <div class="logos-links">
          <a href="{{ post.url | relative_url }}">Read</a>
        </div>
      </div>
    </div>
  </li>
{% endfor %}
</ul>
{% endif %}
