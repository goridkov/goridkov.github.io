---
layout: single
title: "Papers"
permalink: /papers/
author_profile: true
classes: wide
---

My published research. Click any paper to read the PDF.

<div class="entries-grid">
  {% assign publications = site.research | reverse %}
  {% for post in publications %}
    <div class="grid__item">
      <article class="archive__item" itemscope itemtype="https://schema.org/CreativeWork">
        {% if post.header.teaser %}
          <div class="archive__item-teaser">
            <a href="{{ post.url | relative_url }}">
              <img src="{{ post.header.teaser | relative_url }}" alt="">
            </a>
          </div>
        {% endif %}
        <h2 class="archive__item-title" itemprop="headline">
          <a href="{{ post.url | relative_url }}" rel="permalink">{{ post.title }}</a>
        </h2>
        <div class="archive__item-excerpt" itemprop="description">
          {{ post.excerpt | markdownify }}
        </div>
      </article>
    </div>
  {% endfor %}
</div>
