---
title: "Home"
layout: homelay
permalink: /
---

<h1 class="home-hero">{{ site.name }}</h1>
<p class="home-hero-sub">{{ site.title }}, {{ site.institution }}<br>Academic Block 13, 309, IIT Gandhinagar, Palaj, GJ 382355</p>

<div class="chip-container" markdown="0">
<a href="{{ '/research/' | relative_url }}#wireless-communications" class="chip">Wireless Communications</a>
<a href="{{ '/research/' | relative_url }}#localization" class="chip">Localization</a>
<a href="{{ '/research/' | relative_url }}#sensing" class="chip">Sensing</a>
</div>

At the Wireless Communications, Localization, and Sensing (WiCoLS) Lab, we study how wireless signals can carry information, help devices determine their location globally/locally, and passively sense the motion of nearby objects.

What's unique to wireless signals is that it can reach a receiver along several paths as it reflects off walls and other objects. We are interested in how these reflections affect communication and what they can tell us about the positions and motion of nearby objects.

{% capture selected %}{% bibliography --query @*[selected=true] %}{% endcapture %}
{% if selected contains "pub-entry" %}
## Selected publications

<div class="section-card selected-pubs" markdown="0">
{{ selected }}
<p style="margin: var(--space-4) 0 0;"><a href="{{ '/publications' | relative_url }}">All publications &rarr;</a></p>
</div>
{% endif %}
