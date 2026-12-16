---
layout: page
permalink: /publications/
title: publications
description: Papers and preprints in robotic manipulation and robot learning.
nav: true
nav_order: 2
---

<style>
  #publication-list .author > em {
    font-style: italic;
    border-bottom: 0;
    text-decoration: underline;
    text-underline-offset: 0.15em;
  }
</style>

{% capture publication_count %}{% bibliography_count %}{% endcapture %}
{% assign publication_count = publication_count | plus: 0 %}
{% if publication_count > 0 %}
{% include bib_search.liquid %}

<div id="publication-list" class="publications">
{% bibliography %}
</div>
{% else %}
A publication list will be added here.
{% endif %}
