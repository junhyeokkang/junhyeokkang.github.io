---
layout: page
permalink: /publications/
title: Publications
description: Publications by category, in reverse chronological order.
nav: true
nav_order: 2
---

{% include bib_search.liquid %}

<div class="publications">

<h2 class="pub-category">International Conference &amp; Journal</h2>

{% bibliography --query @*[category=international] %}

<h2 class="pub-category">Preprints</h2>

{% bibliography --query @*[category=preprints] %}

<h2 class="pub-category">Tech Reports</h2>

{% bibliography --query @*[category=techreports] %}

<h2 class="pub-category">Domestic Conference &amp; Journal</h2>

{% bibliography --query @*[category=domestic] %}

</div>
