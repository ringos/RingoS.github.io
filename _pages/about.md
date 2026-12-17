---
layout: homepage
permalink: /
title: "Sen Yang"
excerpt: "LLM pre-training and mid-training at Qwen"
author_profile: false
redirect_from:
  - /about/
  - /about.html
  - /aboutme/
---
{% assign profile = site.data.home_profile %}
{% assign papers = site.data.home_publications | group_by: 'year' | sort: 'name' | reverse %}
<link rel="stylesheet" href="{{ '/assets/css/homepage.css' | relative_url }}">

<main class="sen-home">
  <header class="sen-intro">
    <div>
      <h1>{{ profile.name | escape }}</h1>
      <p class="sen-role">{{ profile.role | escape }}</p>
      <nav aria-label="Profile links" class="sen-links">
      {% for link in profile.links %}
        <a href="{{ link.url | escape }}">{{ link.label | escape }}</a>
      {% endfor %}
      {% if profile.cv_url %}
        <a href="{{ profile.cv_url | relative_url }}">CV</a>
      {% endif %}
      </nav>
    </div>
    <figure class="sen-portrait">
      <img src="{{ profile.photo | relative_url }}" alt="Portrait of {{ profile.name | escape }}" width="96" height="96">
      <figcaption>Photo by Yiran</figcaption>
    </figure>
  </header>

  <section class="sen-bio" aria-label="Biography">
  {% for paragraph in profile.bio %}
    <p>{{ paragraph }}</p>
  {% endfor %}
  </section>

  <section id="publications" class="sen-section" aria-labelledby="sen-publications">
    <h2 id="sen-publications">Publications</h2>
    <p class="sen-note">* Equal contribution.</p>
  {% for group in papers %}
    <section class="sen-year">
      <h3>{{ group.name | escape }}</h3>
      <ol class="sen-papers">
      {% for paper in group.items %}
        <li>
          <article>
            <h4>{{ paper.title | escape }}</h4>
            <p class="sen-authors">{% for author in paper.authors %}{% if author == profile.name or author == 'Sen Yang*' %}<strong>{{ author | escape }}</strong>{% else %}{{ author | escape }}{% endif %}{% unless forloop.last %}, {% endunless %}{% endfor %}</p>
            <div class="sen-paper-meta">
              <span>{{ paper.venue | escape }}</span>
              {% for link in paper.links %}<a href="{{ link.url | escape }}">{{ link.label | escape }}</a>{% endfor %}
            </div>
          </article>
        </li>
      {% endfor %}
      </ol>
    </section>
  {% endfor %}
  </section>

  <section id="service" class="sen-section" aria-labelledby="sen-service">
    <h2 id="sen-service">Academic Service</h2>
    <div class="sen-service">
      <div>
        <h3>Peer review</h3>
        <ul>{% for item in profile.review %}<li>{{ item | escape }}</li>{% endfor %}</ul>
      </div>
      <div>
        <h3>Teaching assistant at CUHK</h3>
        <ul>{% for item in profile.teaching %}<li>{{ item | escape }}</li>{% endfor %}</ul>
      </div>
    </div>
  </section>
</main>
