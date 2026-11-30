---
# You don't need to edit this file, it's empty on purpose.
# Edit theme's home layout instead if you wanna make some changes
# See: https://jekyllrb.com/docs/themes/#overriding-theme-defaults
layout: single
author_profile: true
classes: wide
---

Hi! I recently finished my PhD in the Mechanical Engineering department at UC Berkeley. I was advised by Prof. Kosa Goucher-Lambert in the [Co-Design Lab](https://codesign.berkeley.edu/), where I did mixed-methods design research on sustainability and human-centered design processes, helping enable designers to apply sustainability principles in the early stages of design. I was affiliated with the [Berkeley Institute of Design](https://bid.berkeley.edu/) and was generously supported by the [NSF Graduate Research Fellowship](https://www.nsfgrfp.org/). More broadly, I am interested in the intersection of design methods/ HCI, environmental sustainability, and emerging technologies.

Previously, I received a B.S. in Mechanical Engineering from MIT, where I worked on ocean acidification research with Dr. Carolina Bastidas at the [MIT Sea Grant](https://seagrant.mit.edu/).

**I'm on the job market! I'm seeking full-time roles in design research, human factors, and product design, especially on teams building physical or sustainability-focused products, starting in Spring 2027!**

## Projects

<div class="project-cards">
  {% assign my_projects = site.projects | reverse %}
  {% for project in my_projects %}
    <a class="project-card" href="{{ project.url | relative_url }}">
      {% if project.image %}<img src="{{ project.image | relative_url }}" alt="{{ project.title }}">{% endif %}
      <span class="project-card__title">{{ project.card_title | default: project.title }}</span>
    </a>
  {% endfor %}
</div>
