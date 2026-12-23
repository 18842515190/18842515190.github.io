---
layout: page
title: 归档
permalink: /archive/
---

按年份列出全部文章：

{%- assign posts_by_year = site.posts | group_by_exp: "post", "post.date | date: '%Y'" -%}
{%- for year in posts_by_year -%}
<h2>{{ year.name }} 年</h2>
<ul>
  {%- for post in year.items -%}
  <li>
    <span>{{ post.date | date: "%m-%d" }}</span>
    <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
  </li>
  {%- endfor -%}
</ul>
{%- endfor -%}