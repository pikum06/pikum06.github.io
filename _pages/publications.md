
---

layout: page
permalink: /publications/
title: Publications
description: Peer-reviewed journal articles, conference papers, book chapters, and manuscripts under review.
nav: false

---

{% include bib_search.liquid %}

<div class="publications">

## Journal Articles

{% bibliography --query @article %}

## Conference Papers

{% bibliography --query @inproceedings %}

## Book Chapters

{% bibliography --query @incollection %}

## Manuscripts Under Review

{% bibliography --query @unpublished[status=under-review] %}

</div>
