---
layout: default
title: Blog
---

# Blog

Notes, experiments, lessons, and occasional thoughts.

{% for post in site.posts %}
- [{{ post.title }}]({{ post.url | relative_url }}) — {{ post.date | date: "%B %-d, %Y" }}
{% endfor %}
