---
layout: page
permalink: /philosolifing/
title: philosolifing
description:
nav: true
nav_order: 5
_styles: >
  .logos-list { list-style: none; padding: 0; margin-top: 2rem; }
  .logos-list li { margin-bottom: 1.5rem; }
  .logos-list .logos-date { font-size: 0.85rem; opacity: 0.7; }
---

<!--
  To add an entry: create a file in the _posts folder named YYYY-MM-DD-short-title.md
  (see _drafts/example-entry.md for the format). Newest entries appear first.
-->

<p>Philosophy is not just my job; it's been my passion since I was 15. But passion isn't the right word here. There is a Persian word called 'حکمت' rooted in Iran's long-standing philosophical tradition. 'Hekmat' calls for a comprehensive approach: philosophy is not just a technical field, but a way of living and seeing the world. I call it 'PhilosoLifing'! 
  I post some of my philosolifings here. </p>

{% if site.posts.size > 0 %}
<ul class="logos-list">
{% for post in site.posts %}
  <li>
    <div class="logos-date">{{ post.date | date: "%B %-d, %Y" }}</div>
    <a href="{{ post.url | relative_url }}"><strong>{{ post.title }}</strong></a>
    {% if post.description %}<div>{{ post.description }}</div>{% endif %}
  </li>
{% endfor %}
</ul>
{% endif %}
