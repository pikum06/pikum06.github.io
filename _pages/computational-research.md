{% assign sorted_projects = site.projects
  | where: "category", "computational-research"
  | sort: "importance"
%}

{% for project in sorted_projects %}
  {% include projects.liquid %}
{% endfor %}
