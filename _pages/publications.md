---
title: "Publications"
layout: page
permalink: /publications/
---

# Publications

<input type="text" class="pub-search" id="pubSearch" placeholder="Filter by title, author, or year...">

<div class="section-card" id="pubList">
{% capture preprints %}{% bibliography --query @unpublished %}{% endcapture %}
{% if preprints contains "pub-entry" %}
<h2>Preprints</h2>

{{ preprints }}
{% endif %}

<h2>Journal and Magazine Articles</h2>

{% bibliography --query @article %}

<h2>Refereed Conference Proceedings</h2>

{% bibliography --query @inproceedings %}

<h2>Patents</h2>

{% bibliography --query @patent %}
</div>
