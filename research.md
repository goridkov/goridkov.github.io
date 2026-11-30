---
layout: single
title: "Research"
permalink: /research/
author_profile: true
classes: wide
research_groups:
  - id: lca
    name: "LCA Reports in Design"
  - id: dfsb
    name: "Design for Sustainable Behavior"
  - id: feedback
    name: "Sustainability Insights from User Feedback"
  - id: kg
    name: "Knowledge Graphs for Experiential Design"
---

Published research from my PhD

{% assign publications = site.research | reverse %}
{% for group in page.research_groups %}
<h2 class="research-group__title">{{ group.name }}</h2>
<div class="research-grid">
  {% assign papers = publications | where: "group", group.id %}
  {% for post in papers %}
    <article class="research-item">
      {% if post.header.teaser %}
        <a href="{{ post.url | relative_url }}"><img src="{{ post.header.teaser | relative_url }}" alt=""></a>
      {% endif %}
      <h3 class="research-item__title"><a href="{{ post.url | relative_url }}">{{ post.title }}</a></h3>
      <div class="research-item__cite">{{ post.excerpt | markdownify }}</div>
    </article>
  {% endfor %}
</div>
{% endfor %}
