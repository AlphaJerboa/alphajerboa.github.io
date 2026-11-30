---
layout: page
title: Topics
permalink: /topics/
---

Articles grouped by theme. A post can appear under several topics.

{% for topic in site.data.topics %}
<h2 class="topic-title">{{ topic.name }}</h2>
<ul class="topic-list">
{%- for post in site.posts -%}
  {%- assign hit = false -%}
  {%- for t in topic.tags -%}
    {%- if post.tags contains t -%}{%- assign hit = true -%}{%- endif -%}
  {%- endfor -%}
  {%- if hit %}
  <li><a href="{{ post.url | relative_url }}">{{ post.title | escape }}</a> <span class="post-meta">{{ post.date | date: "%b %Y" }}</span></li>
  {%- endif -%}
{%- endfor %}
</ul>
{% endfor %}
