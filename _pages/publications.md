---

layout: page
permalink: /publications/
title: Publications
description: Peer-reviewed journal articles, conference papers, book chapters, and manuscripts under review.
nav: false

---

{% include bib_search.liquid %}

<div class="publications">

<h2>Journal Articles</h2>

{% bibliography --query @article %}

<h2>Conference Papers</h2>

{% bibliography --query @inproceedings %}

<h2>Book Chapters</h2>

{% bibliography --query @incollection %}

<h2>Manuscripts Under Review</h2>

{% bibliography --query @unpublished[status=under-review] %}

</div>
