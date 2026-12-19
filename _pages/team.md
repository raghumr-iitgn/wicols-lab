---
title: "Team"
layout: page
permalink: /team/
---

# Team

{% if site.data.team_members.size > 0 %}
## Current Students and Postdocs

{% assign groups = site.data.team_members | group_by: "group" %}
{% for group in groups %}
### {{ group.name }}

<div class="team-grid" markdown="0">
{% for member in group.items %}
<div class="team-card">
<img src="{{ member.photo | default: 'placeholder.svg' | prepend: '/images/' | relative_url }}" class="team-photo" alt="{{ member.name }}" width="100" height="100" loading="lazy">
<h4 class="team-name">{{ member.name }}</h4>
<p class="team-info">{{ member.info }}</p>
{% assign topic = member.research | strip %}
{% assign website = member.website | strip %}
{% if topic != empty %}<p><strong>Research:</strong> {{ topic | escape }}</p>{% endif %}
{% if member.email %}<p><a href="mailto:{{ member.email }}">{{ member.email }}</a></p>{% endif %}
{% if website != empty or member.scholar or member.github %}
<div class="team-links">
{% if website != empty %}<a href="{{ website | escape }}" aria-label="Personal webpage of {{ member.name | escape }}">Personal webpage</a>{% endif %}
{% if member.scholar %}<a href="{{ member.scholar }}" class="icon-link" title="Google Scholar" aria-label="Google Scholar">{% include icon.html name="google-scholar" %}</a>{% endif %}
{% if member.github %}<a href="{{ member.github }}" class="icon-link" title="GitHub" aria-label="GitHub">{% include icon.html name="github" %}</a>{% endif %}
</div>
{% endif %}
</div>
{% endfor %}
</div>

{% endfor %}
{% endif %}
