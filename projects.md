---
layout: default
title: Projects
permalink: /projects/
---
<section class="page-intro">
  <h1>Featured Maps</h1>
  <p>Three projects showing how I use spatial data to answer real questions: the problem, the map and the GIS work behind it.</p>
</section>

<nav class="map-index">
  {% for m in site.data.maps %}<a href="#{{ m.id }}">{{ forloop.index }}. {{ m.title }}</a>{% endfor %}
</nav>

{% for m in site.data.maps %}
<article class="map-card" id="{{ m.id }}">
  <figure class="map-figure">
    <a href="{{ m.image | relative_url }}" target="_blank" rel="noopener" title="Open full-size map">
      <img src="{{ m.image | relative_url }}" alt="{{ m.alt }}" loading="lazy">
    </a>
    {% if m.caption %}<figcaption>{{ m.caption }} · Click the map to view full size</figcaption>{% endif %}
  </figure>
  <div class="map-body">
    <div class="map-number">Map {{ forloop.index }}</div>
    <h2>{{ m.title }}</h2>
    <div class="map-grid">
      <div class="story">
        <h3>The Story</h3>
        <p>{{ m.story }}</p>
        {% if m.link and m.link != "" %}<a class="map-link" href="{{ m.link }}" target="_blank" rel="noopener">Explore the interactive map →</a>{% endif %}
      </div>
      <div class="tools">
        <h3>GIS Tools &amp; Skills</h3>
        <ul>
          {% for t in m.tools %}<li><strong>{{ t.name }}</strong>{{ t.detail }}</li>{% endfor %}
        </ul>
      </div>
    </div>
  </div>
</article>
{% endfor %}
    - name: "[Tool or skill]"
      detail: "[What you did with it]"
