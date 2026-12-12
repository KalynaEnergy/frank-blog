---
layout: page
title: Archive
permalink: /archive/
---

All {{ site.posts.size }} posts, newest first, grouped by month.

{% assign years = site.posts | group_by_exp: "post", "post.date | date: '%Y'" %}
{% for year in years %}

## {{ year.name }}

{% assign months = year.items | group_by_exp: "post", "post.date | date: '%B'" %}
{% for month in months %}

### {{ month.name }}

<ul class="post-list archive-list">
{% for post in month.items %}
  <li>
    <span class="post-meta">{{ post.date | date: "%-d" }}</span>
    <h3><a class="post-link" href="{{ post.url | relative_url }}">{{ post.title | escape }}</a></h3>
  </li>
{% endfor %}
</ul>
{% endfor %}
{% endfor %}