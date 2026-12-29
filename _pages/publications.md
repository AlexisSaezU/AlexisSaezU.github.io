---
layout: page
permalink: /publications/
title: Publications
description:
nav: true
nav_order: 3
---

<div class="publications">
  <h2>Refereed Journal Articles</h2>
  {% bibliography --group_by none -q @article %}

  <h2>Refereed Conference Publications</h2>
  {% bibliography --group_by none -q @inproceedings[refereed=true] %}

  <h2>Other Conference Proceedings</h2>
  {% bibliography --group_by none -q @inproceedings[refereed=false] %}

  <h2>Research Software</h2>
  {% bibliography --group_by none -q @misc[howpublished=Zenodo] %}

  <h2>Selected Conference Abstracts</h2>
  {% bibliography --group_by none -q @misc[link_label=Abstract] %}

  <h2>Manuscripts Under Review or Revision</h2>
  {% bibliography --group_by none -q @unpublished %}

  <h2>Doctoral Thesis</h2>
  {% bibliography --group_by none -q @phdthesis %}
</div>
