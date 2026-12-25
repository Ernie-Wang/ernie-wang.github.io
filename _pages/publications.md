---
layout: page
permalink: /publications/
title: Publications
description: Listed from new to old.
nav: true
nav_order: 1
---
<!-- _pages/publications.md -->
<!-- Papers are listed in the same order as in _bibliography/papers.bib, so add new papers at the top of that file. -->
<div class="publications">

  <h2 class="pub-type" id="journal">Journal</h2>
  {% bibliography -f papers -q @article %}

  <h2 class="pub-type" id="conference">Conference</h2>
  {% bibliography -f papers -q @inproceedings %}

</div>

<nav class="pub-nav" aria-label="Publication types">
  <a href="#journal">Journal</a>
  <a href="#conference">Conference</a>
</nav>
