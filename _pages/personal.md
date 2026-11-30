---
layout: single
title: "Personal"
permalink: /personal/
author_profile: true
---

Outside of research, I enjoy ...

<style>
  .photo-grid { column-count: 3; column-gap: 8px; margin-top: 1.5em; }
  .photo-grid a { display: block; margin-bottom: 8px; break-inside: avoid; }
  .photo-grid img { width: 100%; height: auto; display: block; border-radius: 2px; }
  @media (max-width: 600px) { .photo-grid { column-count: 2; } }
</style>

<!-- Photos in images/personal/ appear here automatically, sorted by file name. -->
<div class="photo-grid">
{% assign photos = site.static_files | where_exp: "f", "f.path contains '/images/personal/'" | sort: "path" %}
{% for photo in photos %}
  <a href="{{ photo.path | relative_url }}" target="_blank"><img src="{{ photo.path | relative_url }}" alt="" loading="lazy"></a>
{% endfor %}
</div>
