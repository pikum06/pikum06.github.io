---

layout: page
permalink: /publications/
title: Publications
description: Peer-reviewed journal articles, conference papers, book chapters, and manuscripts under review.
nav: false

---

{% include bib_search.liquid %}

<div class="publications">

<hr>

<h2>Journal Articles</h2>

{% bibliography --query @article %}

<hr>

<h2>Conference Papers</h2>

{% bibliography --query @inproceedings %}

<hr>

<h2>Book Chapters </h2>

{% bibliography --query @incollection %}

<hr>

<h2>Manuscripts Under Review</h2>

{% bibliography --query @unpublished[status=under-review] %}

<hr>

</div>
