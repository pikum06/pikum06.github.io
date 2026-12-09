---
layout: page
title: Computational Research
permalink: /computational-research/
description: Computational research in artificial intelligence, machine learning, blockchain, and applied computing.
nav: false
---

{% assign sorted_projects = site.projects | where: "category", "computational-research" | sort: "importance" %}

{% for project in sorted_projects %}
  {% include projects.liquid %}
{% endfor %}
