
---
layout: page
title: Finance & Econometrics
permalink: /finance_econometrics/
description: Research projects in financial economics, econometrics, quantitative finance, and market microstructure.
nav: false
---

{% assign sorted_projects = site.projects | where: "category", "finance-econometrics" | sort: "importance" %}

{% for project in sorted_projects %}
  {% include projects.liquid %}
{% endfor %}
