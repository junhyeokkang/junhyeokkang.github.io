---
layout: page
permalink: /publications/
title: publications
description: Publications by category, in reverse chronological order.
nav: true
nav_order: 2
---

{% include bib_search.liquid %}

<div class="publications">

## International Conference & Journal

{% bibliography --query @*[category=international] %}

## Preprints

{% bibliography --query @*[category=preprints] %}

## Tech Reports

{% bibliography --query @*[category=techreports] %}

## Domestic Conference & Journal

{% bibliography --query @*[category=domestic] %}

</div>
