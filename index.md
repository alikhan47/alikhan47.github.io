---
layout: default
title: Home
---

# Welcome to My Blog

Hi! I'm Ali Khan, and this is my personal blog where I share my thoughts, projects, and experiences.

## Recent Posts

<ul>
  {% for post in site.posts limit:5 %}
    <li>
      <span class="post-date">{{ post.date | date: "%b %d, %Y" }}</span>
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
      {% if post.excerpt %}
        <p>{{ post.excerpt | strip_html | truncatewords: 30 }}</p>
      {% endif %}
    </li>
  {% endfor %}
</ul>

---

Check out my [About](/about) page to learn more about me, or browse through all my [blog posts](/blog).
