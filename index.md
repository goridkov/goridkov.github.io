---
# You don't need to edit this file, it's empty on purpose.
# Edit theme's home layout instead if you wanna make some changes
# See: https://jekyllrb.com/docs/themes/#overriding-theme-defaults
layout: single
author_profile: true
classes: wide
---

Hi! I'm a fifth-year PhD candidate in the Mechanical Engineering department at UC Berkeley. I'm advised by Prof. Kosa Goucher-Lambert in the [Co-Design Lab](https://codesign.berkeley.edu/), where I do mixed-methods design research on sustainability and human-centered design processes, helping enable designers to apply sustainability principles in the early stages of design. I am affiliated with the [Berkeley Institute of Design](https://bid.berkeley.edu/) and am generously supported by the [NSF Graduate Research Fellowship](https://www.nsfgrfp.org/). More broadly, I am interested in the intersection of design methods/ HCI, environmental sustainability, and emerging technologies.

Previously, I received a B.S. in Mechanical Engineering from MIT, where I worked on ocean acidification research with Dr. Carolina Bastidas at the [MIT Sea Grant](https://seagrant.mit.edu/).

**I'm on the job market! I'm seeking full-time research roles in design research, human-centered AI, project management, or sustainability-focused product teams starting in Spring 2027!**

## Projects

Things I've designed, built, and tested with people. Click a card to learn more, or see my [published papers](/papers/).

<div class="entries-grid project-cards">
  {% assign my_projects = site.projects | reverse %}
  {% for project in my_projects %}
    <div class="grid__item">
      <article class="archive__item" itemscope itemtype="https://schema.org/CreativeWork">
        {% if project.image %}
          <div class="archive__item-teaser">
            <a href="{{ project.url | relative_url }}">
              <img src="{{ project.image | relative_url }}" alt="{{ project.title }}">
            </a>
          </div>
        {% endif %}
        <h2 class="archive__item-title" itemprop="headline">
          <a href="{{ project.url | relative_url }}" rel="permalink">{{ project.title }}</a>
        </h2>
        <div class="archive__item-excerpt" itemprop="description">
          <p>{{ project.excerpt | strip_html | truncatewords: 28 }}</p>
        </div>
      </article>
    </div>
  {% endfor %}
</div>
